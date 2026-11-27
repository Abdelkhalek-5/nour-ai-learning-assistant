# Nour — AI & Chatbots Learning Assistant

A responsive, static learning chatbot prototype for the **Learning Assistant** track. It explains AI, machine learning, NLP, chatbot design, offers a short quiz, and links to further learning resources.

**Live chatbot:** [https://abdelkhalek-5.github.io/nour-ai-learning-assistant/](https://abdelkhalek-5.github.io/nour-ai-learning-assistant/)  
**Public repository:** [https://github.com/Abdelkhalek-5/nour-ai-learning-assistant](https://github.com/Abdelkhalek-5/nour-ai-learning-assistant)

## Run it

Open `index.html` in a modern browser. The app uses no build step, server, API key, or external AI service. For a local web server, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## How the chatbot works

`knowledge.js` is a small, curated Q&A knowledge base. `app.js` normalizes the user's text, compares it with topic keywords, and returns the closest supported answer. If the match is weak, the bot offers supported topic buttons. It is a transparent rule-based prototype, not a generative AI chatbot. Helpful/unhelpful ratings are saved in the current browser's local storage only.

## Publish with GitHub Pages

1. Create a GitHub repository and upload these project files to the `main` branch.
2. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
3. The included `.github/workflows/deploy.yml` publishes the static app after each push to `main`. Wait for the workflow to finish successfully.
4. Copy the published URL from **Settings → Pages**. A project URL usually looks like `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.
5. Open the URL in a private/incognito window and on a phone to check access and layout. Share that public page URL with testers.

To embed the published page on another site, add an iframe using the live URL:

```html
<iframe src="YOUR-PUBLISHED-PAGE-URL" title="Nour AI learning assistant" width="100%" height="680" loading="lazy"></iframe>
```

The site is live at https://abdelkhalek-5.github.io/nour-ai-learning-assistant/ and is deployed from the public repository above using GitHub Actions.

## Submission checklist

- [ ] Add real screenshots to `evidence-checklist.md` as the project is built and tested.
- [ ] Ask at least three people to try the published site; record their actual comments in the report.
- [ ] Update results and challenges from real test observations; do not present the sample conversation as user research.
- [x] Publish on GitHub Pages and add the working public link.

## Files

- `index.html`, `styles.css`, `app.js`, `nour-avatar.svg`: chatbot interface, avatar, and behavior
- `knowledge.js`: editable Q&A and resource links
- `.github/workflows/deploy.yml`: automatic GitHub Pages deployment
- `project-report.md`: short report draft with transparent placeholders
- `presentation.html`: self-contained slide deck; use browser print to save as PDF
- `evidence-checklist.md`: screenshot and user-feedback log template
