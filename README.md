# Adaptive QWERTY

Adaptive QWERTY is an HCI research prototype that explores whether a personalized QWERTY keyboard can improve one-handed mobile typing by adapting the keyboard's size and position based on thumb measurements and individual reach comfort.

## Live Demo

https://adaptiveqwerty.vercel.app/

## Research report and presentation

- [Final HCI Research Report (PDF)](FinalResearchReport.pdf) — full study, methods, GOMS and Nielsen heuristic analyses, results, and limitations.
- [Final Three-Slide Presentation (PPTX)](Adaptive%20Qwerty_The%20One%20Handed%20Tradeoff_FINAL_.pptx) — research problem, approach, contributions, and evaluation.

## Project Goal

Standard smartphone QWERTY keyboards generally use the same key arrangement regardless of differences in hand size, thumb reach, and handedness. While shrinking a keyboard may make distant keys easier to reach, it can also make individual keys harder to press accurately.

This project investigates the tradeoff between thumb reach and key size when personalizing a familiar QWERTY layout for one-handed typing.

## Research Question

How does a thumb-measurement and six-point reach-calibrated QWERTY layout compare with Standard QWERTY in typing speed, final error rate, correction behavior, and perceived reachability during one-handed typing?

## Current Prototype

The current prototype includes:

- A compact iOS-inspired QWERTY keyboard with uniform letter widths, Shift, Backspace, Space, Return, numeric and punctuation pages
- Desktop physical-key input (letters, Space, Backspace, punctuation, and Enter) during typing sessions
- A React-powered welcome screen with a keyboard-layout preview and setup/test navigation
- Left-hand and right-hand selection
- Thumb length measurement in centimeters
- Thumb-pad width measurement in millimeters
- Six-point thumb-reach calibration using comfortable/difficult responses
- Adaptive keyboard sizing and horizontal positioning
- Standard and Adaptive QWERTY modes
- Transcription sessions with 3, 5, or 10 phrases selected from 1,000 unique sentences
- Automatic fresh random phrase selection for each session, without a seed input
- Optional autocorrection: Off, Spelling dictionary, or Hybrid contextual ML
- SymSpell-style correction backed by a large English word-frequency dictionary
- Pretrained DistilBERT via Transformers.js for optional context-aware candidate reranking (no model training required)
- Autocorrection and ML activity recorded in CSV exports
- Live typing time and words-per-minute (WPM) calculations
- Final error-rate measurement using Levenshtein distance
- Backspace tracking
- Session results with average typing statistics
- Browser-based storage of completed typing sessions
- A typing history with individual session deletion
- CSV export of saved typing results
- A mobile-focused interface for testing on smartphones

## Final Interface and Keyboard Interaction

The landing screen is rendered using **React 18** loaded from a CDN in `welcome.js`. It uses a restrained blue, green, and neutral palette inspired by messaging interfaces. The preview lets users switch between blue and green message bubbles and Standard/Adaptive widths; these controls are illustrative, not experimental settings. Navigation uses URL fragments (`#home`, `#lab`, `#test`), so the persistent **Home** link in the lab and browser Back/Forward work without clearing locally saved trials. The main experiment remains implemented in ordinary JavaScript (`script.js`) so its calibration, stored trials, and CSV exports continue to work without a migration to a full framework. Angular is not included: using both frameworks for the same small app would increase complexity and bundle size without adding functionality. The welcome page offers a non-interactive keyboard preview with a Standard/Adaptive visual toggle and links into the existing experiment.

The final interactive typing UI places session progress (such as **Phrase 1 of 5**), the selected hand/layout/correction mode, **Retry** and **Stop** controls, a highlighted target-phrase card, and an iMessage-inspired text composer directly above the keyboard. Users submit with the blue Send arrow or Return; a submitted message turns blue. **Next phrase** advances the exercise, and **Finish session** appears at the end. Retry discards the submitted attempt and restarts its timer so that it is not counted twice. The keyboard includes Shift, Backspace, a wide Space key, a text-labeled Return key, and a numbers/symbols toggle. The standard letter layout has only three bottom-row keys: 123, space, and return. Punctuation is available on the 123 page. The `#+=` page uses the familiar ten-symbol top row (`[ ] { } # % ^ * + =`) and ten-symbol middle row (`_ \\ | ~ < > € £ ¥ •`), with the period, comma, question mark, exclamation mark and apostrophe on the third row. The asterisk is available on the `#+=` page. A suggestion bar directly above the keys displays available spelling suggestions from the user typed text when spelling correction is enabled; tapping a suggestion replaces the current word. In Off mode, no suggestions are shown. Its colors, spacing and row geometry are inspired by an iPhone keyboard, not an Apple system keyboard. Space is accepted between words but leading and consecutive spaces are ignored; punctuation and accepted Space presses are recorded in new CSV fields `punctuationCount` and `spacePresses`. Return finishes the current phrase. On desktop, typing with a physical keyboard is supported when a session is active and no setup field has focus. The original reach calibration and keyboard resizing logic are preserved.

