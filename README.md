# VaxCheck

Check a vaccine rumour before you share it. Built for HackTheCure (Health Education & Misinformation).

## The problem

- In 2025, 13.5 million infants worldwide received no routine vaccine at all, and Nigeria had the largest number of any country ([WHO/UNICEF estimates](https://cdn.who.int/media/docs/default-source/immunization/wuenic/wuenic-progress-and-challenges.pdf)).
- Misinformation is one of several causes, alongside conflict, poverty, access and funding ([WHO/UNICEF, reported by allAfrica](https://allafrica.com/stories/202607150115.html)).

## How it works

1. A parent types a rumour or question in their own words.
2. Gemma (through Adaption) checks whether it matches one of our saved claims. If so, the app shows the saved answer and its source.
3. If not, Gemma turns the question into a search, and Tavily searches a fixed list of trusted health websites.
4. Gemma summarises one of those results in plain language, with a link. It is labelled as summarised by AI.
5. If the sources do not answer it, the app says so instead of guessing.

## Features

- Landing page that explains the app
- Answers with source links
- Downloadable picture card to share in family groups
- "Myth or Fact" quiz

## What makes it different

Saved answers come first, the AI is limited to trusted sources, and the app can say "I don't know".

## Trusted sources

WHO, UNICEF, NHS, ECDC, Gavi, Children's Hospital of Philadelphia, NCDC Nigeria and NPHCDA.

## Run it

Needs Node.js 20.6 or newer.

```
npm install
```

Create a `.env` file:

```
AI_URL=https://api.prod.adaptionlabs.ai/api/v1/responses
AI_KEY=your_adaption_key
AI_MODEL=gemma-4-31b-it
TAVILY_KEY=your_tavily_key
```

Then:

```
node --env-file=.env server.js
```

Open http://127.0.0.1:5000 for the landing page, or http://127.0.0.1:5000/app for the checker.

## Limitations

- English only.
- AI summaries can be wrong, so always open the source.
- It needs an internet connection and can be slow.
- This is not medical advice.

## What's next

- Review of saved answers by a health worker
- Local languages
- A WhatsApp version
- Testing with parents and community health workers
