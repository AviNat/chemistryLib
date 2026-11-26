# Chemistry and math keyboards as Moodle question types (design)

Status: **design, 2026-11-17 - nothing implemented.** Replaces the idea note of 2026-10-13 (its still-valid parts are
kept in section 14). Related: `STACKJS-DESIGN.md` (what the question types replace), `QUESTION-BUILDER.md` (the
builder whose 3 tabs become the edit form), `RUBRIC-DESIGN.md`, `MULTIPART-DESIGN.md`; for math
`FullKBD\mathQuestion.js`, `FullKBD\CHECKING-API-DESIGN.md`.

### Decided (2026-11-17, the user)

1. **One code base for chemistry and math, two question types for the teacher.** In Moodle's "Choose a question type"
   list the teacher sees **Chemistry keyboard** and **Math keyboard** as two separate entries; each shows only its own
   subject (keys, checking, didactics). The shared code lives once (section 2.0).
2. **Petel - a Moodle site - will use the new question type**; it is the first site (chemistry,
   petel.stweizmann.org.il).
3. **lomdot uses client-side (browser) grading** - so the browser mode (6.5) is a supported mode of its own, not only
   a fallback until a service exists.
4. **The common libraries stay on GitHub** (the keyboards and checkers, as today at avinat.github.io): the plugins load
   them from there, not from a copy inside the plugin, and the keyboards need no lomdot server - they depend fully on
   GitHub (2.4).
5. **The names are left to the plugin's developer.** The names used in this document - `qtype_chemkbd`,
   `qtype_mathkbd`, `local_kbdcore` - are working names only.
6. **STEMkbd is not part of this solution.** STEMkbd is integrated by hand in Formulas questions and stays so. The
   math question type uses the FullKBD libraries (`fullKbdLib-v4.js`, `mathCheck.js`, `mathQuestion.js`), the ones of
   today's math STACK question.
7. **Library versions: to be decided** - the proposal is in 2.4: versions N.X.Y, fixes raise Y, and a site follows
   the latest release of the N.X it is set to.

---

## 0. Goal

Today a chemical-keyboard question is a **STACK question used only as a container**: STACK stores two strings for us
(`ans1` = the score, `ans2` = the answer with its feedback, JSON) and a one-node PRT gives `ans1` as the mark. Nothing
of STACK's own power (Maxima, random variants, PRTs) is used.

A dedicated question type stores the answer itself, grades it, and gets every Moodle quiz feature directly:

- the teacher fills a form with the builder's 3 tabs (Keyboard, Check, Didactics) inside Moodle - no code to copy,
  no hidden inputs, no `hideanswer`, no PRT, no "validation: no";
- grading **on the server** (authoritative, regrade works, the score cannot be forged), with a browser-only mode for
  sites that cannot run it;
- Moodle's feedback and review options, combined feedback, hints, multiple tries with penalties, "each attempt builds
  on the last", multilang, question bank, import/export, backup, statistics.

**Principle kept from all earlier designs: the library knows nothing about Moodle.** The plugin is a thin adapter;
the snippet, the stand-alone page and STACK-JS keep working with the same library and the same configuration JSON.

---

## 1. What STACK costs us today (and what disappears)

| Today with STACK-JS | With the question type |
|---|---|
| The teacher copies generated code into the question text, sets 2 inputs (types, `hideanswer`, validation off), a PRT | One form; nothing to copy |
| The score comes from the browser (`ans1`): a student with the developer tools can submit `1` | Server grading: the server computes the score from the answer |
| A rubric change does not regrade: the stored `ans1` stays | Moodle's regrade calls the grader again |
| A sandboxed `[[iframe]]`: the docked keyboard, `fitFrame`, no MathJax, no page access | Runs in the page: the floating window or docked, the page's MathJax, the page's language |
| Review detected by "inputs are read-only" (probe T2) | Moodle passes `question_display_options` (readonly, marks, feedback, rightanswer) |
| The builder's own review checkboxes (grade / reference / details) | Moodle's review options per quiz and per time (during, immediately after, later, after close) |
| Feedback text stored in `ans2` in the language of the moment | Feedback generated when shown, in the viewer's language |
| STACK + Maxima must be installed | The plugin (+ optional grading service, section 6) |

What STACK gives that the question type does **not** (out of scope now): random variants, Maxima-computed values,
several inputs with PRTs. See 13.4 for several answer fields.

---

## 2. Moodle question-type technology

### 2.0 One code base, two question types

Moodle shows one entry in the question-type chooser per `qtype_*` plugin. "Two entries, one code base" is therefore
three plugins: two thin question types and one shared plugin they both require.

```
local_kbdcore           shared: base question / renderer / form classes, graders, the admin settings,
  (no UI of its own)    the cache, the AMD shell, statistics by mistake, backup helpers
     ▲          ▲
qtype_chemkbd  qtype_mathkbd     each: its name and icon in the chooser, language strings, the subject
"Chemistry     "Math             adapter (PHP + JS): which library, the response fields, the builder core
 keyboard"      keyboard"        of its 3 tabs
```

