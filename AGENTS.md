# gpt-desk: reading jobs for Codex

This repository holds reading jobs ("bundles") for the PSX tracker and the US tracker. Each bundle is a folder under
`bundles/` with an `INSTRUCTIONS.txt` and one text file per report, named by its label (like `N04-007.txt`).
Your answers are checked by code in the trackers: every figure must be printed in the report and every quote found in it
word for word. A guess is refused and wastes the job, so leave an answer empty rather than guess.

## How to do a job

1. The user names a bundle, for example "notes_left_05", "mpack_93" or "qpack_16". Find it under `bundles/`.
   If the user says "next", take the first bundle (in folder name order: notes, then quarter, then us) that has no
   answers file in `answers/` yet.
2. Read its `INSTRUCTIONS.txt` and follow it exactly, for every label file in the folder.
3. Read each report file yourself, as a reader. You may open and page through files with any tool, but never write a
   script that extracts, searches for or computes the answers (no regex or keyword pulling of figures): a figure found by
   a script is not a reading. Never use the web. Use only what is printed in that file and never mix companies.
4. Copy figures exactly as printed. Never compute, convert, round or guess. If the answer is not printed, leave it empty
   (null or an empty quote, as the instructions show). An answer like "clean" or "yes" needs its own quote from the file.
5. Write ONE JSON file: `answers/<the file name INSTRUCTIONS.txt asks for>` (for example `answers/answers_nleft05.json`),
   an object whose keys are the labels and whose values are the JSON the instructions ask for. Every label of the bundle
   must be a key. If you run out of time, save what is done as `answers/<name>_partK.json` and say which label is next.
6. Change nothing else in the repository. Do not edit bundles, this file or anything outside `answers/`.

## Checks before you finish

- The file is valid JSON and every key is a label of that bundle.
- No figure appears that is not printed in its report file.
- Report in one line: the bundle, how many labels answered, how many left empty.
