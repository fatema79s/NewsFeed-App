# News Feed

A news reader built with React and Material UI. It loads the top headlines from
NewsAPI, shows them as a list of articles, and lets you change the category and
search inside the current headlines. More articles load as you go.

The request is debounced, so typing in the search box does not fire a request on
every keystroke.

---

## Features

- **Top headlines:** articles with image, title, author and publish date.
- **Categories:** general, business, entertainment, health, science, sports and
  technology.
- **Search:** a debounced search box that filters the headlines by keyword.
- **Paging:** five articles at a time, with a load more button.
- **Loading state:** skeleton cards while the request is in flight.
- **Error state:** a clear message when the request fails, for example when the
  API key is missing or the daily limit is reached.
- **Material UI layout:** container, typography, buttons and cards from MUI,
  styled with the MUI styled engine.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18 |
| Build tool | Vite 5 |
| Components | Material UI 6 (`@mui/material`, `@mui/icons-material`) |
| Styling | Emotion and styled-components with MUI |
| Helpers | lodash `debounce` |
| Data | NewsAPI top headlines |

---

## Getting started

```bash
npm install
npm run dev      # Vite dev server
npm run build    # production build in dist/
```

The app reads the API key from an environment variable:

```
VITE_NEWS_FEED_API_KEY=your_key_here
```

Put that line in a `.env` file in the project root, with a key from
newsapi.org. The `.env` file should not be committed.

---

## Project structure

```
src/
  App.jsx                  fetching, categories, search and paging
  components/
    NewsHeader.jsx         the header and the category and search controls
    NewsFeed.jsx           the list of articles
    NewsArticle.jsx        one article card
    LoadingArticle.jsx     the skeleton shown while loading
    StyledCard.jsx         the shared card styles
```

---

## Notes

- NewsAPI's free plan only works from localhost, so a deployed copy needs a paid
  plan or a small proxy.
- The key lives in `.env` and is never committed; a copy of the project without
  it shows the error state instead of articles.
