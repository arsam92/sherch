# Sherch — Research Assistant

A lightweight Persian-first web research workspace built with plain HTML, CSS and JavaScript.

## Read-before-summary workflow

1. Search the web for the user's topic.
2. Retrieve readable page content for up to five top results.
3. Extract topic-relevant sentences from the retrieved content.
4. Show a short, source-linked set of key points plus the original page links.
5. Export the report as Markdown.

The web search and page-reading step uses the Jina Reader Search endpoint:

- `https://s.jina.ai/<encoded-query>`

Jina's Search endpoint returns the top web results together with readable page content. See the [Jina Reader documentation](https://github.com/jina-ai/reader).

## What the summary is — and is not

The current summary is **extractive**: it selects relevant sentences from the source text and keeps a short excerpt per source. It is not a generative AI model paraphrasing the sources, and it does not independently verify every claim. Open the source links to review context and publication dates.

If the web-reading service is unavailable, the app falls back to Wikipedia search snippets and OpenAlex abstracts. These are clearly labeled as summaries/abstracts rather than full pages.

For a future natural-language AI synthesis, connect an LLM through a backend or serverless function. Do not put private API keys in the browser JavaScript.

## Run locally

No package installation is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Enter a topic and start research.

An optional local server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. Internet access is required.

## Enable GitHub Pages

In this repository, open **Settings → Pages**.

Under **Build and deployment**, choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save.

The project URL is:

https://arsam92.github.io/sherch/

## Portfolio integration

The Sherch project card links to the live app from the personal portfolio repository `arsam92/index.html`.

## License

MIT
