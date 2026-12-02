# Pattern Recognition Study Hub

A dark, mobile-friendly static website for Chapters 1–3. No backend, installation, API key, account or framework required.

## Deploy on GitHub Pages

1. Create a GitHub repository (for example, `pattern-recognition-study`), public if using GitHub Free.
2. Upload the contents of this ZIP to the repository root (not a containing folder). `index.html` must be at the root.
3. Commit the files to `main`.
4. Open repository **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. After GitHub finishes deploying, copy the published URL from Settings → Pages. It typically follows `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Files

- `index.html`: Complete website with embedded question data. Open locally in any modern browser or deploy as-is.
- `question-bank.json`: Editable/exportable question bank with original questions, options, suggested answer letters, and explanations.
- `.nojekyll`: Disables Jekyll processing on GitHub Pages.

The JSON is also embedded in the HTML for offline use. If you edit the JSON, replace the JSON inside the `question-data` script element in `index.html` with the updated array (escape `<` as `\u003c` in the embedded copy). Keep both synchronized.

## Source and limitations

The supplied `اسئلة.pdf` contains 51 questions but no official answer key. Original wording, option order and numbering are preserved except PDF line wrapping. Answers and explanations were inferred from the question content; review them before distribution. The revision guide summarizes the tested topics, not the full lecture materials. The site is for practice, not secure proctored exams: students can access the bank and inspect client-side answers. No student data is sent to a server. The last attempt score is saved in the student's browser when local storage is available; refreshing during an attempt discards progress. Default practice is untimed; students may choose an optional time limit. No external dependencies.

