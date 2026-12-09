# Sherch — Research Assistant

A lightweight Persian-first web research workspace built with plain HTML, CSS and JavaScript.

## Research workflow

1. Search the web for the user's topic.
2. Retrieve readable page content for up to five top results.
3. Extract topic-relevant sentences from the retrieved content.
4. Show source-linked key points and short summaries.
5. Export the report as Markdown.

The web search and page-reading step uses the Jina Reader Search endpoint:

- `https://s.jina.ai/<encoded-query>`

Jina's Search endpoint returns web results together with readable page content. See the [Jina Reader documentation](https://github.com/jina-ai/reader).

## Translate reports into 50 languages

After a report is generated, choose one of 50 widely spoken target languages and translate the key points, source titles and short source descriptions. The source language can be auto-detected from its writing system or selected manually. Original source links and original content remain available.

Translation is provided by the MyMemory API:

- [API documentation](https://mymemory.translated.net/doc/spec.php)
- [Usage limits](https://mymemory.translated.net/doc/usagelimits.php)

Important limits and caveats:

- MyMemory documents a maximum of **500 bytes per text segment**. Sherch splits longer text into smaller pieces before sending it.
- Anonymous use is documented as **5,000 characters per day**. Sherch caps an individual report translation below that daily limit, but repeated use can still exhaust the shared daily quota.
- Translation availability and quality can vary by language pair.
- Automatic source-language detection uses writing-system clues. Latin-script source text defaults to English; choose the source language manually for Spanish, French, German or another Latin-script source.
- The translation covers the generated summary and source labels, not the full original web pages.

## What the summary is — and is not

The current research summary is **extractive**: it selects relevant sentences from the retrieved source text. It is not a generative AI model paraphrasing the sources, and it does not independently verify every claim. Open the source links to review context and publication dates.

If the web-reading service is unavailable, the app falls back to Wikipedia search snippets and OpenAlex abstracts. These are labeled as summaries/abstracts rather than full pages.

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

The Sherch project card links to the app from the personal portfolio repository `arsam92/index.html`.

## License

MIT
