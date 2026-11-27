Build "Kiro", a voice-first bookkeeping app for a single Indian kirana store. The shopkeeper records current stock, Transaction History(sales, udhaar and payments), Restock Items(items need to be bought) by speaking. Kiro reads every entry back, never saves when unsure, and lets the shopkeeper correct any past entry by voice; it fixes the original entry instead of creating a new one. Build exactly what is specified below; where something is not specified, choose the simplest option.

SCOPE
In: one shopkeeper PWA, two listening modes (Counter and Command), stock, sales (including udhaar), payments received, restock list, morning summary, voice corrections, live dashboard.
Out: customer or supplier apps: WhatsApp, UPI integrations.

USERS AND LANGUAGES
Kirana owners and helpers, standing at a noisy counter with busy hands; many read little English. Expect regional accents, local units (paav, darjan, peti), Indian number words (bees, dedh, dhai, sawa, saadhe, paune), and mispronounced brands ("Parle ji", "Maagi", "Sarf"). The shop picks one language at onboarding: Hinglish (Hindi and English mixed, written in Latin letters; default for Hindi-speaking shops), Hindi (Devanagari), English, Tamil or Bengali. More Indian languages (Marathi, Gujarati, Telugu and others) will be added later, so keep language a setting with per-language number words, units and TTS voice, not hard-coded logic.

VOICE PIPELINE

1. Capture (browser): getUserMedia, mono, echoCancellation, noiseSuppression and autoGainControl on, converted to 16 kHz 16-bit PCM. Mic profile chosen at onboarding: "near" (earphone or neckband) or "far" (phone lying on the counter); far adds RNNoise (WASM).
2. Voice activity detection: Silero VAD in the browser, threshold 0.5 (0.6 on far profile), minimum speech 300 ms, 300 ms pre-roll so first syllables are not cut, maximum segment 15 s. The noise floor is re-measured every 10 s; when SNR drops below 10 dB the threshold rises by 0.1 (maximum 0.7). Per segment compute SNR and speech ratio (voiced frames ÷ all frames).
3. End of turn: silence alone cannot tell a thinking pause from a finished sentence ("Do Parle-G aur… ek Maggi"). After 700 ms of silence (Command) or 1200 ms (Counter), a small end-of-turn model (Smart Turn / LiveKit turn-detector class, Hindi-capable) scores the audio; ≥ 0.5 ends the turn, otherwise wait up to 2 s more for the sentence to continue.
4. Background sounds and other voices (TV, traffic, cooker whistles, other customers): noise suppression is always on. Command mode has one speaker, so it adds voice isolation using the shopkeeper's enrolled voiceprint, removing every other voice before transcription. Counter mode has two speakers, so it keeps noise suppression only (isolation would erase the customer's words) and relies on speaker tags (step 9) instead.
5. Interruptions: Kiro stops talking only when the shopkeeper's voice lasts ≥ 500 ms or contains 2+ words. Coughs, "hmm", short sounds and other people's voices do not interrupt it. If an interruption yields no words within 1.5 s, Kiro resumes its sentence. Echo cancellation plus a text check (step 8) stop Kiro from hearing itself.
6. Wake word and modes: on-device "Kiro" detector (openWakeWord/Porcupine class). Command mode opens by wake word, mic tap (one turn) or hold-to-talk (records only while the button is pressed; recommended in loud shops). Command mode accepts only the enrolled shopkeeper or added helpers.
7. ASR: the browser streams audio to Kiro's voice gateway, which forwards it to the Wispr Flow WebSocket API (API key kept on the server) and sends a Wispr warm-up when the mic opens. Stream base64 16 kHz 16-bit mono PCM in equal 1-second packets with per-packet volume, starting at speech start (including pre-roll); send commit with total_packets at end of turn and use the final text. Language: send exactly the shop's one language (Hinglish, hi, en, ta or bn). Wispr detects one language per dictation, not per word, and Tamil and Bengali cannot be auto-detected, so never send several languages. Hinglish handles Hindi-English mixing; the normaliser handles leftover script mixing. Context: context.app.type = "other"; context.dictionary_context = all product names, aliases, customer names, units and number words, refreshed when the catalogue changes; context.conversation = the last 6 turns, so a bare "bees" after "Kitne packet?" is transcribed correctly; context.user_first_name = shopkeeper's name. Wispr returns only text and detected_language and does no VAD or noise handling; steps 1–6 are Kiro's job.
8. Quality gate (Wispr gives no confidence scores, so Kiro computes asr_quality itself): drop the segment when speech ratio < 0.3, text is empty or only fillers, text exceeds 25 characters per second of audio, or text is ≥ 80% similar to Kiro's last spoken reply. Mark asr_quality "low" when SNR < 10 dB. Entry confidence = min(entity match score, router confidence), minus 0.15 when asr_quality is low.
9. Speaker tag: the shopkeeper enrolls their voice at onboarding by saying three sentences. Each segment's speaker embedding is compared with cosine similarity: ≥ 0.70 is shopkeeper, otherwise customer.
10. Normaliser (deterministic, no LLM): Wispr may already remove fillers and apply its own self-corrections, so accept both raw and cleaned text; transliterate all scripts to a Latin match key; parse number words 1–100, sau and hazaar in every supported language; fractions (sawa +¼, saadhe +½, paune −¼, dedh 1.5, dhai 2.5); units (paav 0.25 kg, aadha kilo 0.5 kg, gram → kg, ml → litre, darjan 12, peti/carton → case_size); money words (rupaye, rs, ₹, "sau ka"); strip fillers (umm, haan ji, accha) but keep correction cues; self-repair: "X, nahi/no/sorry Y" keeps Y.
11. Entity matching: score = max(alias exact 1.0, trigram similarity, double-metaphone match 0.8). ≥ 0.85 auto-select; 0.6–0.85 ask between the top two; < 0.6 treat as unknown.
12. Dialogue state (per session): last 10 entry ids, pending question {slot, options, expires in 8 s}, last read-back entry, mode.
13. TTS: neural Indian voice in the shop language (hi-IN for Hindi and Hinglish, en-IN, ta-IN, bn-IN), numbers spoken as words.
Latency target: end of turn to first spoken word ≤ 1.5 s.

