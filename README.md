# Sherch — Research Assistant

A lightweight Persian-first research workspace built with plain HTML, CSS and JavaScript.

## Live search sources

- **Wikipedia** — encyclopedia search in Persian or English, depending on the query language.
- **OpenAlex** — scholarly works, publication years, author names, journals and available abstracts.

The app retrieves source records directly from these public APIs in the browser. Results are linked to their original pages and can be copied or exported as Markdown.

## Important scope note

This first version is a multi-source research and discovery assistant. It does **not** yet connect to a generative AI model, search every public website, or independently verify every claim. The report introduction describes the retrieved result set; source excerpts and abstracts remain attributed to their original records. Always open and review sources before relying on them.

A future AI synthesis feature should be connected through a small backend/serverless function so that API credentials are not exposed in browser JavaScript.

## Run locally

No package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Enter a topic and start a search.

An optional local server can be used:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

Internet access is required for live searches.

## Enable GitHub Pages

In this repository, open **Settings → Pages**.

Under **Build and deployment**, choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save.

The project URL will be:

https://arsam92.github.io/sherch/

## Owner site integration

The Sherch project card is linked from the personal portfolio repository `arsam92/index.html`.

## License

MIT
