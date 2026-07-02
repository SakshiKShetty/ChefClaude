# Chef Claude

A React app that turns whatever ingredients you have on hand into a recipe suggestion, powered by the Claude API.

## What it does

- Add ingredients one at a time to your list
- Once you have more than 3 ingredients, click **"Get a recipe"**
- The app sends your ingredient list to Claude (`claude-3-haiku`) with a system prompt asking for a recipe using some or all of them
- The response (formatted in Markdown) is rendered on the page as a recipe recommendation

## Tech stack

- React (Vite)
- Anthropic SDK (`@anthropic-ai/sdk`) for recipe generation
- `react-markdown` for rendering the AI response
- Hugging Face Inference SDK included as an alternate provider (Mixtral-8x7B), not wired into the UI flow

## Project structure

```
├── index.html
├── index.jsx
├── App.jsx
├── Header.jsx
├── Main.jsx
├── ai.js                        # Claude / Mistral API calls
└── components/
    ├── IngredientsList.jsx
    └── ClaudeRecipe.jsx
```

## Running locally

```bash
npm install
npm start
```

You'll need to set an `ANTHROPIC_API_KEY` environment variable (and optionally `HF_ACCESS_TOKEN`) for recipe generation to work.

## Note

This calls the Anthropic API directly from the browser (`dangerouslyAllowBrowser: true`), which exposes the API key client-side. Fine for local experimentation — not safe to deploy as-is. A production version would need a backend/serverless proxy to keep the key private.

---
Built as part of Scrimba's Fullstack Developer Path.