- Each question type declares `$plugin->dependencies = ['local_kbdcore' => <version>]` in `version.php`. A site
  installs only the subjects it uses (Petel: chemistry; lomdot: math) - the other entry does not appear.
- The shared classes are autoloaded from `local_kbdcore\classes\...`; a question type's `question.php`,
  `renderer.php` and `edit_*_form.php` extend them and add only the subject's parts. (Moodle's own precedent:
  `qtype_ddwtos` builds on `qtype_gapselect`. A `local_` plugin is used here so that the shared part is not itself a
  question type in the chooser.)
- **One admin page** (in `local_kbdcore`): the grading mode, the service URL and secret - the same for both subjects.
- **One grading service** for both subjects: the request names the subject (6.2).

**The subject adapter** - what differs between chemistry and math:

| | Chemistry (`qtype_chemkbd`) | Math (`qtype_mathkbd`) |
|---|---|---|
| Libraries (from GitHub, 2.4) | `chemical-keyboard-v4.js` | `fullKbdLib-v4.js`, `mathCheck.js`, `mathQuestion.js`; MathJax from Moodle's filter |
| Configuration | the builder's JSON (`.chemq`) | the playground's exercise package (`.mchk`) |
| Response fields | `answer` (value text) | `latex`, `editor` (editor AST, to show the answer again), `ast` (semantic AST, what `MathCheck.compare` grades), `unit` |
| Checker on the server | `ChemicalGrammar.compare(answer, correctAnswer, lang, {rubric, mistakes, ...})` | `MathCheck.compare(ast, reference, rules, rubric, options)` |
| Summary (response history) | the value text without `_{}` / `^{}` | the LaTeX |
| Builder core (edit form) | the chemistry builder's tabs Keyboard / Check / Didactics | the math playground's tabs Keyboard / Checking / Didactics |
| Mount on the page | `ChemicalKeyboard.mount` | the `mathQuestion.js` equivalent of `mount` |

The JS side has the same split: `local_kbdcore/question` (the AMD shell: reads the JSON from the page, writes the
hidden inputs, shows the review) calls the subject's adapter `{mountAnswer, mountReview, mountEditor}`.

**Math: the semantic AST comes from the browser.** `MathCheck.compare` needs the semantic AST that the keyboard
library builds (`keyboard.getAST()`); the server cannot build it unless `fullKbdLib-v4.js`'s AST builder runs in Node
(to check in P0). Until then the browser posts it with the answer. That does not weaken server grading: the server
still computes the mark itself from the posted answer; a hand-made AST is just another answer. The review shows
the answer from `editor` / `latex` - the posted `ast` should match it; a P0 test checks that `editor` -> `ast` is
deterministic.

Checked 2026-11-17: `mathCheck.js` loads in Node with `require` (0.11.0, no DOM, a UMD that does not call
`define()` - also safe on Moodle pages with RequireJS).

### 2.1 Files

A question type is a Moodle plugin in `question/type/chemkbd/` (in Moodle 5.1+ under the new `public/` directory
layout - to check for the target versions). Target: **Moodle 4.1 LTS to 5.x** - the version of
lomdot.education.gov.il and petel to be confirmed (13.6).

The table lists the parts of one question type as if it were alone; with 2.0, the shared parts (graders,
`settings.php`, the AMD shell, the backup and privacy helpers, the grading service) live in `local_kbdcore`, and each
`qtype_*` keeps its `version.php`, `questiontype.php`, `question.php`, `renderer.php`, edit form, `db/install.xml`,
language strings, icon, its libraries and the subject's AMD adapter.

| File | Role |
|---|---|
| `version.php` | component `qtype_chemkbd`, version, `requires` (minimum Moodle), maturity |
| `questiontype.php` | `qtype_chemkbd extends question_type`: save / load the options, import / export, `get_possible_responses` (statistics), random-guess score 0 |
| `question.php` | `qtype_chemkbd_question extends question_graded_automatically`: the response, completeness, **`grade_response`**, correct response, summary, classification, hints |
| `renderer.php` | `qtype_chemkbd_renderer extends qtype_with_combined_feedback_renderer`: `formulation_and_controls`, `specific_feedback`, `correct_response` |
| `edit_chemkbd_form.php` | `qtype_chemkbd_edit_form extends question_edit_form`: the standard fields + the builder (3 tabs) + combined feedback + hints |
| `db/install.xml`, `db/upgrade.php` | the options table (2.3) |
| `classes/grader/*.php` | the grader interface and its implementations (section 6) |
| `classes/privacy/provider.php` | null provider: the plugin stores no personal data beyond Moodle's own attempt data |
| `backup/moodle2/backup_qtype_chemkbd_plugin.class.php`, `restore_...` | the options in course / question backups |
| `settings.php` | admin settings: grading mode, service URL, secret, timeout (6.4) |
| `lang/en/qtype_chemkbd.php`, `lang/he/...`, `lang/ar/...` | the form and messages (Hebrew and Arabic: in the plugin, or through AMOS if published) |
| `amd/src/question.js` | ES module: the student side - starts the library on the attempt / review page |
| `amd/src/edit.js` | ES module: the edit form - mounts the builder core (section 7) |
| `amd/build/*.min.js` | built by Moodle's `grunt amd` (Babel + minify) from `amd/src` |
| (no library copy) | the libraries are loaded from GitHub (2.4); the plugin records the library version it was tested with |
| `templates/*.mustache` | the answer area markup |
| `pix/icon.svg` | the icon in the question bank |
| `tests/` | PHPUnit (grading, import/export, backup), Behat (the attempt in each behaviour) |
| `grader-service/` | not part of the Moodle plugin zip: the Node grading service (6.2), its Dockerfile |