React and ReactDOM require network access on initial load. If the React CDN is unavailable, the existing typing lab remains accessible without the welcome screen. No Node build or Python installation is required.

## How the Adaptation Works

The **keyboard adaptation** uses a rule-based scoring algorithm rather than a trained machine-learning model. The optional **autocorrection** feature is separate and can use a pretrained language model; it does not change the reach-calibration algorithm.

**1. Hand measurements**

The user selects their typing hand and enters their thumb length and thumb-pad width.

Thumb length influences how reach-comfort responses are interpolated across the keyboard. Thumb width helps limit excessive keyboard shrinking.

**2. Reach calibration**

The user evaluates six positions across a calibration area and marks each as comfortable or difficult to reach without changing their grip.

These responses are used to estimate comfortable reach at different keyboard positions.

**3. Keyboard layout scoring**

The algorithm evaluates candidate keyboard widths and horizontal positions.

It considers three factors:

- Estimated comfort when reaching the centers of the keys
- Keyboard width, with a preference for preserving larger keys
- Horizontal alignment with the selected typing hand

The algorithm chooses the candidate with the highest score.

**4. Thumb-width constraint**

A wider thumb pad increases the minimum allowed keyboard width. This prevents the algorithm from selecting some narrower keyboard layouts that might make keys difficult to press.

This constraint is a design heuristic. It has not been experimentally validated as an ideal relationship between thumb width and key size.

The Standard keyboard now sizes itself to the available phone viewport, with approximately 4px of outer margin per side in portrait and smoothly scaled key heights, spacing, and bottom-row widths. Landscape phones use a shorter key layout to preserve vertical space. The screen width is measured by CSS viewport units rather than inferred from an iPhone model name. The instructional text has moved into a collapsed notes section below the keyboard so it does not add height to the keyboard surface. The Adaptive mode still resizes and shifts within that same baseline width. These are approximations because native iOS key geometry varies by model, orientation, and system settings. The keyboard keeps the standard QWERTY letter arrangement. The adaptation changes its overall width and horizontal position rather than rearranging individual letters. All letter keys share one width within a layout: the nine-letter and seven-letter rows are centered rather than stretching their keys. The design is iOS-inspired but is not the native Apple keyboard.

## Typing Tests and Data Collection

Users can complete typing sessions using either the Standard or Adaptive keyboard.

The app automatically shuffles a bank of **1,000 unique sentences** at the beginning of every session, selecting 3, 5, or 10 phrases without repetition within the session. Users do not need to enter a random seed. The app records an automatically generated seed internally for reproducibility and saves the exact target phrases with each trial.

The application records:

- Session date and time
- Keyboard mode and typing hand
- Thumb length and thumb width
- Calibration responses
- Keyboard width and horizontal position
- Target and typed phrases
- Completion time
- Words per minute
- Final error percentage
- Number of backspaces
- Autocorrection setting (Off / Spelling / Hybrid)
- Number of automatic word substitutions
- Number of contextual-ML substitutions and model readiness
- Automatically generated phrase-set seed (for research records)

Completed trials are saved in the browser using localStorage. Results normally remain available after refreshing the page or closing the tab.

Users can export all saved results to a CSV file, delete individual sessions, or clear their typing history with confirmation.

Data is not automatically uploaded to a server or synchronized between devices. Browser storage is not a permanent backup, so exporting results is recommended.

## Autocorrection (Experimental)

The typing test now supports **three modes**, independently of Standard versus Adaptive QWERTY:

| Mode | Behavior |
| --- | --- |
| **Off (baseline)** | Preserves the original input behavior, with no automatic substitutions. |
| **Spelling dictionary** | Uses a SymSpell-style symmetric-delete candidate index and a large English word-frequency list to correct likely misspellings when Space is pressed or a phrase is finished. |
| **Hybrid (spelling + contextual ML)** | Adds a pretrained **DistilBERT** masked-language model, loaded with **Transformers.js**, to consider preceding typed words when reranking spelling candidates. |

The spelling approach is inspired by SymSpell; it is **not** an import of the original C# library. The contextual model is **pretrained** and runs inference locally in the browser. **No model training or fine tuning is performed**. This does **not** mean that the keyboard adaptation algorithm itself uses machine learning.

