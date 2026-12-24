# Cat Facts (React technical test)

A small React app that shows a random cat fact and a cat picture with the fact's first three words written on it. A button fetches a new fact, and the picture follows.

<!-- Demo: add a screenshot here, e.g. ![Cat Facts](docs/screenshot.png) -->

## The challenge

A common React technical test:

- ✅ Get a random fact from the first API.
- ✅ Take the first words of the fact.
- ✅ Show a cat image with those words from the second API.
- ✅ Button to get a new fact.

| API | Endpoint |
|---|---|
| Random fact | `https://catfact.ninja/fact` |
| Cat image with text | `https://cataas.com/cat/says/{text}?json=true` |

## Tech stack

React 18 · Vite 4 · JavaScript · Fetch API

## Requirements

- Node.js 18+

No API keys needed: both APIs are public.

## Getting started

```bash
git clone https://github.com/AkaAlexander/react-prueba-tecnica.git
cd react-prueba-tecnica
npm install
npm run dev     # http://localhost:5173
```

## How it works

```mermaid
flowchart LR
    App -- "on load / button" --> F["getRandomFact()<br/>services/facts.js"]
    F --> CF[(catfact.ninja)]
    App -- "fact" --> H["useCatImage()<br/>custom hook"]
    H --> CA[(cataas.com)]
    H -- "imageUrl" --> App
```

- `services/facts.js` keeps the data fetching out of the component.
- `hooks/useCatImage.js` is a custom hook: whenever the fact changes, it takes the first three words and asks for a matching image.

## Roadmap

- Tests with Vitest and React Testing Library
- Loading and error states
- Move `vite.config.js` from `public/` to the project root

## Development notes

Built while learning React to practice a classic interview exercise: chaining two APIs, separating services from components, and extracting logic into a custom hook.

What this project shows: `useState`, `useEffect` with dependencies, custom hooks and the service layer pattern.

## License

[MIT](LICENSE) © AkaAlexander.