### 2.2 How PHP and JS meet

```
 Moodle page (attempt / review / preview)                       Moodle server
 ┌─────────────────────────────────────────────┐   form post   ┌──────────────────────────────────┐
 │ renderer.php output:                         │ ────────────> │ question engine                  │
 │   <input type=hidden name="q12:3_answer">    │               │  -> qtype_chemkbd_question       │
 │   <div class="chemkbd" data-...>             │               │       ->grade_response()         │
 │   <script type="application/json"> config    │               │            -> grader (section 6) │
 │ amd question.js                              │ <──────────── │  renderer: result -> page        │
 │   -> ChemicalKeyboard.mount(div, cfg, {      │   next page   └──────────────┬───────────────────┘
 │        state, readOnly, onChange })          │                              │ HTTP (or local)
 │   onChange -> hidden input value             │                              v
 │   review: renders the server's result        │               ┌──────────────────────────────────┐
 └─────────────────────────────────────────────┘               │ Node grading service:            │
                                                                │ the same chemical-keyboard.js    │
                                                                │ ChemicalGrammar.compare(...)     │
                                                                └──────────────────────────────────┘
```

- **The answer field** is an ordinary hidden input named `$qa->get_qt_field_name('answer')`. The keyboard writes the
  answer's value text (`H_{2}O`) into it on every change (`onChange`, as `mount` does today). Moodle posts it with
  the page, with Check (interactive / adaptive), with "Finish attempt", and with the autosave of the quiz. No
  special transport, no AJAX call is needed.
- **Starting the JS:** `$this->page->requires->js_call_amd('qtype_chemkbd/question', 'init', [$divid])`. The
  configuration does **not** go in the call's arguments (Moodle warns above about 1 KB of arguments): the renderer
  writes it into the page as `<script type="application/json" id="...">` and the module reads it.
- **Several questions on one page:** each has its own div, hidden input and config; the library already makes ids
  unique (`__chemkbdRuns`). One copy of the library is loaded for the page.
- **Read-only, marks, feedback, right answer:** the renderer passes `$options->readonly`, `$options->marks`,
  `$options->feedback`, `$options->rightanswer` into the JSON - nothing is guessed in the browser.

### 2.3 Data

**Options table** `qtype_chemkbd_options` (one row per question):

| Field | Content |
|---|---|
| `questionid` | the question |
| `config` | the builder's configuration JSON (`formatVersion`, keyboard, `correctAnswer`, `value`, `rubric`, `mistakes`, ...) - the same JSON as the `.chemq` file and STACK-JS, without the platform fields (`inputs`, `review`, `reviewDiv`, `checkButton` goes to 7.2) |
| `correctfeedback`, `partiallycorrectfeedback`, `incorrectfeedback` (+ formats), `shownumcorrect` | Moodle's combined feedback (standard helper) |

Defined through `extra_question_fields()`, so saving, loading, Moodle XML import/export and backup handle the fields
with little extra code. Moodle keeps the question's versions (question bank versioning, 4.0+): every edit is a new
version with its own options row.