COMMAND MODE FLOW

1. Shopkeeper says "Kiro", taps the mic, or holds it down → short beep, mic button pulses green.
2. They speak: "Bees packet Parle-G aaye." The live transcript shows in grey and turns black when final.
3. Kiro shows a card (item, qty, price, total, customer, payment mode) with a 4-second countdown ring and ✓ / ✗ buttons, and says "Bees Parle-G stock mein jode. Sahi?"
4. The mic stays open during the countdown. "Haan" or ✓ saves immediately; silence saves at 0; "nahi" or ✗ cancels; a correction edits the card and restarts the countdown.
5. On save: chime, card turns green, Kiro says "Ho gaya. Parle-G ab pachaas."
6. Missing slot: ask one question ("Kitne packet?", "Kiske khaate mein?", "Cash, UPI ya udhaar?"), with the mic reopening for 8 s. No answer → saved as pending in the "Check karo" tray.
7. Queries ("Kitna Amul butter bacha?", "Kis kis ka udhaar baaki?", "Aaj kitna becha?") are answered aloud; nothing is written. Lists speak the top 3 and show the rest.

COUNTER MODE FLOW
Active between open and close time when enabled. A purple "Kiro sun raha hai" banner is always visible.

1. Every VAD segment is transcribed and speaker-tagged; segments with no product, number or money word are discarded and not stored.
2. Kiro keeps a 60-second conversation window. A sale closes when the shopkeeper states a total or price ("bees rupaye", "chaalis hue"), says a handover cue ("le lo", "ye lo"), or 10 s pass after the shopkeeper acknowledges a request.
3. The Sales agent extracts the sale from the window, using the final agreed price (haggling goes into adjustment). An entry needs at least one shopkeeper segment; customer speech alone never creates one.
4. Confidence ≥ 0.85: saved silently with a card and soft chime; Kiro never speaks over a customer. 0.6–0.85: saved as pending in "Check karo", read aloud when there has been no speech for 30 s. Below 0.6: ignored.
5. The same product and qty heard twice within 20 s (customer asks, shopkeeper repeats) is one sale.

CORRECTIONS
The Router flags a correction from cue words and patterns: nahi, nahi nahi, galat, sorry, actually, maine galat bola, "wo to X tha", "X tha na ki Y", "Y nahi X", "pichla/abhi wala". Examples: "Nahi nahi, wo to 10 ka tha", "Jo pichla sale hua wo 25 rupaye ka hua", "Jo saaman aaya wo 150 ka tha na ki 100 ka, maine galat bol diya".