The English frequency dictionary is downloaded when spelling correction is first used. In Hybrid mode, the browser also downloads the pretrained model on demand, which may consume significant bandwidth and memory. **Spelling correction remains available while the ML model loads or if it fails to initialize.** A status message indicates model readiness.

Corrections are deliberately conservative. The system does not guarantee that every typo will be corrected, does not provide unrestricted grammar correction, and may occasionally replace a word incorrectly. ML reranking considers **previously typed text**, not the target phrase. Contextual predictions can be skipped if the user continues typing before inference completes.

The CSV includes `autocorrectMode`, `autocorrections`, `mlCorrections`, `mlModelReady`, and `phraseSeed`. The substitution counts indicate **actions**, not independently verified successful corrections. A Hybrid setting does not imply that the model actually ran during every phrase; inspect the readiness and ML-count fields.

For comparisons, keep the typing hand and phrase count consistent and rotate the order of Standard/Adaptive and Off/Spelling/Hybrid conditions. Since each session receives fresh phrases, phrase difficulty can differ between conditions; use multiple sessions and compare results across them. The automatically generated seed and target phrases remain in the CSV to support auditing. **The earlier 40 baseline trials used fixed phrases and should be analyzed separately from new randomized trials.**

More details and manual checks: [AUTOCORRECT.md](AUTOCORRECT.md).

## Evaluation

The project uses three complementary HCI evaluation methods:

- **GOMS (Goals, Operators, Methods, and Selection Rules)** to compare interaction steps and setup effort.
- **Nielsen's 10 Usability Heuristics** to inspect feedback, consistency, error prevention, user control, and other interface properties.
- **Exploratory typing tests** to compare words per minute, final error rate, and backspace usage.

An initial single-participant evaluation collected **40 completed phrase trials** across Standard and Adaptive layouts with dominant and non-dominant hands. Standard averaged **16.92 WPM** compared with **14.89 WPM** for Adaptive. Adaptive had fewer backspaces per phrase (**2.20** versus **3.10**); both recorded **0% final error after corrections**. These descriptive results do not establish general superiority or measured comfort benefits.

### Completed December 8, 2026 follow-up evaluation

A **separate** follow-up study collected **40 additional unique phrase trials**, with **five phrases per condition** across Standard/Adaptive × left/right hand × Spelling/Hybrid ML. There were **20 trials per layout**. All 20 Hybrid ML trials recorded `mlModelReady = true`, but **only one ML-specific correction** was logged. Model readiness is not evidence that the model changed every output.

| Outcome (newer correction-enabled trials) | Standard | Adaptive |
| --- | ---: | ---: |
| Mean WPM | 20.60 | 18.43 |
| Mean final error rate | 0.28% | 0.10% |
| Mean backspaces per phrase | 2.20 | 3.80 |
| Mean seconds per phrase | 34.17 | 30.10 |
| Completed phrase trials | 20 | 20 |

**Mean WPM by hand and correction mode (five trials in each cell):**

| Correction mode | Typing hand | Standard | Adaptive |
| --- | --- | ---: | ---: |
| Spelling | Right | 15.09 | 17.32 |
| Spelling | Left | 29.55 | 21.27 |
| Hybrid ML | Right | 14.92 | 17.04 |
| Hybrid ML | Left | 22.83 | 18.10 |

Spelling averaged **20.81 WPM** and **0.28% final error**, while Hybrid ML averaged **18.23 WPM** and **0.10% final error** across both layouts. The logs recorded **38 automatic substitutions** in Spelling trials and **31** in Hybrid trials. These counts represent substitutions, not verified successful corrections.

Eight post-condition subjective evaluations (one for each newer condition, rated 1–5) gave Adaptive a higher average **perceived key reach** score (**3.75** vs **3.25** for Standard) and slightly higher **comfort** (**3.25** vs **3.00**). Standard scored higher in **perceived accuracy** (**3.50** vs **3.00**). Hybrid ML received higher **perceived correction usefulness** (**4.00** vs **3.25** for Spelling), despite the single ML-specific logged correction. These are self-reports from the same participant, not independent efficacy evidence.

### Interpretation

The **earlier correction-off baseline** used a different interface and fixed phrases; the **newer correction-enabled trials** used randomized phrase selections. Do not pool the two phases or attribute their differences to keyboard geometry or ML. The follow-up shows Standard was faster **overall**, although Adaptive was faster in the right-hand conditions and received higher perceived reach scores. With **one participant**, only **five phrases per new condition**, and non-matched phrase difficulty across sessions, the analysis is **exploratory and descriptive**; no population-level significance or causal claim is made. The project demonstrates a feasible personalization approach, not a universally faster or more accurate keyboard.

## Related Work

Zhang and Deng (2022) investigated one-handed keyboard layouts using thumb-reach tracing and adaptable QWERTY designs.

