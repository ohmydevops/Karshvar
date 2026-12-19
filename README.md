# Karshvar

A browser-based country guessing game. Choose a continent, explore the globe, and guess the highlighted country.

![Karshvar globe with the United Kingdom highlighted in gold](public/social/karshvar-en.png)

## Run locally

```sh
npm install
npm run dev
```

Open [localhost:5174](http://localhost:5174/) in your browser. Refresh after editing files; hot reload is disabled.

## Test and format

```sh
npm test
npm run format:check
npm run format
```

## Build locally

```sh
python -m pip install "Pillow>=12,<14"
npm run build
```

Output: `output/site/`. Set `PYTHON` to your Python executable path if it is not on PATH.