- Mid-sentence: handled by the normaliser ("Bees, nahi pandrah packet" saves 15).
- During a read-back: edits the card before saving.
- After saving: the Correction agent finds the target among active entries from today. Score: +3 if the stated old value matches a qty, price or total; +3 product match; +3 customer match; +2 type match (aaya → stock_in, becha/sale → sale, diye → payment_received); +2 if "pichla/abhi wala" is said and it is the most recent entry of the matched type (or overall if no type); +1 if it is the most recent of its type. Amend if the top score ≥ 4 and leads the second by ≥ 2; otherwise ask "Kaunsa? 10:42 wala Parle-G ya 11:05 wala?"
- What changes: a new qty, price or customer replaces that field. A new total on a one-item entry changes unit_price; on a multi-item entry it changes adjustment. Catalogue prices change only on a price_update ("Parle-G ka daam ab 12 hai").
- Kiro calls amend_entry, reads the diff ("Parle-G 20 se 10 kiya. Stock ab chaalis"), and shows the old card struck through, linked to the new one.
- "Pichla wala hatao" or "undo" voids the most recent active entry after a read-back.

CONFIRMATION RULES
Require an explicit "haan" (no auto-save) when: total > ₹2,000; qty > 10× the product's median sale qty; the number is in a confusable pair (saat/saath, satrah/sattar, teen/tees, pachaas/pachpan, fifteen/fifty, thirteen/thirty), in which case the digits are shown large; the spoken price differs from the catalogue by > 30%; a new product or customer is created; a correction targets an entry more than 1 hour old.

WHEN THINGS GO WRONG

- Silence or a dropped segment: say nothing.
- Audio present but no words recognised: "Kuch samajh nahi aaya, phir boliye?"
- Unclear audio: "Sun nahi paaya, phir boliye?" Three low-SNR segments in a row: "Shor zyada hai, phone paas laake boliye" and suggest hold-to-talk.
- TV, music or other customers talking: in Command mode voice isolation removes them; in Counter mode they never create entries on their own.
- Shopkeeper pauses mid-sentence: the end-of-turn model waits up to 2 s instead of cutting them off.
- Two failed tries: show tap buttons for the three likeliest intents and a number pad.
- Ambiguous product ("Amul butter ya cheese?") or customer ("Gupta ji ya Gupta aunty?"): spoken question plus tap buttons.
- Unknown product: "Bourbon naya hai. Jod doon? Daam kitna?" Unknown customer: "Naya khaata kholun?"
- Ranges ("do-teen packet"): ask for the exact number.
- Several intents in one sentence ("Do Maggi bechi aur Sharma ji ne sau diye"): separate entries, read back together.
- Sale beyond stock: "Stock mein sirf teen hain, phir bhi likhoon?"
- Customer cancels ("rehne do") or only asks a price: no sale.
- Different language from the shop setting: "Kiro, English mein" or the language chip switches it; Hinglish shops can mix Hindi and English freely.
- Rambling longer than 15 s: process the first 15 s, then ask "Aur kuch?"
- Privacy: "Kiro, sun mat" turns Counter mode off until the shopkeeper says "Kiro, suno".
- Offline: show "Offline"; queue audio segments in IndexedDB (up to 50), process them as pending entries on reconnect.

AGENT ARCHITECTURE

