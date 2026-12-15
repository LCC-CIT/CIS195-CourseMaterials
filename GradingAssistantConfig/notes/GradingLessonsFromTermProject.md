# Apply the term project's grading lessons to CIS 195 Labs 1–9

## Context

Labs 2–9 were last revised on Dec 13 (`1d3c4b1`). Since then nearly every CIS195 config and rubric change has been for the term project only. The question was which of those changes the labs need too.

I read the Dec 13–14 diffs, then ran today's lab configs over the real Lab 3–9 submissions (18–24 per lab) in a scratch folder. I tried the lab-specific scoring changes the same way. Most lost points are deserved. Some are config misses that the term project has already fixed.

**Already shared by every lab, nothing to do:** the relaxed HTML check, no error for a missing `lang`, and the clearer comments in cells shared by several checks.

## Changes to make

All paths are in `CIS195-CourseMaterials`. Points per rubric row stay the same. "S" numbers are anonymous students.

### 1. Work that is right but in the wrong place or under another name

| Lab | Term project lesson | Change | Effect on this term's submissions |
|---|---|---|---|
| 4 | Embedded style: half for having one, half for the right place (`7dd96d8`) | Embedded style and in-line style: 1 point anywhere + 1 on the home page. Home page pattern also accepts `Home.html` and `index.html.html`. "3 rules" counts embedded rules on any page. | S7 and S14 +10, S20 +7, S9 +6 |
| 5 | Nav bar: a row of links counts, with separate points for `<nav>` (`960366d`) | 4 points by page for a nav bar, 1 for a `<nav>` element. Use three or more nearby links, not the term project's four. | S19 +4, S9 +1 |
| 5 | Styling found by class name (`nav_styled`) | Header background also accepts classes such as `.page-header`, as Lab 6 already does | S8 +2 |
| 7 | Header row accepts `header` or `h1` | Accept a page `<h1>` (**your choice**) | 7 students +1 |
| 7 | Styling found by class name | Form background accepts classes such as `.entry-form` | S14 +2 |
| 7 | Found while checking, not a term project change | Name row accepts first/last name fields | S4 and S11 +3 |
| 9 | A `thead` row counts as headings (`49f1155`) | Part 1 "A row of headings" accepts a `thead` row. Part 2 still needs 7 `<th>`. | S2 +2 |

### 2. Don't charge twice for one mistake

- **Labs 4, 5, 6 (your choice):** score HTML once and CSS once.
  - Lab 4: C10 HTML (3), C23 CSS (4).
  - Lab 5: C12 CSS (2), C23 HTML (2).
  - Lab 6: C13 HTML (2), C21 CSS (2).
  - A few students with CSS errors would score lower.
- **Lab 2:** missing alt text costs points in "Best practices" and in both syntax rows. Turn `wcag/h37` off for this lab, as in `b166c05`. Leave it on for Labs 3–9, which have no alt text row.

### 3. Count the share, not just one

- **Lab 2 alt text:** today one image with any `alt`, even an empty one, earns full marks. Use the term project's `img_with_alt` out of `img_all`.
- **Lab 7 labels:** the rubric says "all input elements" but the check stops at 5. Score labels out of the form's inputs. No score changes this term.

### 4. Comments students can understand

- **Labs 2–6** still say things like `Missing (only 0 found)` or show raw selectors. Add `stockComments`, `successMsg` and `failMsg` to the config rows, worded like `d20591a` ("Navigation bar on some pages").
- **Labs 7 and 9:** remove the grader's notes "(checked by hand)" and "(check that it's a different color)", as `603be0c` did.

### 5. Rubrics that agree (your choice: the Grade sheet is correct)

- **Pages students see, Labs 4, 6, 7, 9:** update the existing `.htm` pages so links keep working. Lab 4's page gives 5 points for publishing (now 0), and Lab 7's has no e-mail row.
- **Rubric sheets in the `.ods` files:** Lab 4 differs from its Grade sheet on five rows. Lab 9 says the footer uses `rowspan`; the instructions and Grade sheet say `colspan`.
- Edit only `content.xml` inside each `.ods`, so macros, styles and the Grade sheet stay untouched.

### 6. Small items

- **Lab 1:** use the term project's bounded head-comment pattern, require non-empty alt text, and add its solution folder under `calibration`.
- **`GradingAssistantConfig/README.md`:** it still says the citstudent rows are manual and the term project writes text reports.

## Term project changes that should not be copied

- **`outOf: "pages"` in Labs 4 and 5.** Those labs have a fixed four pages. Students who also handed in Part 1 copies would lose points (Lab 4 S3 would drop from 4 to 2). Keep `minCount: 4`.
- **Same header, nav and footer on every page.** No lab rubric asks for it.

## Not included

- **Regrading this term.** You skipped that question, so nothing is regraded or posted. Labs 3–9 were posted Dec 11 under a stricter HTML check: today's configs alone would raise 25 posted grades and lower none. Four of those grade files are marked reviewed.
- **Lab 1 as a real 40-point rubric.** It still gives 1 point per check in a text report. That is a separate task.
- **Example solutions for Labs 4–9.** The term project gained one to check its config against; these labs have none.

## Verification

1. Load and validate every lab config with `loadLabConfig`.
2. Run `node bin/grade.js CIS195 LabNN --calibrate` for Labs 1–4.
3. Rerun the scratch comparison on Labs 3–9. Section 1 should match the table above; list every score change from section 2 for you to see.
4. Compare each Rubric sheet and published page with its Grade sheet, row by row. Confirm each edited `.ods` opens in LibreOffice with its macros.
5. Commit to `main` in `CIS195-CourseMaterials`; push only if you ask. The grader itself needs no changes.
