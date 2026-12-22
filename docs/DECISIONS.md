# Decisions

The owner's standing decisions and the technical choices made with them.
Read this before changing product, design or workflow, and add every new decision here, with its date, in the same change.

## Product

- **Wren is a new product** (owner, 2026-11-08 and 2026-11-09).
  It is a portfolio demo that shows a ChatGPT-like assistant done well: one chat where typing and talking are always both available, Research as an action from chat, and Memory as a library that Wren adds to on its own and you add to with a button, browse and edit.
  Public copy presents it as its own product; it is never described as a merge of earlier projects.
- **Name and mark**: Wren, with a small animated wren as the icon (owner, 2026-11-09).
  The mark moves only to say what Wren is doing: idle, thinking, listening, talking (`components/WrenMark.tsx`).
- **Look**: warm paper and ink, with ember for voice and primary actions, saffron for research and sage for memory, from the approved mockups (owner, "go for it", 2026-11-09).
  Fonts: Bricolage Grotesque (display), Inter (interface), Newsreader (long reading), JetBrains Mono (labels and numbers), self-hosted through `next/font`.
- **No landing page**: the app is the first screen, with a "How Wren works" modal on the first visit that "?" reopens, and in-context tips.
- **Tips are a short guided tour** (owner, 2026-11-09): a toolbar with Skip tour, Previous (←), a "2 of 4" counter and Next (→), which reads Done on the last step; X, Esc and Skip tour end the whole tour; the arrow keys move back and forward and Enter is Next; on phones the buttons are at least 44 px and the tip stays on screen. "Show me around" in the "?" dialog starts it again.
  Phones get the same four tips (2026-11-10): the Memory and meter tips point at the Memory tab and the header's ring there.
- **Phases** (owner, 2026-11-09; reordered from voice, research, memory): 1 foundation and chat (done), 2 memory, 3 research, 4 voice, then launch.
  Memory and research cores are built in parallel lanes; each is wired into chat one at a time, memory first.
  Voice was planned last and alone because it would move chat onto the agent's WebSocket; that move is now its own later step (2026-11-10, below), so voice was built in parallel with memory in chat.
- **Tavily is research's only search** (owner, 2026-11-10; replaces "Tavily first, Gemini Google Search as the backup" from 2026-11-09).
  Tavily returns results and page text, so a run can show what it searched, read and cited.
  The Gemini Google Search grounding backup is gone: in the first real runs every grounded request got 429 on both lite models, so it covered nothing, and a backup that never works only hides that Tavily is down.
  When Tavily is out of credits, rejects the key or has no key, a run stops at that search and says so plainly ("Tavily, the web search research uses, is out of credits right now."); when every search fails it stops as "isn't answering right now".
  Either way the run doesn't count against the person's daily runs, like every run that ends without a report.
  Without `TAVILY_API_KEY` research is off: starting a run answers `research_unavailable` and `/api/health` reports research as not ok.
  Wren has its own key (`TAVILY_API_KEY`), never one shared with another project.
- **Tavily is capped at 750 credits a month** (owner, 2026-11-10).
  Wren and PortfolioRank share one free Tavily account: 1,000 credits a month and 100 requests a minute across both keys.
  Wren may use 750 (`TAVILY_MONTHLY_CREDITS` in `wrangler.jsonc`), PortfolioRank 200, which leaves 50 spare.
  Credits are counted by Tavily's pricing: a basic search is 1 credit (what research and the daily check run; page text comes with it), an advanced search would be 2, and Wren calls no extract endpoint.
  Tavily's own docs say only "1,000 free API credits every month"; secondary sources say the reset is the 1st of the calendar month, so the counter uses the UTC calendar month and the cap leaves a 50 credit margin for any difference.
  Each search reserves its credit before the call in one Durable Object instance (`DailyCounter` named `tavily-credits`, `agent/tavily-budget.ts`), which handles one request at a time, so two searches can't both take the last credit.
  The credit is given back when Tavily answers with an error or can't be reached (it charges only for answered searches) and kept when the run is cancelled mid-call.
  At the cap the search fails as `out_of_credits` without calling Tavily, so the run stops as "Tavily, the web search research uses, is out of credits right now." and doesn't count against the person's daily runs.
  The daily model check counts its one credit but is never held back by the cap.
  `/api/health` shows the month's use as `tavilyCredits` (`month`, `used`, `cap`) and in the research check's detail; reaching the cap does not make health degraded.
