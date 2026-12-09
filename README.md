# AI / ML Academy — GitHub Pages

A self-contained, dark navy/blue AI and Machine Learning course site. It includes 12 modules, 56 lessons, 77 interview questions and answers, worked examples, inline architecture diagrams, knowledge checks, searchable lessons, study notes, and lesson/question progress tracking.

## Deploy to GitHub Pages

1. Create a GitHub repository (for example, `ai-ml-academy`).
2. Upload **both** `index.html` and `course-data.js` to the same directory in the repository. Keep `README.md` alongside them if you like.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose your branch (usually `main`) and folder (`/(root)` if the files are in the repository root, or `/docs` if you placed them in `docs`). Save.
6. Open the Pages URL GitHub provides.

No build step, package installation, framework, API key, or server is required. The site is plain HTML, CSS and JavaScript.

## Local progress storage

The course saves completed lessons, completed interview questions, quiz choices, notes, the last-opened lesson, and scroll position in the browser. It uses **IndexedDB** (`AIMLAcademyProgress`) with a **localStorage** fallback.

Browser storage is scoped to the website's origin. For example, progress on `http://localhost:8000` is separate from progress on your GitHub Pages URL. Different browsers/devices and different site domains also have separate progress. Clearing the browser's site data can erase saved progress.

Use **Export progress** in the course header to download a JSON backup. The current build supports exporting and resetting progress; it does not yet provide an import button.

## Files

- `index.html` — the complete responsive course interface and app logic.
- `course-data.js` — module, lesson, examples, diagrams, interview Q&A and quiz content.

Keep these two files together. The course data is loaded by a relative script path (`course-data.js`).
