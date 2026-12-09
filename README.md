# AI / ML Academy — GitHub Pages

A self-contained static learning site for AI and Machine Learning. The refreshed course uses a flat charcoal dark theme with blue accents, larger reading typography, and interactive visual walkthroughs. Existing lesson explanations, code examples, interview answers and quizzes are preserved.

## Files

- `index.html` — course interface, interactive visual labs, progress tracking.
- `course-data.js` — all course modules, lessons, explanations, examples, Q&A and quizzes.
- `course-data.js.txt` — same data in a text-download-friendly filename; rename to `course-data.js` if needed.

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html` and `course-data.js` to the repository root (same folder).
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Open the published Pages URL.

No Node.js build, API key or server is required.

## Progress and privacy

The site stores lesson completion, question completion, quiz answers, notes, last lesson and scroll positions in the browser using IndexedDB with a localStorage fallback. Data is local to that browser and site origin. Use **Export progress** to make a JSON backup.

## Interactive visuals

Lessons include manipulable demonstrations such as train/test splitting, classification thresholds and confusion matrices, regression fitting, gradient descent, neuron activation, tokenization, self-attention, cosine similarity, RAG retrieval, agent loops, convolution filters, LoRA parameter estimates, diffusion denoising, token-cost estimates, guardrail checks, clustering and production drift. These are teaching models; where simplified or synthetic, the relevant lab labels state that limitation.
