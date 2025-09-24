# Plate.js AI Editor Demo

Demo Next.js app with [Plate.js](https://platejs.org) AI editor.

## Run

1. **Add environment variables:**
   Create `.env.local`:
   ```env
   OPENAI_API_KEY=your-openai-api-key-here
   GOOGLE_GENERATIVE_AI_API_KEY=your-google-ai-api-key-here
   ```
2. Run with
   ```bash
   npm run dev
   ```
3. **Open editor:**
   Go to [http://localhost:3000/editor](http://localhost:3000/editor)
## Setup Process

1. **Create Next.js app:**
   ```bash
   npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --yes
   ```

2. **Initialize shadcn/ui:**
   ```bash
   npx shadcn@latest init --yes
   ```

3. **Add Plate.js AI editor:**
   ```bash
   npx shadcn@latest add https://platejs.org/r/editor-ai
   ```

Built with Next.js + Plate.js + shadcn/ui
