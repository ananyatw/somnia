# Somnia

A private dream journal that helps you analyze and understand intense or
recurring dreams — not through mysticism, but through grounded psychological
interpretation, voice/text capture, and pattern-finding across entries over
time.

## Features

- **Brain-dump composer** — type or speak (voice-to-text) a dream as soon as
  you remember it.
- **Grounded interpretation** — an LLM reads the dump and returns a themed
  breakdown: the dream retold, psychological themes, symbols, the emotional
  undercurrent, and a reflection question. No "cosmic journey" language.
- **Diary view** — every dream, dated and shown in full (raw dump +
  interpretation), like flipping through a journal.
- **Dream calendar** — a month view where each night you recorded a dream
  glows with the color of its dominant emotion.
- **Insights dashboard** — a few at-a-glance stats (dreams logged, this
  month, pinned memories), a mood-over-time chart, emotional balance ribbon,
  and a "drift cloud" of recurring themes/symbols across all your dreams.
  There's no daily check-in or streak to keep up — everything here is
  inferred from dreams you were already going to record.
- **Threads** — the people, places and images that keep coming back, found
  in your own words (not the model's). Each thread shows a strip of when it
  appeared across your recent dreams, the mood it usually arrives with, and
  what it tends to show up alongside. Open one to read every dream it was in,
  with the line that mentions it highlighted. Words in the Insights cloud are
  clickable too. All of this is computed in the browser, with no model call.
- **Pin memories** — select any line, anywhere (diary, an interpretation,
  insights) and a "📌 Pin this" button lets you save it as a standalone
  memory. Pinned memories live in their own view and are also quietly fed
  back to the model as context on your next dream, so recurring symbols get
  recognized without you having to re-explain them.
- **Pattern finder** — looks across your last several dreams for recurring
  threads, symbols, and emotional trends.
- **Snapshot image** — a single shareable PNG poster (stats, emotional
  balance, recurring themes/symbols) rendered entirely in the browser as
  native SVG — no AI image generation, no cloud call, nothing leaves your
  machine.
- **Export for NotebookLM** — download your whole journal as one Markdown
  file to turn into a mind map, audio overview, or study guide.
- Everything is stored locally in your browser (`localStorage`) — nothing
  leaves your machine except the prompt sent to your local model.

## Requirements

Somnia sends your dream text to a **local** LLM via [Ollama](https://ollama.com) —
no cloud API, no account, no data leaving your machine.

1. [Install Ollama](https://ollama.com/download)
2. Pull the model:
   ```bash
   ollama pull llama3.2
   ```
3. Make sure Ollama is running (it usually starts automatically, or run
   `ollama serve`).

## Running the app

```bash
npm start
```

Then open http://localhost:4173 in your browser (Chrome recommended for
voice input support).

A local server is required (rather than opening `index.html` directly)
because the browser's voice-to-text API only works on `localhost` or
`https`, not on `file://`.

## Notes

- If you serve the page from a different origin than `localhost`, you'll
  need to set `OLLAMA_ORIGINS=*` before starting Ollama so it accepts
  cross-origin requests.
- To use a different local model, change the `MODEL` constant near the top
  of the `<script>` block in `index.html`.