**Response** (per attempt step, Moodle's `question_attempt_step_data`):

| Name | Type | Content |
|---|---|---|
| `answer` | `PARAM_RAW` | chemistry: the value text, e.g. `2H_{2}(g)+O_{2}(g)→2H_{2}O(l)`; at most 1000 characters (checked on the server) |
| `latex`, `editor`, `ast`, `unit` | `PARAM_RAW` | math instead of `answer` (2.0); the ASTs as JSON, at most 50 KB together |
| `clientscore` | `PARAM_RAW` | only in browser mode (6.5): the score the browser computed |

The grading mode is a **site** setting, not part of the question: a question exported from lomdot (browser grading)
imports into Petel (server grading) unchanged, and is graded there by the server.

**Not stored:** the feedback text and the comparison result. They are recomputed from (configuration, answer,
language) whenever shown, and cached (6.4). So the feedback is always in the viewer's language, and always agrees
with the current grading after a regrade.

### 2.4 Loading the library

**Decided 2026-11-17: the common libraries stay on GitHub, and only there** - one place for every platform (STACK-JS,
stand-alone pages, the builders, the question types). The plugins keep no copy, and the math and chemistry keyboards
need **no lomdot server** (nor any other site's server): no copy of the libraries there, and with browser grading no
grading server either. (Unlike the drawing libraries such as CoordTransform, which are served from lomdot.)

**How the page loads them.** The AMD shell (`local_kbdcore/question`) adds a plain `<script src="...">` for the
subject's libraries (once per page, also when several questions share it), waits for it to load, then mounts the
keyboards. Plain scripts give the globals (`ChemicalKeyboard`, `ChemicalGrammar`; `MathCheck`, ...) as today.
- **Caution:** Moodle pages have RequireJS. A library must not call an anonymous `define()` when loaded by a script
  tag ("Mismatched anonymous define()"). The chemistry library has no module wrapper; `mathCheck.js`'s UMD checks
  only `module.exports` - both safe. Keep it so.
- If the script cannot be loaded, the question shows a clear message ("The keyboard could not be loaded - check the
  connection and reload") instead of an empty box; the answer already saved is not lost.

**The libraries' address** is part of the plugin (the GitHub address); the site chooses only the version (below). No
mirror is planned.

**Versions - to be decided (2026-11-17). The proposal (the user): N.X.Y, and a site follows the latest Y of its N.X.**
The browser (answer, review, browser grading) and the server grader must run the **same** library version, and a
change that alters grades must not reach a site by itself. GitHub Pages serves only the current file of a path, so:

| Part | Meaning | Reaches a site |
|---|---|---|
| **N** (major) | a break: the configuration or the saved answer format changes | only when the site's setting / the plugin is changed to the new N.X |
| **X** (minor) | new features (new keys, new rubric categories, new options); old questions grade as before | only when the site's setting is changed to the new N.X |
| **Y** (fix) | bug fixes only | **automatically** - the site always gets the latest Y of its N.X |

- Published on GitHub under one path per N.X that always holds its latest fix, e.g.
  `avinat.github.io/chemistryLib/releases/3.7/chemical-keyboard-v4.js` (= 3.7.2 today, 3.7.3 after the next fix), plus
  one path per exact version (`releases/3.7.2/...`) for the record and for tests. The current paths stay for the
  STACK questions and the builders.
- The admin setting (or the plugin's default) names the **N.X**, e.g. `3.7`.
- The grading service follows the same rule: the request carries the site's N.X, the service uses the latest Y of
  it, and its answer reports the exact N.X.Y. The service checks for a new Y every few minutes, so in the short time
  after a fix is published the browser and the server may differ by one Y - acceptable because a Y changes no
  correct grade (that is what makes it a Y).
- The admin page shows the exact version in use in the browser and in the service.
- The rule to keep when releasing: **anything that can change the grade of an existing answer is not a Y**. A fix
  that corrects a wrong grade is the exception to agree on (open 13.8): it is what fixes are for, but it changes marks
  after a regrade.

**Consequences to accept:**
- A fix no longer needs a plugin update on Petel / lomdot - but a broken fix reaches every site on that N.X at once.
  Before a release: the tests (chemTests, mathCheckTests) and the builders.
- The students' browsers fetch the libraries from github.io: the keyboards depend fully on GitHub Pages (accepted -
  the STACK questions depend on it the same way today; the browser cache keeps a loaded library for a while); the
  sites' privacy rules should allow a request to GitHub (the student's IP reaches GitHub; no other data is sent).
- A site with a Content-Security-Policy must allow the libraries' address in `script-src`.

---

## 3. The student side

### 3.1 Attempt page - `formulation_and_controls`

1. The question text (format_text with filters: multilang, MathJax, images).
2. The answer area: the read-only answer box of the library + the keyboard (floating window by default, `docked` as
   an option of the question). Initial content: the last response if there is one, otherwise the initial answer
   (`config.value`).
3. Live while typing (in the browser, no grade, as today): the red "!" writing check; optionally the "Check the
   writing" button (`checkButton`).
4. After Check (interactive / adaptive / immediate): the page comes back from the server with the mark and the
   feedback (3.3) above the answer area, and in interactive mode the "Try again" button.

### 3.2 Response API in `question.php`

| Method | Implementation |
|---|---|
| `get_expected_data()` | `['answer' => PARAM_RAW]` (+ `clientscore` in browser mode) |
| `is_complete_response()` | the answer is not empty and is not the initial answer unchanged (the rule `onChange` uses today) |
| `is_gradable_response()` | same as complete: an unchanged initial answer is "not answered" |
| `get_validation_error()` | "Write your answer" / "Your answer is still the initial answer" (shown by Check on an incomplete answer) |
| `is_same_response()` | the answers equal as strings (no new step, no new penalty for a repeated Check) |
| `summarise_response()` | the answer as plain text: the value text with `_{...}` / `^{...}` removed in PHP (`2H2(g)+O2(g)→2H2O(l)`) - a regex, no grader needed |
| `get_correct_response()` | `['answer' => correctAnswer]` - used by the preview's "Fill in correct responses" and by statistics |
| `grade_response()` | the grader (section 6) -> `[fraction, question_state::graded_state_for_fraction(fraction)]` |
| `classify_response()` | the matched common mistake / correct / other (8.6) |
| `clear_wrong_from_response()` | back to the initial answer (hint option "clear incorrect", 8.3) |
| `get_num_parts_right()` | not meaningful (one answer): `shownumcorrect` stays off |

Grading happens **only on the server**, in `grade_response`, called by the question behaviour: on Check, on submit,
on regrade, and for "Fill in correct responses".

### 3.3 Review page and the feedback

On the review page (and after Check) the renderer asks the grader for the full result of the last graded answer
(from the cache, 6.4) and gives it to the JS as JSON. The JS renders it with the library's existing parts:

| Shown | Library | Moodle condition (review options) |
|---|---|---|
| The student's answer, read-only | `ChemicalKeyboard` `mode:"readonly-errors"` | always |
| The marking of errors in the student's answer | `setComparisonFeedback(result, "student", answer)` | `$options->rightanswer` (the marks give away the answer - as the builder's `review.reference` decided) |
| Correct / partial / incorrect colour and icon of the answer box | the renderer (`$options->correctness`) | "Whether correct" |
| The grade line ("90%") | `renderComparison` summary | `$options->marks` (Moodle also prints the mark itself) |
| The detailed evaluation (penalty lines, errors) + the teacher's mistake message | `renderComparison` details | `$options->feedback` (specific feedback) |
| Combined feedback (correct / partly / incorrect text) | Moodle | `$options->feedback` |
| General feedback | Moodle | `$options->generalfeedback` |
| "The correct answer is:" + the reference, marked | `correct_response` -> a read-only keyboard with `setComparisonFeedback(result, "reference", ...)` | `$options->rightanswer` |
| Response history (each step's answer) | `summarise_response` | `$options->history` |

**To check (P0 spike):** that `renderComparison` and `setComparisonFeedback` work from a result that went through
`JSON.stringify` / `JSON.parse` (no functions, no shared objects, no DOM in it). If not: the browser recomputes the
result for the display (the same library version), and the server result is used only for the mark.

---

## 4. Multilang

| Text | How |
|---|---|
| Question text, general feedback, combined feedback, hints | Moodle's filters - `<span lang="he" class="multilang">` or `{mlang he}...{mlang}` (filter_multilang2), as in every question type |
| The teacher's common-mistake messages (Didactics tab) | stored in the config, shown through `format_text` with the question's context, so the same filters apply |
| Keyboard, element names, generated feedback | the library, in `he` / `ar` / `en`: the plugin maps `current_language()` (`he`, `he_kids` -> he, `ar` -> ar, anything else -> en) unless the question sets a fixed language |
| Feedback on the server | the grader gets the viewer's language: a teacher reviewing in English sees English, the student saw Hebrew - the stored data is the same answer |
| The edit form | the plugin's language strings (lang/en, he, ar); the builder core uses its own 3-language strings with the teacher's Moodle language |

---

## 5. Question behaviours, penalties, tries

Everything here is Moodle's - the question type only has to be a correct `question_graded_automatically`.

| Feature | Moodle | What the question type must do |
|---|---|---|
| Deferred feedback | graded on "Submit all and finish" | `grade_response` |
| Immediate feedback | Check once, then the answer is locked | same |
| **Interactive with multiple tries** | Check; when wrong: the hint of that try, "Try again"; mark = fraction − penalty × (tries used − 1) | hints in the form (`add_interactive_settings`), `clear_wrong_from_response` |
| **Adaptive mode** (with / without penalty) | Check as often as wanted; each graded wrong Check costs `penalty` | `is_same_response` (a repeated identical Check is free) |
| **Penalty for each incorrect try** | the standard `penalty` field of the edit form (default 33.3%) | nothing |
| Deferred / immediate with CBM | certainty-based marking | nothing |
| **Each attempt builds on the last** (quiz setting) | the new attempt starts from the last response of the previous one | the renderer starts from the response if there is one, not from `config.value` (3.1) - a Behat test for it |
| Re-attempt a single question (quiz "Allow redo within an attempt") | a new copy of the question in the same attempt | nothing |
| Manual grading override / comment | the teacher changes the mark | nothing |
| Regrade | the quiz calls `grade_response` again for every stored response | works in server modes only (6.5) |

### 5.1 Hints (interactive mode)

Standard hint fields: a text per try (multilang) + "Clear incorrect responses" (resets the answer to the initial answer
for the next try; otherwise the next try starts from the student's answer - the usual "try based on the last answer").
"Show the number of correct responses" is hidden (one answer).

Optional, later: a hint can switch on extra help in the next try, e.g. the writing check or the reference's
substances. Not in the first version.

---

## 6. Grading

### 6.1 Grader interface (PHP)

```php
interface \qtype_chemkbd\grader\grader {
    /** @return result {score 0..1, correct bool, errors[], notes[], mistake int|null, libversion string} */
    public function grade(string $configjson, string $answer, string $lang): result;
}
```

Implementations, chosen by the admin setting (6.4):

| Mode | How | Where it fits |
|---|---|---|
| **Service** (recommended for Petel) | HTTP POST to a Node service that loads the same library files | any Moodle; one service can serve several Moodle sites and both subjects |
| **Local Node** | `proc_open('node grade.js')` on the Moodle server, the library files from the plugin | a self-hosted Moodle with Node installed |
| **Browser** (lomdot's choice) | trusts `clientscore` from the browser - the same trust as STACK today | sites that run no grader; 6.5 |
| PHP port | the comparison and rubric rewritten in PHP | **not recommended**: the library is ~300 KB; two engines that must give identical grades |
| V8Js | a PHP extension that runs JS | rarely available on hosts; not planned |

### 6.2 The grading service

Checked 2026-11-17: `ChemicalGrammar.compare` already runs in Node with no DOM - the library file loaded in a `vm`
context with `window = globalThis`, three answers graded in 0-3 ms with the rubric (100%, 80%, 75%), Hebrew feedback
texts included. The only library change: the wrapper `(function (global) {...})(window)` must accept a missing
`window` (`typeof window !== "undefined" ? window : globalThis`) - section 11.

```
POST /grade            (Authorization: Bearer <shared secret>)
{ "subject": "chemistry", "config": {...}, "response": {"answer": "H_{2}+O_{2}→H_{2}O"}, "lang": "he" }
{ "subject": "math",      "config": {...}, "response": {"ast": {...}, "unit": null},     "lang": "he" }

200 { "score": 0.8, "correct": false,
      "errors": [{"code":"wrong-coefficient","description":"...", ...}], "notes": [...],
      "mistake": null, "libversion": "3.7.0" }

GET /version   ->  { "chemistry": "3.7.0", "math": "0.11.0" }
```

The service turns each checker's own result into this common shape (chemistry: `score.total / 100`, the errors;
math: `grade / 100`, the feedback items), so the PHP side has one result format for both subjects.

- About 100 lines of Node (built-in `http`, no framework), a Dockerfile, a health check. Stateless: no database,
  scales by running more copies.
- Limits: the request size (config + answer < 64 KB), a time limit per grade (a `vm` timeout), the shared secret.
- The same idea STACK uses for Maxima (the optional "MaximaPool" / goemaxima server), so Moodle administrators know the
  pattern.

### 6.3 What the plugin does with the result

- `grade_response` uses `score` (with a matched mistake: the mistake's score, as the library already does).
- The renderer uses the whole result for the feedback (3.3).
- `classify_response` uses `mistake` (8.6).

### 6.4 Admin settings and caching

| Setting | Default |
|---|---|
| Grading mode | service / local Node / browser |
| Service URL, shared secret, timeout | -, -, 5 s |
| Node path (local mode) | `node` |
| When the grader cannot be reached | the response is "needs grading" (Moodle's manual-grading state) and a message is logged; never a silent 0 |

Results are cached in Moodle's cache API (MUC, application cache), key = hash(libversion, config, answer, lang). A
review page with 30 questions then costs at most 30 fast lookups; regrade after a config change misses the cache by
construction.

### 6.5 Browser mode (lomdot)

lomdot will run the question types with **client-side grading** (decided 2026-11-17), so this mode is a full mode with
the same features as the server modes, except where noted.

How it works:
- While answering, the JS grades after every change, as `mount` does today, and writes `clientscore` (0..1) next to
  the answer fields. Moodle posts both.
- `grade_response` takes `clientscore`, clamped to 0..1. No `clientscore` (the script failed, an old page) -> the
  response is left for manual grading, never a silent 0 (P0: confirm that the behaviours accept that state from a
  `question_graded_automatically`).
- `get_correct_response` (the preview's "Fill in correct responses") adds `clientscore = 1`.
- The feedback on the review page is computed in the viewer's browser from the stored answer, in the viewer's
  language, with the plugin's library version - the same display code as in server mode (3.3), only the result comes
  from the browser.

What it cannot do, written in the admin settings and in a note of the edit form:

| Limit | Consequence | Mitigation |
|---|---|---|
| The score comes from the student's browser | a student with the developer tools can post `1` (as with STACK today) | fine for practice and formative quizzes; for exams, server mode |
| Regrade keeps the stored score | after a change of the reference / rubric / mistakes, existing attempts keep their marks | the answers are stored, so a later switch to server mode regrades everything correctly. Optional later: a "regrade in my browser" page for the teacher (loads the responses, grades them with the library, saves the marks as manual grades) |
| The review feedback is recomputed with the current library | after a library fix (a new Y, 2.4) the feedback can differ from the stored mark | the mark line shows Moodle's stored mark, not a recomputed one |
| The mark and the feedback can differ if the question changed after the attempt | Moodle's question versions: the attempt keeps the version it was made with, so this does not happen | - |

The answering page is the same in both modes; only `grade_response` and where the review result comes from differ.

---

## 7. The edit form (teacher)

### 7.1 Layout

Moodle's `question_edit_form` is a sequence of sections. The builder's 3 tabs are one section:

1. **General** (standard): category, name, question text (editor, multilang), default mark, general feedback, ID
   number, tags.
2. **Keyboard and answer** (the builder core, `amd/src/edit.js`), with its own 3 tabs:
   - **Keyboard** - student language (system / fixed), the element keys, molecule keys, ion / state / condition keys,
     auto subscript, nuclear / lipids, copy-paste, multistage, window width, docked / floating; the live preview.
   - **Check** - the reference answer (typed with the keyboard), isomers, the rubric table; "Student answer" to try
     an answer and see its grade and feedback.
   - **Didactics** - the initial answer, the common mistakes with their score and feedback (multilang text).
   The core reads and writes one hidden form field `config` (the JSON); Moodle saves it.
3. **Combined feedback** (standard): for any correct / partially correct / incorrect response.
4. **Multiple tries** (standard): penalty for each incorrect try, hints.

The builder's tab 4 (exercise file) and tab 5 (question code) disappear:
- storage = the question bank; sharing = Moodle XML export / import, question bank sharing, backup;
- an **"Import a .chemq file"** button in the section loads an existing builder file into the form (the same reader as
  the builder's Open), so the existing questions move over without retyping.

### 7.2 What changes in the configuration

| Builder field | In the question type |
|---|---|
| `review` (grade / reference / details) | dropped - Moodle's review options (3.3) |
| `inputs`, `reviewDiv`, `questionId` | dropped - the plugin controls the page |
| `libraryUrl` | dropped from the question - the site's setting (2.4) decides the address and the version |
| `checkButton` | kept (the writing check while answering, no grade) |
| `language` | kept ("system" = Moodle's current language) |
| everything else | unchanged |

### 7.3 Validation on save (`validation()` in the form, PHP)

- `config` is valid JSON of a known `formatVersion`; the reference answer is not empty.
- With a server grader: the reference answer graded against itself must give 100% (catches a reference with writing
  errors); each common mistake must not equal the reference. Errors are shown at the section, in the teacher's
  language.
- Without a server grader: the same checks run in the browser before submit (the builder already does them).

### 7.4 Preview

Moodle's question preview lets the teacher choose the behaviour (deferred, interactive...), the review options and
"Fill in correct responses" - a free test of everything in section 5. The builder's "Student answer" box stays for
the quick check while editing.

---

## 8. Other Moodle features

| # | Feature | Notes |
|---|---|---|
| 8.1 | Question bank, categories, versions, tags | standard |
| 8.2 | Moodle XML import / export | the options through `extra_question_fields`; the config JSON in a CDATA element |
| 8.3 | Hints with "clear incorrect" | 5.1 |
| 8.4 | Backup / restore, course copy | the options table; no files (unless images in the mistake messages: `move_files`) |
| 8.5 | Privacy (GDPR) | null provider; answers are in Moodle's question attempt tables |
| 8.6 | **Quiz statistics / responses report** | `get_possible_responses`: one class per common mistake + "correct" + "other". The item analysis then shows how many students made each mistake the teacher defined - a gain over STACK, where the answers are opaque JSON strings |
| 8.7 | Random questions, question in several quizzes | standard |
| 8.8 | Moodle app | later: `classes/output/mobile.php` + a template; the keyboard works on touch already |
| 8.9 | Accessibility | the hidden input has a label; the keyboard keys are buttons with names (to review) |

---

## 9. Moving from STACK

- New questions: the question type. Existing STACK questions keep working (the library keeps `mountStackJs`).
- **Conversion tool** (later): reads a Moodle XML export of STACK questions, finds the `ChemicalKeyboard.mountStackJs({...})`
  call in the question text, takes the config, and writes a Moodle XML of `qtype_chemkbd` questions (the question
  text without the hidden inputs and the iframe). Can live in the builder ("Convert a STACK export...").
- Attempts already made in STACK are not converted.

---

## 10. Security

- Server modes: the mark comes only from the server; the browser posts only the answer.
- The answer is limited in length and is only parsed, never evaluated; the service runs the library in a `vm` context
  with a time limit.
- The service: shared secret, HTTPS, not exposed beyond the Moodle servers if possible.
- The config JSON and the mistake messages are written into the page escaped (JSON in `<script type="application/json">`,
  `<` as `<` as the builder already does); messages pass through `format_text` (cleaned like any question text).

---

## 11. Library changes (useful on every platform)

| # | Change | Size |
|---|---|---|
| 11.1 | The wrapper accepts no `window`: `(function (global) {...})(typeof window !== "undefined" ? window : globalThis)`; nothing touches `document` at load (true today) | tiny |
| 11.2 | `ChemicalGrammar.compare` accepting the value text directly - **already the case** (checked) | - |
| 11.3 | The comparison result JSON-safe, and the review renders from a parsed result (3.3 spike) | small / to check |
| 11.4 | The matched common mistake (for statistics): already in the result as the error `{code:"teacher-mistake", mistake: n}`; the service lifts it to `mistake` | none in the library |
| 11.5 | **Builder core split** (old note 5.5): the 3 tabs mountable in a container, "config in, config out", strings in the teacher language - used by the stand-alone builder and by the Moodle form | large - the main front-end work |
| 11.6 | `grade.js` (CLI: JSON in, JSON out) and the service, in `grader-service/`, with tests from `chemTests.js` run in Node | medium |

---

## 12. Plan and effort (rough)

| Phase | Content | Result |
|---|---|---|
| P0 spikes (3-4 days) | 11.1 + the Node service for both checkers with chemTests / mathCheckTests; 11.3 rendering from JSON; the math `editor` -> `ast` check (2.0); the 3-plugin skeleton (`local_kbdcore` + two thin qtypes, each showing in the chooser) with the keyboard in a quiz storing the answer | the risks known |
| P1 chemistry on Petel | `local_kbdcore` (base classes, graders, settings) + `qtype_chemkbd`: edit form with the builder core (11.5), server grading (service, or browser mode until Petel's service runs), deferred and interactive behaviours, review options, combined feedback, hints, penalties, multilang | Petel's teachers write and use questions |
| P2 math on lomdot | `qtype_mathkbd`: the math adapter, the playground core as the edit form, browser mode (6.5) | lomdot's teachers use math questions without STACK |
| P3 | import / export, backup, `.chemq` / `.mchk` import, statistics classes, Behat tests, Hebrew / Arabic language packs | ready for wide use |
| P4 | STACK conversion tool (both subjects), Moodle app, local Node mode, "regrade in my browser" | migration |

Building chemistry first on Petel proves the shared part with a server grader; math on lomdot then adds only the
math adapter and runs in browser mode, which needs no infrastructure.

Skills needed: Moodle plugin PHP (question engine API), the AMD build, the library itself. The edit form (11.5) and
the question engine details are the bulk.

---

## 13. Open decisions

1. ~~Chemistry only, or one plugin for both~~ - **decided 2026-11-17**: one code base, two question types (2.0).
2. **Petel's grading mode and who runs the service** (Weizmann's servers, a cloud container)? Until it runs, Petel can
   start in browser mode and switch later - the stored answers are then regraded by the server. (lomdot: browser
   mode, decided.)
3. **Installation:** Petel and lomdot will install the plugins (decided); still to learn: their Moodle versions
   (13.6) and their process for plugin updates (library fixes do not need one - 2.4).
4. **Several answer fields in one question** (the multi-stage process, `MULTIPART-DESIGN.md`): a later version where
   the question text has placeholders `[[1]]`, `[[2]]` each with its own config and weight (like `qtype_multianswer`
   / Formulas). Not in P1 - the response design (one `answer` per part: `answer1`, `answer2`...) should not block it.
5. Publish in the Moodle plugins directory (review, AMOS translations) or keep it private.
6. The Moodle versions of Petel and lomdot (4.1 LTS? 4.5 LTS? 5.x) - decides the minimum `requires` and the
   directory layout.
7. ~~The plugin names~~ - **decided 2026-11-17**: left to the plugin's developer (the chooser titles in he / ar / en
   too).
8. **Library versioning - TBD.** The proposal N.X.Y (2.4): agree on it; on what may go into a Y (in particular a fix
   that corrects a wrong grade); the folder layout on GitHub; and a release script that runs the tests, sets the
   version in the file and copies it to `releases/N.X/` and `releases/N.X.Y/`. Today's numbers (chemistry 3.7.0, math
   checker 0.11.0) would continue in this scheme.

---

## 14. From the note of 2026-10-13 (still valid)

- **5.1 `getValueText()`** - done (library 2.1.0): the answer in value notation with an exact round trip. It is the
  question type's response format.
- **5.2 `ChemicalGrammar.summary` and 5.3 `renderReview`** - dropped: the review is built from `compare`,
  `setComparisonFeedback` and `renderComparison`, as `runQuestion` does. The renderer's JS (3.3) is the same
  composition.
- **5.4 UMD wrapper** - replaced by 11.1 (Node) and 2.4 (plain script in Moodle, no anonymous `define`).
- **5.5 builder core**, **5.6 documented config format** - still needed (11.5; the PHP validation of 7.3 mirrors the
  format).
