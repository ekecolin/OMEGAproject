# OMEGA: AI Game Assistant

OMEGA is an AI assistant that answers players' questions about video games, using retrieval-augmented generation (RAG) over official game walkthroughs. Players can ask it questions in a **Discord server** or on a **website with text and voice chat**, and save useful tips to a personal journal.

<img width="1710" alt="OMEGA website" src="https://github.com/ekecolin/OMEGAproject/assets/117390062/fe8307f5-e1c5-4be6-95de-0a460d1b1ed7">

## How it works

1. **Indexing:** game walkthrough PDFs (The Last of Us 1 & 2, The Witcher 3, Red Dead Redemption 2, Shining Force) are parsed, split into chunks, embedded with OpenAI and stored in a **Pinecone** vector database (`srcofpdf/scripts/createIndex.ts`).
2. **Retrieval:** when a player asks a question, the three most relevant passages are found by semantic similarity search.
3. **Generation:** those passages are passed to an OpenAI chat model through **LangChain**, so answers stay grounded in the walkthroughs rather than guessed.
4. **Voice:** on the website, replies can be read aloud using **ElevenLabs** text-to-speech.

## Features

- **Discord bot** with `!start`, `!ask`, `!help`, `!clear` and `!ping` commands
- **Web chat** with text and voice responses
- **Journal** page for saving and organising tips
- **Recommendation** page for discovering games by genre
- **Tests:** Jest unit tests for the Discord bot's commands (`tests/`)

## Tech stack

TypeScript · JavaScript · Next.js · React · Chakra UI · Node.js / Express · OpenAI · LangChain · Pinecone · ElevenLabs · discord.js · Jest · Vercel

## Project structure

```
srcofpdf/        Next.js app: chat API routes, Pinecone indexing script, walkthrough PDFs
srcofweb/        Website: home, journal and recommendation pages
discordGamebot.js            Discord bot and its commands
discordGamebotAPIserver.js   API the bot calls for answers
tests/           Jest tests for the bot
```

## Running it locally

You need accounts and API keys for **OpenAI**, **Pinecone**, **ElevenLabs** and a **Discord** bot.

```bash
# 1. Install dependencies
npm install
cd srcofpdf && npm install

# 2. Add your keys
cp .env.example .env            # in both the root and srcofpdf/ folders, then fill them in

# 3. Index the walkthroughs into Pinecone (run once, from srcofpdf/)
npx ts-node scripts/createIndex.ts

# 4. Start the web app (from srcofpdf/)
npm run dev

# 5. In a second terminal, start the Discord bot (from the root folder)
node discordGamebot.js
```

Run the tests with `npm test` from the root folder.

## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