This project explores a different calibration method using measured thumb length, thumb width, and six subjective reach-comfort responses.

The goal is not to introduce an entirely new keyboard arrangement, but to investigate an alternative way to personalize the size and position of a familiar QWERTY keyboard.

Reference: Zhang and Deng (2022), *A Comparative Study on Single-handed Keyboards on Large-screen Mobile Devices*.

https://graphics.cs.uh.edu/wp-content/papers/2022/2022-AVI-keyboardComparisonStudy.pdf

## Limitations

- The adaptation formula is heuristic and has not been validated against a biomechanical model.
- Thumb measurements alone do not determine actual reach or typing accuracy.
- The six calibration positions provide only an approximate comfort estimate.
- The algorithm does not guarantee that Adaptive QWERTY will outperform Standard QWERTY.
- The custom keyboard is a browser-based prototype, not a replacement for a phone's system keyboard.
- Familiarity with standard QWERTY may affect typing performance.
- Browser storage can be cleared or removed, so CSV export is important for preserving research results.
- Autocorrection may introduce incorrect substitutions; the ML model may be unavailable or slow on some mobile browsers.
- The contextual model is not a full sentence-level grammar correction system.
- The evaluation used one participant; results are exploratory and cannot be generalized to other users.
- Newer conditions contained only five trials each and used randomized, non-matched phrase sets; no causal advantage of either layout or correction mode is established.
- Only one logged ML-specific correction occurred in 20 model-ready Hybrid trials; perceived usefulness should not be mistaken for demonstrated contextual-ML effectiveness.
- The older correction-off baseline and newer correction-enabled trials used different interfaces and phrase procedures and must be reported separately.
- Randomization prevents repeated phrases within a session, but phrase difficulty and practice effects can still influence performance.

## Technology Stack

- **HTML5** – Page structure and accessible interface controls
- **CSS3** – Responsive styling and adaptive keyboard presentation
- **JavaScript (ES6+)** – Keyboard input, thumb-reach calibration, typing metrics, and session management
- **React 18** – Welcome screen and interactive keyboard preview
- **SymSpell-inspired spelling correction** – English frequency dictionary and predictive suggestions
- **Transformers.js + pretrained DistilBERT** – Optional contextual autocorrection and reranking
- **Browser localStorage** – Saved typing history and session results
- **Git & GitHub** – Version control and repository hosting
- **Vercel** – Web application deployment

Angular is **not** used in this project. The main typing experiment uses vanilla JavaScript; React is limited to the welcome screen and interactive preview.

## Code navigation

The source files include comments explaining the main data flow. Start with `index.html` for the UI sections and control IDs, `style.css` for layout and touch-friendly appearance, `script.js` for calibration/typing/testing/history, and `autocorrect.js` for dictionary indexing and optional pretrained contextual reranking. `AUTOCORRECT.md` documents model-loading behavior, the correction modes, how to interpret experimental fields, and the newer pilot observations. The final interactive keyboard is defined in `index.html` and styled in `style.css`.

## Project Structure

```text
Adaptive-QWERTY/
├── index.html
├── style.css
├── script.js
├── welcome.js
├── autocorrect.js
├── phrases-extra.js
├── AUTOCORRECT.md
├── FinalResearchReport.pdf
├── Adaptive Qwerty_The One Handed Tradeoff_FINAL_.pptx
└── README.md
```

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Aaronwins/Adaptive-QWERTY.git
```

Open the project folder and launch `index.html` in a browser.

No build process is required. The React landing screen requires CDN access. The first spelling-enabled run needs network access to download the English frequency dictionary, and Hybrid mode additionally downloads Transformers.js and a pretrained DistilBERT model. For reliable local testing, use a local HTTP server instead of opening the file directly (for example, run `python -m http.server 8000` in the project directory and visit `http://localhost:8000`).

## Deployment

The project is deployed using Vercel. Changes pushed to the connected GitHub repository are automatically redeployed to the live website.

## Research documentation

The [final HCI research report](FinalResearchReport.pdf) documents the reach-calibration heuristic, GOMS task analysis, Nielsen's ten usability heuristics, the separate 40-trial baseline and 40-trial follow-up, eight subjective ratings, and study limitations. The [three-slide research presentation](Adaptive%20Qwerty_The%20One%20Handed%20Tradeoff_FINAL_.pptx) summarizes the problem, approach, contributions, and selected evaluation findings. See [AUTOCORRECT.md](AUTOCORRECT.md) for correction-specific implementation and validation details.

The original experimental CSV exports are **not included in this repository**. The two experimental phases should be reported separately; findings are exploratory and based on a single participant.

## Author

Aaron Amalraj

HCI Individual Research Project