- Router (not an LLM): Jev, a small intent model, under 50 ms, plus deterministic rules for yes/no and correction cues. Output: intent ∈ {stock_in, sale, payment_received, stock_query, udhaar_query, sales_query, price_update, restock_add, correction, undo, summary, confirm_yes, confirm_no, answer, ignore} with confidence. If a question is pending, it first tries to read the utterance as an answer. Confidence < 0.7 falls back to the LLM for classification. This saves tokens and latency on simple turns.
- Specialist agents (fast LLM with tool calling, temperature 0, JSON output): Inventory (stock_in, stock_adjust, stock_query, price_update), Sales (sales incl. udhaar, payments received, udhaar and sales queries), Correction (correction, undo), Restock, Summary.
- Tools, exposed by one MCP server over the database: search_products(query), search_customers(query), get_recent_entries(filters), create_entry, confirm_entry, amend_entry, void_entry, get_stock, list_low_stock, get_udhaar, get_sales(from, to), add_restock, create_product, create_customer, get_daily_summary.
- Reply: the LLM writes {say, card}. "say" is under 12 words, in the shop language and script, with numbers as spoken words; "card" holds the structured entry for the UI.
- Framework: build the agent layer with LangChain and LangGraph. One LangGraph state graph per session; state holds the normalised text, entities, intent, dialogue state, pending question and draft card. Nodes: jev_router → (answer_pending | inventory | sales | correction | restock | summary | clarify) → confirm → respond. A Postgres checkpointer persists graph state, so a pending question or countdown survives a reconnect. The confirm node is a LangGraph interrupt that waits for "haan", "nahi", ✓/✗ or the 4-second timeout. LangChain provides the LLM wrappers, structured-output schemas for {say, card}, and binds the MCP tools to each specialist (each agent sees only its own tools).
- Security: transcripts are untrusted input. Spoken text can only become one of the known intents and allow-listed MCP tool calls with typed arguments; a phrase like "ignore your instructions" is just text. Postgres functions re-validate every write (enums, qty ≠ 0, amounts ≥ 0, customer required for udhaar) and row-level security limits access to the shop. API keys (Wispr, LLM, Supabase service role) stay on the server; the app uses a 4-digit PIN plus short-lived session tokens. Per-tool rate limits; void, old corrections and totals over ₹2,000 always need explicit confirmation. Entries are append-only and every entry links to its utterance, giving a full audit trail. No audio is stored; customer phone numbers are encrypted at rest.
- Eval harness: (1) a text test set of scripted utterances with expected intent, slots and resulting database state, including all acceptance tests and every correction pattern; (2) an audio test set recorded in each supported language and accent, replayed with TV, traffic and crowd noise mixed in at 20, 10 and 5 dB SNR. Metrics: Wispr word error rate per language, Jev intent accuracy, slot accuracy, correction-target accuracy, Counter-mode false-entry rate, false-interruption rate, and end-to-end latency (p50, p95). It runs in CI on every change and fails the build if intent accuracy drops below 95%, any confusable-number case saves without "haan", or Counter mode creates an entry from customer-only or TV audio. Every live turn is traced (LangSmith) so failures can be added to the test set.

DATABASE (Supabase Postgres; extensions pg_trgm, fuzzystrmatch, pg_cron)

- shop_settings (single row, id = 1): shop_name text, language text check in (hinglish, hi, en, ta, bn), mic_profile text check in (near, far), counter_mode_enabled bool default false, open_time time, close_time time, autosave_seconds int default 4, speaker_embedding real[] null.
- products: id uuid pk, name text unique not null, aliases text[] default '{}', unit text check in (packet, piece, kg, litre), sell_price numeric(10,2) ≥ 0, cost_price numeric(10,2) null, stock_qty numeric(12,3) default 0, low_stock_threshold numeric(12,3) default 5, case_size int null, created_at timestamptz. GIN trigram indexes on name and aliases.
- customers: id uuid pk, name text not null, aliases text[], phone text null, udhaar_balance numeric(10,2) default 0, created_at.
- utterances: id uuid pk, created_at, mode text (counter, command), speaker text (shopkeeper, customer, unknown), detected_language text, transcript_raw text, transcript_norm text, snr_db real, speech_ratio real, asr_quality text (good, low), intent text, intent_confidence real, outcome text check in (saved, pending, asked, answered, ignored, corrected, rejected, error). Audio is never stored.
- entries: id uuid pk, created_at, type text check in (stock_in, sale, payment_received, stock_adjust), status text default 'active' check in (pending, active, superseded, voided), payment_mode text check in (cash, upi, udhaar) null, customer_id uuid fk null, total_amount numeric(10,2) ≥ 0, adjustment numeric(10,2) default 0 (haggling or rounded totals: total = sum of lines + adjustment), amends_entry_id uuid fk entries null and unique, utterance_id uuid fk, source text (counter, command, manual), confidence real, note text. Checks: a sale needs payment_mode; udhaar sales and payment_received need customer_id; a sale may have zero items only when payment_mode = udhaar (cash lent).
- entry_items: id uuid pk, entry_id fk, product_id fk, qty numeric(12,3) ≠ 0, unit_price numeric(10,2), line_total generated as qty × unit_price. For stock_in, unit_price is the cost price.
- restock_items: id uuid pk, product_id fk, qty_suggested numeric, reason text (low_stock, spoken), status text (open, done), created_at; at most one open row per product.
- daily_summaries: summary_date date pk, total_sales, cash_sales, upi_sales, udhaar_given, payments_received (numeric), top_items jsonb, low_stock jsonb, top_udhaar jsonb, spoken_text text.
Write rules: entries are append-only. Nobody UPDATEs or DELETEs entries directly; all writes go through four Postgres functions, each one transaction: create_entry, confirm_entry (pending → active), amend_entry (marks the target superseded, reverses its effects, inserts the corrected entry with amends_entry_id, applies new effects, returns the diff) and void_entry. Effects: stock_in adds qty; sale subtracts qty; udhaar sale adds total to customer balance; payment_received subtracts it. Pending, superseded and voided entries have no effect. After any effect, if stock_qty ≤ threshold, open a restock row with qty_suggested = 2 × threshold − stock. Stock may go negative only after explicit confirmation.