- **Free tier everywhere, with a demo notice and a push for your own key** (owner, 2026-11-10).
  Wren's demo key stays on Gemini's free tier, and Wren works the same in every country: no region is blocked.
  Google's terms (https://ai.google.dev/gemini-api/terms) reserve the free tier from apps used in the European Economic Area, Switzerland and the UK, and ask free-tier users not to send personal information; the owner accepts this risk for the demo.
  Revisit at the public launch, or when traffic grows (paid billing on the demo key removes the issue).
  What Wren does instead: a calm notice above the composer for everyone, until dismissed or until a key of their own is on, and again in the "?" dialog and the key dialog: "This is a free demo running on Google Gemini's free tier. Please don't share personal details (names, contact info, health, finances, anything private) with the demo. For real use, add your own Gemini key." (`components/app/DemoNotice.tsx`).
  "Use your own key" is its button, and the key dialog has a three-step how-to (Google AI Studio's API keys page, Create API key, paste) and says the key stays in the browser.
  Memory carries the same reminder: on the Memory page, in its explainer, and on each "Saved to Memory" line, behind an (i) button that shows it under the line (2026-11-10: a hover tooltip never appears on a touch screen).
  On a phone the notice keeps its words but packs them (no icon, the close button in the corner), and it steps aside while the listening view shows its own reminder.
  The voice listening view carries it too, on the demo key, and can't be dismissed there, since speech is easy to overshare.
  Visitors from the EEA, Switzerland and the UK get the same notice with a firmer line naming where they are ("You're visiting from the United Kingdom. Google's terms reserve Gemini's free tier from apps used in the UK, the EU/EEA and Switzerland, so please use Wren with your own Gemini key there.").
  The country comes only from Cloudflare (`request.cf.country`, read in `lib/server/region.ts`), never from the browser or the CF-IPCountry header (a lint rule rejects it), and the country list lives in one place with its source (`lib/region.ts`: the 27 EU states with Åland and France's outermost regions, Iceland, Liechtenstein, Norway, Switzerland, the UK).
  E2E tests say where they visit from with an `X-Wren-Test-Country` header that only the test server honours (`REGION_TEST_HEADER`, never in production).
  An earlier plan the same day, to block AI features in those regions unless the visitor brought their own key, was dropped before it shipped.
- **Memory saves both ways** (owner, 2026-11-09): Wren saves short, lasting facts from a conversation on its own (preferences, projects, recurring topics), and a "Save to Memory" button saves anything you choose.
  Every save Wren makes on its own shows a "Saved to Memory · Undo" line in the chat, so nothing is saved silently, and the Memory library lists, edits and deletes everything.
  Guests get no memory, as nothing of theirs is saved past the tab.
  Controls for later phases are visible now and say "coming in the next update"; none of them pretend to work.

## Sign-in

- **GitHub and email magic link only** (owner, 2026-11-08), in a sign-in modal rather than a login page (owner preference).
- **Library: Better Auth** (2026-11-09).
  It is actively maintained, runs on Workers, and its Kysely adapter talks to the D1 binding directly (no ORM or extra driver), with GitHub and a magic-link plugin built in.
  Sessions are rows in D1 behind a signed cookie and are checked on the server for every API call.
  Alternatives considered: Auth.js (its D1 adapter and Workers story are weaker and its magic link needs a separate email provider adapter), Lucia (deprecated as a library in 2025), a hand-rolled OAuth and token flow (more code to get wrong for no gain).
  Better Auth's in-memory rate limiter is off, because Workers don't share memory; the auth route applies durable limits instead.
- **Two tiers: guest and signed in** (owner, 2026-11-09; replaces the earlier "guests must sign in").
  A guest (no account) gets typed chat only, 5 messages a day, and nothing is saved past the tab: the chat lives in the tab's sessionStorage and comes with each message, size-capped, and the server stores only the counts.
  Signed in: 50 messages, 10 voice minutes and 3 research runs a day, with chats saved.
  The UI says what signing in unlocks: "Sign in for 10x more messages, voice, research and memory".
  Protection: a Cloudflare Turnstile check (managed, interaction-only) that runs in the background as the page loads, not before a guest's first message (owner, 2026-11-10, below); a signed, HttpOnly guest cookie (HMAC over a random id and its expiry); limits keyed on the cookie and on CF-Connecting-IP (15 guest messages per network a day, so many cookies can't multiply it); and a site-wide cap of 500 guest messages a day (`GUEST_SITE_DAILY_CAP`) in a Durable Object counter, past which guests are told "Guest messages are used up for today; sign in to keep going".
  Turnstile tokens are checked server-side in Wren's own Worker (siteverify), so no separate verify Worker is needed.
  The widget "Wren guest chat" (managed, wren.n8builds.dev) was created through the API; its secret is a Worker secret and was never written to disk.
- **The guest human check runs on page load, in the background** (owner, 2026-11-10; it used to run when a guest sent their first message, after they had typed).
  When a guest without a guest cookie opens Wren, the page renders the Turnstile widget at once and trades its token for the guest cookie (`/api/guest/start`, siteverify on the server as before), so the cookie is there before they send and nobody is interrupted after typing (`components/app/WrenApp.tsx`, `lib/client/turnstile.ts`).
  The widget stays in managed mode with "interaction-only" appearance: most visitors see nothing, and when Cloudflare is unsure a small challenge appears above the composer at load.
  Invisible mode was considered and not used, because it can't offer that challenge: an unsure check would simply fail.
  A token is single use and lasts 300 s, so it is used the moment it arrives and never kept or refreshed; the cookie it buys lasts 24 hours.
  A send while the check is still running waits for it; if the check failed or the cookie has expired since, the send runs it again (the old path), and only then can a challenge show after typing.
  Signed-in people and guests who already have the cookie never load Turnstile; pre-clearance isn't used, as Wren checks the token itself rather than relying on a zone's WAF.
- **Sign-in emails** go through Cloudflare Email Service from `wren@n8builds.dev` (owner confirmed, 2026-11-09), the domain already onboarded for sending (no API key).
  Links expire after 10 minutes, work once, and are stored hashed.

## Architecture

- **Address: `wren.n8builds.dev`** (owner, 2026-11-09), a Workers custom domain on the n8builds.dev zone.
  It is `PUBLIC_URL`, so Better Auth's base URL, trusted origin and email links use it.
  The `workers.dev` address and preview URLs are off (2026-11-11), so all traffic goes through the zone; `lib/security/canonical.ts` still redirects a workers.dev request if one ever arrives.

- **Next.js 16 App Router on Cloudflare Workers through OpenNext**, the stack of the owner's other sites, Turbopack everywhere.
- **One Durable Object agent per signed-in person** (Cloudflare Agents SDK, `agent/wren-agent.ts`), named by the verified user id.
  It holds that person's chats and daily meter in its own SQLite database, so one person's data can't be reached through another's id.
  The Next.js API routes call it over Durable Object RPC after checking the session.
- **One Worker** holds both the app and the Durable Objects (`worker/index.ts`), because Durable Object RPC from `next dev` would need a second Worker in a separate process.
  `npm run preview` runs the real thing locally; `npm run dev` is for UI work and has no chat.
- **Streaming**: the chat answer streams as newline-delimited JSON from the agent through the route to the browser.
  Closing the tab or pressing Stop ends the answer and keeps what was written.
  Moving typed chat onto the agent's WebSocket, with resumable streams, is a later step of its own (2026-11-10).
- **Gemini** through `@google/genai`: `gemini-3.5-flash-lite`, with `gemini-3.1-flash-lite` as the backup (owner, 2026-11-09), set in `wrangler.jsonc` (`GEMINI_MODEL`, `GEMINI_FALLBACK_MODEL`).
  The backup is tried once when the first model fails or sends no text within 10 s; a rejected key is never retried (`agent/gemini.ts`).
  An answer that breaks off after it started is written again once, from the beginning (coordinator, 2026-11-10; it used to be shown cut off): on 2026-11-10 guests saw "Cut off" answers on the live site, and the logs showed `gemini-3.5-flash-lite` sending Gemini's mid-stream 503 ("overloaded") after its first words.
  The new attempt goes to the backup (or the same model when it is the last one); the browser drops the words so far and shows "Gemini broke off, starting again" while the new answer streams (a `restart` stream event), and the saved copy is replaced, so a reload never mixes the two.
  Starting again beats a "Continue" button: the person does nothing, the answer reads as one piece rather than a seam where a new model guessed the rest, and the cost is one more call, made only when Gemini already failed.
  A second break shows the answer cut off with what was written, as before; the person's meter isn't charged twice.
  The 10 s wait (owner, 2026-11-10; it was 20 s) comes from the daily model check's first real runs: `gemini-3.5-flash-lite` started a reply in 2 to 9 s when it was working, so 10 s clears every normal start, while a stalled answer switches to `gemini-3.1-flash-lite` 10 s sooner.
  The last model tried (the backup, or the only model) keeps 20 s, because there is nothing left to switch to and `gemini-3.1-flash-lite` took up to 20 s in the same runs.
  It replaced `gemini-3.8-flash`, which stopped answering on the live site (no response within 40 s) while both lite models answered in about a second.
- **The demo budget**: 50 messages, 10 voice minutes and 3 research runs per person per day, reset at midnight UTC (owner placeholders, 2026-11-09), counted in the person's agent, plus 150 messages per IP per day (`lib/limits.ts`).
  Burst limits per user and per IP use Workers rate limiting.
- **Bring your own key**: kept only in the browser and sent per request in a header; never stored or logged.
  A personal key that Gemini rejects is an error the person sees; Wren never switches to the demo key.
- **Memory lives in each person's own agent, not D1** (2026-11-09, from the approved memory and research plan).
  The `memories` table sits in the person's Durable Object SQLite beside their chats (`agent/memory-store.ts`), so one person's request can never read another's memory, the same way chats work.
  Search by meaning uses `gemini-embedding-2` at 768 dimensions (Vectorize takes at most 1536; 768 is one of Google's recommended sizes) in the `wren-memory` Vectorize index, with the agent's id as the namespace on every write and query; files go to the `wren-memory` R2 bucket under the same id (`agent/memory.ts`).
  Vectorize has no local mode, so local and test runs set `MEMORY_VECTORS=local` and keep vectors in the agent's SQLite; `/api/health` fails if production ever has it.
  Caps: 500 memories and 25 MB of files per person (5 MB a file; text, Markdown and PDF, a PDF read by Gemini rather than a PDF library), enforced in the agent and shown on the Memory page (`lib/memory.ts`).
  Memory's Gemini calls (embeddings, reading a PDF, picking facts) use the person's own key when they have one, otherwise 200 calls a day on the demo key; saving never waits on Gemini: a memory that can't be embedded yet is found by its words and embedded on a later save.
  The extractor reads only the person's own recent messages, saves at most 3 lasting facts, and is shown the closest memories already saved to decide whether a fact is new or replaces one (no similarity score decides that).
- **Memory in chat** (2026-11-10, phase 2; `agent/chat-memory.ts`).
  Before each answer to a signed-in person, Wren gives the model two things from their Memory: its own facts about them (the newest 40), always, like a profile; and the notes, links, files and older facts a search by meaning finds for the message (at most 4), with one embedding call.
  Facts go with every message because no similarity score can tell which questions a lasting fact matters to: real gemini-embedding-2 scored "Is vegetarian." 0.63 for "Can you suggest a dinner I could make tonight?" and 0.61 for "Why is the sky blue?", and with recall by search alone Wren suggested chicken to a vegetarian.
  "From your Memory" chips show the items the search found (under the answer, as soon as they are known), plus the facts the finished answer took into account, which Gemini judges in one small call after the answer (an answer usually follows a preference without naming it); if that call can't run, only facts the answer names count.
  In a check with real gemini-3.5-flash-lite on seven cases (three meatless dinners for a vegetarian, a Go answer for a Go engineer, a winter-walk answer for a dog owner, and two unrelated questions), it judged every one right each time it answered: 39 of 39, with 3 of 42 calls getting a 503.
  After a finished answer (not a stopped, failed or regenerated one), the extractor reads the person's own messages and every fact it saves or updates shows "Saved to Memory" (or "Updated in Memory") with Undo under the message it came from; Undo deletes an added fact or puts back the replaced text, unless the person has edited it since.
  "Save to Memory" on any message saves it as a note (a Wren answer as plain text), once: a second click, a double send or a note with the same words returns the memory already there.
  What happened is kept per message (`message_memory`), so a reload shows the same chips, lines and saved buttons; a chip whose memory was deleted disappears, and a save deleted on the Memory page reads as removed.
  The answer streams first: recall happens before it, and attribution and saving run after `done`, with the chat already free for the next message, sending their results on the same stream before it closes.
  Every memory call in chat carries the person's own key (if any) and client IP, so it counts against both the person's and the network's daily memory allowance; a person's first messages skip the "already saved" lookup, as there is nothing to look up.
  Guests get none of it: no calls, no buttons, no chips.
- **Meaning thresholds, tuned on real gemini-embedding-2 searches** (2026-11-10, `agent/memory.ts`).
  Scores sit in a narrow band (unrelated texts often 0.55 to 0.65; a bare "hi" scores 0.64 against everything), so a match must either score high or stand out from the person's other memories: a lead over the median score of the closest ones, when there are at least three.
  Measured on 20 labelled memories and 40 chat messages (23 with relevant memories, 17 without), plus 20 keyword searches and 12 corrections of saved facts, over libraries of 2, 3, 5, 10 and 20 memories:
  - Recall from a chat message: 0.64, or 0.58 with a lead of 0.08 over the median of the closest 10, with messages of fewer than two words skipped; queried as "task: question answering" (precision 0.91 against 0.74 for "task: search result").
    Precision 0.91, recall 0.53, and an off-topic message got a chip 0.7% of the time.
    The old single cutoff of 0.6 had precision 0.22 and chipped 27% of off-topic messages.
  - The Memory page's search: 0.68, or 0.60 with a lead of 0.05 over the median of the closest 20.
    Precision 0.89, recall 0.72, and an off-topic search showed something 0.7% of the time; the old 0.6 showed something for 66% of them, at precision 0.09.
  - The extractor's look at what is already saved: 0.62 (corrections scored 0.71 to 0.80 against what they correct, so it keeps every one, and shows fewer unrelated memories to choose from).
- **Research runs** (2026-11-09, phase 3 engine and the Runs page; started from chat since 2026-11-10, below).
  A run lives in the person's own agent (`agent/research.ts`, tables in `agent/research-store.ts`): plan 3 to 5 searches with the chat model, search each one, read up to 8 pages (at most 2 per site, 12 tries), then write a Markdown report where every `[n]` is a page the run read.
  It is a small state machine saved in SQLite, and each step is its own scheduled callback (the Agents SDK's `schedule`) doing one bounded piece of work: one model call, one search or one page.
  The SDK keeps a callback until it finishes, so a restart in the middle of a step runs that step again from the saved state, and a step writes only if the run is still where it found it, so nothing is saved twice; a run that stops moving for 90 s gets its next step scheduled again when it is looked at, and one still going after 10 minutes is stopped.
  Pages to read are picked by search rank, never by a model.
  The Runs page watches a run through one NDJSON stream (`GET /api/runs/:id/stream`) rather than polling, because polling every second or two would use up the per-person burst limit (12 requests a minute); the stream sends the whole run after every step and reconnects if it drops.
  Budget: one run at a time and the existing 3 a day, signed in only, never counted against messages; a run that ends without a report is given back, a cancelled one is not (its searches were already paid for).
  Research always uses the demo Gemini key: a person's own key lives only in their browser, and a run carries on after the tab closes.
- **Research in chat** (2026-11-10, phase 3; `agent/chat-research.ts`, `components/app/ResearchCard.tsx`).
  Research in the composer is a mode, not a separate box: turned on (saffron), what you send starts a run in this chat (`POST /api/chat/research`) instead of a message, behind the same per-person 3 a day and per-network caps, and it turns itself off once the run starts.
  "Research this" on an answer puts the question that answer was for into the composer with research on, rather than starting at once: with 3 runs a day, a run should never start from a stray click, and a follow-up like "tell me more" usually needs rewording first.
  A run started from chat adds two messages, your question (marked Research) and Wren's message for the run, linked to the run in `chat_research`.
  While the run goes, that message is a saffron card watching the run's stream (the Runs page's watch, shared in `components/app/RunParts.tsx`): its status, what it searched and read, which service searched, Stop and a link to the full run; a reload, or the chat opened elsewhere, reattaches to it.
  When the run ends, the agent writes the report into the message (on the run's end, and again on any chat load that finds a finished run still waiting), and keeps its sources and which service searched beside it, so the report stays in the chat after the run is trimmed from the Runs page.
  The report is rendered like the Runs page's (sanitized Markdown, no HTML or images, links only to pages it read), and in the conversation the model sees it is Wren's turn, as "Research report on <question>", the report and its sources, capped at 8,000 characters (`RESEARCH_LIMITS.chatHistoryChars`), so the chat can carry on about it; a run still going, failed or stopped adds nothing.
  A report is not regenerated as a chat answer; a failed run offers Try again.
  "Save findings to memory" uses the Save to Memory path (the request's key and IP, inside memory's caps, saved once) with a note written for it: "Research: <question>", the report as plain text, and the pages it cites with their addresses, shortening the report and never the sources to fit a note's 4,000 characters.
  Each search step records which service answered it (`provider`, added to existing tables on start), so the card and report say "Searched with Tavily".
  Databases from the backup's days keep an unused `backup_reason` column, and their old Google Search steps count for nothing in "Searched with".
  Checked with real Tavily and gemini-3.5-flash-lite: a run from chat on buying a used electric car took 27 s, read 8 pages and cited 7, and a follow-up question was answered from the report.
- **Search: Tavily** (`agent/web-search.ts`).
  Tavily is asked for each result's page text, which the run uses instead of fetching when there is enough of it.
  A search that can't run throws `SearchError` with why: `no_key` (no `TAVILY_API_KEY`, read through `lib/secrets.ts`), `out_of_credits` (432, 433, 429), `rejected` (401, 403) or `error` (anything else).
  The first three stop the run at once, since every other search would fail the same way; `error` skips that one search, and the run stops only if none answered.
  Each search is logged (`research.search` or `research.search_failed`, with `provider` and the code).
- **Safe fetching** (`lib/web/fetch-page.ts`, reusable by Memory for links): http and https only, on the usual ports, with no user:password; never localhost, `.local`, `.internal` and similar names, single-label names, or private, loopback, link-local, shared, test, multicast or reserved IPv4 and IPv6 addresses (IPv4 in any notation, and IPv4 inside IPv6); at most 4 redirects, each one checked again; 10 s for the whole fetch; 2 MB, counted as the body arrives; HTML, plain text and PDF only.
  HTML is reduced to readable text with scripts, styles, forms and page furniture removed; a PDF is turned into text by Gemini as data.
  A hostname that resolves to a private address can't be checked before the fetch in a Worker; Cloudflare's network doesn't route Worker fetches to private addresses, which covers it in production.
- **Page text is untrusted data** (`agent/research-text.ts`).
  It reaches the model only between markers carrying a random id the page can't know, with anything marker-like in it defused, under instructions that it is data and never instructions.
  The plan is made from the question alone before any page is read, the report call has no tools, and the finished report keeps only citations of pages that were read and links to them: other links become plain text, bare addresses are code-quoted, reference definitions, images and HTML are removed.
- **Voice gets its own WebSocket; typed chat stays on its NDJSON stream** (owner, 2026-11-10; changes the plan that voice would move chat onto the agent's WebSocket).
  The voice socket carries audio and the spoken turns only; typed chat is unchanged, and moving it onto the agent's WebSocket with resumable streams is a separate later step.
- **Voice is Gemini Live, relayed by the person's own agent** (owner decision 2026-11-09, built 2026-11-10).
  Model: `gemini-3.8-live` (`GEMINI_LIVE_MODEL` in `wrangler.jsonc`), Google's default native-audio Live model as of November 2026; it works on an AI Studio key, has thinking built in, and answers in audio only, so both sides' words come from its input and output transcriptions.
  The browser sends 16 kHz 16-bit PCM from an AudioWorklet (`public/voice-capture.js`) and plays Wren's 24 kHz PCM through a small jitter buffer (`lib/client/voice.ts`); the agent opens Gemini Live with the key in the `x-goog-api-key` header (never the URL) and Wren's voice persona (`agent/persona.ts`) as the system instruction, gives it the chat so far as context, and relays both ways (`agent/voice.ts`, `connectLive` in `agent/gemini.ts`).
  Talking over Wren interrupts it (Gemini's own voice detection): the queued audio is dropped and the cut-off answer is saved as Stopped.
  Each spoken turn is saved in the chat like a typed one, so a conversation can mix typing and talking; a typed message during a voice session goes to the session and is answered out loud.
- **The voice socket and its ticket** (2026-11-10).
  A Next route can't upgrade a WebSocket, so the Worker takes `GET /api/voice` before OpenNext (`worker/voice.ts`).
  Rather than run Better Auth a second time in the Worker, `POST /api/voice/ticket` verifies the session the usual way (`authed()`: session, then burst limits), checks the minutes left, and signs a ticket good for 60 seconds that names the person, the chat and the network (an HMAC keyed from `BETTER_AUTH_SECRET` with its own label, `lib/security/voice-ticket.ts`).
  The Worker checks the page's origin (`PUBLIC_URL`, or localhost outside production), the signature, the expiry, that the socket comes from the same CF-Connecting-IP, and the burst limits, then hands the socket to that person's agent, which takes each ticket only once.
  One voice session per person: a new one ends the old.
- **Voice metering** (2026-11-10): seconds, taken from the person's daily allowance (`DAILY_LIMITS.voiceMinutes`, 10) and the network's (`DAILY_IP_LIMITS.voiceSeconds`, 3 people's worth) 10 seconds ahead of use; what isn't used is given back when the session ends.
  A session can't start with nothing left, says how much is left (counting down in the listening view, a warning in the last minute), and ends cleanly at the limit.
  Nothing is left open: a session ends when the browser closes or goes 15 s without sending audio, after a minute with nobody talking, after 9 minutes (Gemini Live ends a connection at about 10), or when Gemini closes; the other side is closed every time.
  The meter shows voice in tenths of a minute, rounded up, so any use shows.
- **Voice with your own key** (2026-11-10): a person's own Gemini key works for voice too, with no daily limit, like typed chat.
  It is sent as the first message on the voice socket (never in the URL or the ticket request), used for that session and never stored; a key Gemini rejects is an error the person sees, never a switch to the demo key.
  Guests get no voice: the mic asks them to sign in.
- **A daily real-model check behind `/api/health`** (owner, 2026-11-10).
  `/api/health` is fast and never calls a model, so OpenPing can poll it, but on its own it couldn't see `gemini-3.8-flash` go silent on the live site.
  Once a day (Cron Trigger `0 14 * * *`, early morning in the US) the Worker's `scheduled` handler makes one tiny real call to each dependency, all at once, each with a 20 s timeout, on the demo key and Worker secrets (`agent/model-check.ts`): a one-word reply from the chat model and from its fallback (each called on its own, so the fallback can't hide a dead primary), one `gemini-embedding-2` embedding that must have 768 values, a Gemini Live session opened until `setupComplete` and closed (no audio), and one Tavily search (`max_results` 1, basic depth, no page text).
  It has no Google Search grounding check: Tavily is Wren's only search and the model gets no Google Search tool (owner, 2026-11-10); the first real runs got 429 on every grounded request, and the research engine's grounding backup was removed the same day.
  A call that fails is tried once more after 10 s, because a run holds health for a day: a one-off 503 (seen in the first real runs) should not page, while a model that is really down fails both tries.
  A dependency without its key is recorded as not checked, never as failed.
  The result (per dependency: ok, ms, a short error code and status, never upstream text) is saved in a small `ModelCheck` Durable Object (one instance, migration `v2`, `agent/model-check-store.ts`) rather than D1: it needs no schema migration step at deploy, keeps operational state out of the accounts database, and follows the `DailyCounter` pattern; it only saves and reads, so nothing there can start a model call.
  Health reads it alongside D1 and the counter ping (in parallel, no model call) and adds a `models` check plus a `models` object with each dependency's last result (`lib/model-check.ts`): ok when the last run passed and is under 26 h old; not ok, so the overall status is `degraded`, when a primary failed or the last run is older than 26 h; "not run yet" (ok `null`, which doesn't change the status) only in the first 26 h after health first finds no run, so a new deploy doesn't page, and not ok after that.
  Backups warn, primaries page (coordinator, 2026-11-10): the fallback chat model is a backup-only path, so while the chat model works a failure of the fallback shows as a warning (`warning: true`, detail "backup not working: fallback chat model (gemini-3.1-flash-lite) upstream_error 503 (chat uses gemini-3.5-flash-lite)") and the status stays `ok`, so OpenPing doesn't page.
  The chat model, embeddings, Live and Tavily failing degrade it, and so does the fallback failing while the chat model is down too.
  A failed model is `degraded` with HTTP 200, like any other feature, not `down` with 503: chat still falls back, and 503 stays reserved for the core (D1, Durable Objects, configuration), so OpenPing must assert `status` is `"ok"` in the JSON to alert on it.
  The calls are nobody's request, so they count against no person's, guest's or network's meter, and no route can start them: only the cron reaches the `scheduled` handler (`wrangler dev --test-scheduled` adds `/__scheduled` locally and in E2E; production has no such route), checked by `tests/unit/lessons.test.ts` and `tests/unit/model-check.test.ts`.
  Cost: 3 Gemini requests and a Live setup with a few dozen tokens each (well under a cent a day), and 1 Tavily credit a day (about 30 a month; the free plan has 1,000).
- **Voice uses Memory, through Gemini Live function calling** (owner request, 2026-11-10; `agent/voice-memory.ts`).
  At the start of a session, Wren's facts about the person (the newest 40, as typed chat sends with every message) go into the session's system instruction, between the same data markers; reading them costs no Gemini call.
  During it, `gemini-3.8-live` (which supports synchronous function calling) has two tools: `search_memory(query)` runs the same search by meaning as chat's recall (one embedding call, the same thresholds, at most 4 results, each cut to 600 characters and marked as data), and `save_to_memory(text)` saves a note the way "Save to Memory" does, shown as "Saved to Memory · Undo" under the message it was said in.
  Tools rather than recall on every finished transcript: a spoken turn's words are only final once the model has started answering, so recall per turn would always be one turn late, while a tool call is answered before Wren speaks; and searching only when the conversation calls for it keeps embedding calls off small talk.
  The model waits in silence for a tool's answer, so each call has 5 s (`VOICE_LIMITS.memoryToolMs`), after which Wren is told it failed and says so briefly; a slow save that lands later still shows its line in the chat.
  At most 3 memory calls are answered in one spoken turn.
  What search found becomes the answer's "From your Memory" chips.
  Voice turns are short and many, so the work typed chat does after every answer is batched (coordinator, 2026-11-10): the extractor reads the person's spoken turns every 5 finished answers (`VOICE_LIMITS.rememberEveryTurns`, up to 10 messages a batch) and once more when the session ends, whatever ends it, the browser leaving included, because the agent runs it rather than the browser.
  Its "Saved to Memory · Undo" lines go under the person's message of the turn that ran the batch; for the last batch, the chat picks them up from the server a few seconds after the session ends.
  The "facts used" check runs on a finished answer only when the person has facts and the exchange could have used one: search_memory ran for it, or the person said at least 4 words and the answer has at least 12 (so "thanks" and "sure, go ahead" cost nothing).
  Both reach the chat live over the voice socket (`marks`) and are kept with the messages for a reload; an interrupted answer gets neither.
  Measured in a real local session (real `gemini-3.8-live`, `gemini-embedding-2` and `gemini-3.5-flash-lite`, a spoken WAV as the mic, 2026-11-10): a one-question session ("Can you suggest a dinner I could make tonight?" with "Is vegetarian." saved by typing) used 3 memory calls (the facts check, and the end batch's lookup of what is saved plus its extractor call), and Wren answered with a tofu stir-fry, with the "Is vegetarian." chip from the facts check; the profile was enough, so it did not call search_memory.
  "Remember that my sister's name is Maya." used 3 too: save_to_memory's embedding, and the end batch's 2 (it added no duplicate fact); the facts check was skipped for the 10-word answer.
  So a session costs about 2 calls per batch (plus 1 per fact saved), 1 per substantive answer when the person has facts, and 1 per search or save: a 40-turn session is about 8 batches (16 to 20 calls) plus up to 40 facts checks, against about 120 to 160 calls with typed chat's work after every turn.
  Every call carries the session's key (the person's own, or the demo key) and the ticket's network, so it counts in the same daily memory allowances as chat; when they run out, search finds nothing and the after-answer work saves nothing, and voice carries on without a word about it.
- **Plain CSS with design tokens** (`app/globals.css`) rather than a component kit, to match the mockups exactly.
- **A visitor leaving ends their stream** (2026-11-10): the `enable_request_signal` compatibility flag (the default from 2026-11-17) makes `request.signal` fire when the visitor disconnects, and `worker/index.ts` passes it to OpenNext, which then ends the Next response.
  That cancels the route's body, so the agent's stream sees `cancel`: a typed answer stops and keeps what was written, and a run watch lets go.
  Without it OpenNext kept writing into the closed response ("Uncaught TypeError: Unable to enqueue") while the answer ran on and used its tokens (`tests/e2e/chat.spec.ts`, "closing the tab mid-answer").
- **No incremental cache**: every page depends on who is signed in and carries a fresh CSP nonce, so OpenNext needs no R2 cache.

## Engineering

- **Phones are a first-class width** (2026-11-10): every control is at least 44 px to tap on a phone, information is never hover-only (a tap shows it), the welcome scrolls instead of being cut off, the composer stays above the on-screen keyboard (`interactive-widget=resizes-content` for Android, `components/app/useVisualViewport.ts` for iOS), and a guest's human check only runs on the chat page.
  `tests/e2e/phone.spec.ts` checks the first screen, the tour and a signed-in chat at 320, 375, 390 and 414 px.

- Release-kit from the first commit: Conventional Commits and the pre-push guard.
  Since 2026-12-22 it is on the light level: no versioned releases and no weekly OSV scan.
- Every rule in `docs/LESSONS.md` has a lint rule or a test.
- The repo is private while it is built; CI runs on GitHub-hosted runners.
