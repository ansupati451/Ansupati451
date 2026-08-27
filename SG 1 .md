# CAPTAIN — Setup Guide

This gets CAPTAIN from "just a UI" to a **real, working AI assistant** —
real accounts, real conversations saved to a database, and real AI
responses (not fake/hardcoded ones).

Three accounts needed, all free to start:
1. **Supabase** — database, auth, and secure backend function
2. **Groq** — real AI model access (Llama 3.3, open-weight, fast, free tier)
3. **Netlify** — hosting (you already know this one)

---

## Step 1 — Create your Supabase project

1. Go to [supabase.com](https://supabase.com) → create a free account
2. Create a new project (e.g. "captain-ai") → wait ~2 minutes for setup
3. Go to **SQL Editor** → New query → paste the entire contents of
   `supabase-setup.sql` → **Run**
   This creates all the tables CAPTAIN needs: profiles, chats, messages,
   memories — each locked down so users can only see their own data.

---

## Step 2 — Get your Groq API key (real AI model access)

1. Go to [console.groq.com](https://console.groq.com) → sign up free
2. Go to **API Keys** → **Create API Key** → copy it (you won't see it again)
3. Keep this key somewhere safe for Step 3 — **never paste it into
   any file in the website itself**, it must stay on the server side

Groq hosts real open-weight models (Llama 3.3 70B is set as CAPTAIN's
default) and has a generous free tier — plenty to get started.

---

## Step 3 — Deploy the Edge Function (this is what keeps your AI key secret)

This is the one step that needs a command line (Terminal on Mac,
Command Prompt/PowerShell on Windows). It's a one-time setup.

1. Install the Supabase CLI:
   ```
   npm install -g supabase
   ```

2. Log in:
   ```
   supabase login
   ```

3. Link this project to your Supabase project (find your project ref
   in your Supabase dashboard URL, or Project Settings → General):
   ```
   supabase link --project-ref YOUR_PROJECT_REF
   ```

4. From inside the `captain` folder, deploy the function:
   ```
   supabase functions deploy chat --no-verify-jwt
   ```
   (The function is in `supabase-function/index.ts` — the CLI looks
   for a `supabase/functions/chat/index.ts` path, so copy
   `supabase-function/index.ts` into `supabase/functions/chat/index.ts`
   before running this command.)

5. Set your Groq key as a secret (this keeps it off the frontend entirely):
   ```
   supabase secrets set GROQ_API_KEY=your_real_groq_key_here
   ```

That's it — real AI responses now work, and your API key is never
exposed in the browser.

---

## Step 4 — Connect the frontend to Supabase

1. In Supabase: **Project Settings → API**
2. Copy your **Project URL** and **anon public** key
3. Open `js/supabase-config.js` and paste them in:
   ```js
   const SUPABASE_URL = "https://xxxxx.supabase.co";
   const SUPABASE_ANON_KEY = "eyJhbGc...";
   const CHAT_FUNCTION_URL = "https://xxxxx.supabase.co/functions/v1/chat";
   ```

---

## Step 5 — Deploy to Netlify

Same process as your other sites: unzip this folder, drag it into
[app.netlify.com/drop](https://app.netlify.com/drop), and you'll get
a live link.

---

## Step 6 — (Optional) Connect a real domain

1. Buy a domain from Namecheap, GoDaddy, or similar (e.g. `captain.ai`
   style names are usually taken — try `.app`, `.io`, or a unique name)
2. In Netlify: **Site configuration → Domain management → Add a domain**
3. Follow Netlify's instructions to point your domain's DNS to Netlify
   (usually just adding a couple of DNS records at your domain registrar)
4. Netlify auto-provisions free HTTPS once it's connected

---

## What's real right now, and what's not yet

**✅ Actually working once you complete the steps above:**
- Real user accounts (sign up, sign in, sessions)
- Real conversation history, saved per-user, private via database rules
- Real AI responses from an actual open-weight model (Llama 3.3 via Groq)
- Real memory system (view/delete what CAPTAIN remembers)
- Light/dark mode, responsive mobile layout

**⚠️ Not built yet (this was a deliberate scope decision, not an oversight):**
- Payments (you said to skip Flutterwave for now)
- WhatsApp integration (you said to skip this for now)
- File upload / document analysis
- Image understanding or generation
- Web search / Deep Research mode
- Admin dashboard
- Voice input

If you want to add any of those next, they're all realistic — each
just needs its own service (e.g. file analysis needs a storage bucket
+ a document-parsing step; web search needs a search API like
Tavily or Serper). Tell me which one matters most and we'll build it
the same way we did this — real, not faked.