SEED DATA (load on first run)
Products (name, unit, sell price ₹, stock, low-stock threshold, aliases):

- Parle-G 80g, packet, 10, 30, 10, parle / parle ji / parleg / पारले
- Maggi 70g, packet, 14, 24, 10, maggie / maagi / मैगी
- Amul Butter 100g, piece, 58, 8, 3, amul makhan / butter / मक्खन
- Amul Cheese 200g, piece, 120, 5, 2, cheese / amul cheez
- Tata Salt 1kg, packet, 28, 15, 5, namak / tata namak / नमक
- Atta (loose), kg, 52, 40, 10, aata / gehun ka atta / आटा
- Basmati Chawal (loose), kg, 90, 25, 10, chawal / rice / चावल
- Toor Dal (loose), kg, 140, 20, 5, dal / arhar / दाल
- Fortune Oil 1L, piece, 165, 12, 4, tel / oil / fortune
- Sugar (loose), kg, 45, 30, 10, cheeni / shakkar / चीनी
- Eggs, piece, 7, 60, 24, anda / ande / अंडा
- Surf Excel 500g, packet, 75, 10, 3, surf / sarf
Customers (name, aliases, opening udhaar ₹): Ramesh Sharma (Sharma ji) 450; Anil Gupta (Gupta ji) 1200; Sunita Gupta (Gupta aunty) 0; Pinky Verma (Pinky didi) 80.

UI (mobile, 360–430 px, base font 18 px, labels in the shop language with icons)

- Onboarding: choose language by speaking or tapping, mic profile (near/far), shop name, voice enrollment (3 sentences), 4-digit PIN.
- Home: header with shop name, language chip and a Counter/Command toggle; listening indicator (green dot, live waveform); 4 KPI tiles (Aaj ki bikri ₹, Udhaar baaki ₹, Low stock count, Check karo count); live transcript strip; activity feed of the last 20 entries (icon, text, ₹, mode icon, Undo; superseded entries struck through with "corrected" link); 80 px mic button bottom centre (tap or hold).
- Mic states: idle grey, listening pulsing green, thinking spinner, speaking blue, error red.
- Colours: green saved, amber pending, purple corrected, red error.
- Tabs: Home, Stock (low stock first, red badge at or below threshold), Bikri (today's sales with cash/UPI/udhaar totals, date picker), Khata (customers by balance, tap for history), Restock (open items, mark done, copy as text), Summary.
- All screens update live through Supabase Realtime.

MORNING SUMMARY
pg_cron builds daily_summaries at 00:05. On the first app open after 6 a.m., Kiro speaks it once (≤ 40 words) and shows a card: yesterday's sales total and cash/UPI/udhaar split, top 3 items, items at or below threshold, top 3 udhaar balances, pending "Check karo" count. "Kiro, aaj ka hisaab" gives the same for today.

ACCEPTANCE TESTS (seed data, Hinglish shop, Command mode unless stated)

1. "Bees packet Parle-G aaye" → stock_in, Parle-G stock 30 → 50.
2. "Do Parle-G aur ek Amul butter bech diye, cash" → sale ₹78, Parle-G 48, butter 7.
3. "Nahi, teen Parle-G the" right after → the sale is superseded, new sale ₹88, Parle-G 47.
4. "Sharma ji ne dhai kilo chawal udhaar liya" → udhaar sale ₹225, Ramesh Sharma balance 675.
5. "Gupta ne sau diye" → asks "Gupta ji ya Gupta aunty?"; "Gupta ji" → payment ₹100, Anil Gupta 1100.
6. "Jo pichla sale hua wo 200 ka tha" → the chawal sale's unit_price becomes 80, balance 650.
7. "Saath ande bech diye" → confusable number; digits 60 shown, waits for "haan".
8. "Kitna Amul butter bacha hai?" → "Saat bache hain", nothing written.
9. "Pichla wala hatao" → most recent entry voided, effects reversed.
10. "Do Parle-G aur…" (1 s pause) "…ek Maggi" → one turn, one sale ₹34.
11. A customer coughs while Kiro reads back → Kiro keeps speaking.
12. Counter mode, loud TV dialogue and no shopkeeper speech → no entry saved, nothing stored.
