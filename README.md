### Hi, I'm Wan-ek 👋

Full stack developer studying **Computer Engineering and Digital Technology** at Chulalongkorn University.
I like building software people end up using an ERP module during an internship, a club platform that is live, a registration tool for my own university.

🌐 **Portfolio:** [wan-ek.pages.dev](https://wan-ek.pages.dev) · 💼 [LinkedIn](https://linkedin.com/in/wan-ek) · ✉️ wanekpluem@gmail.com

---

#### Internship

<table>
<tr>
<td valign="top">

**🏢 ERP quotation module** · Softsquare 1999 · *May to July 2026*

Quotation search for a company ERP, built full stack from the Angular page down to the SQL.

```
Angular page ─► resolver + service ─► .NET 8 controller ─► CQRS query handler ─► Dapper ─► PostgreSQL
```

- Built the quotation list & search end to end: CQRS query handler, controller, Angular component, service, resolver, lazy-loaded module
- Replaced mock data with real Dapper queries, covered every filter in the spec, fixed dates shifted by timezone
- Moved the team database to Neon so nobody needed the VPN, and kept the password file out of git
- Merged a teammate's promotion module and tested the whole flow: save, request approval, approve or send back

`.NET 8` `C#` `CQRS` `Dapper` `Angular` `PostgreSQL`

</td>
</tr>
</table>

#### Things I build and run myself

<table>
<tr>
<td width="50%" valign="top">

**🏸 FOOTWORK** · mobile game · *in playtest*

A 3D badminton game for phones where you win with footwork and feints, not levels.

- 14 hand-made AI opponents that read your habits mid-match
- Online friend rooms + ranked (Glicko-2); a public-server test ran 2,341 sync checks, 0 desyncs
- 10-chapter campaign, 100-floor tower, weekly cup · EN / TH / ZH
- 43 automated test suites

`Godot 4.7` `GDScript` `Node.js` `WebSockets` `Android`

</td>
<td width="50%" valign="top">

**🎸 [chillChord](https://chillchord.com)** · web · *live*

Easy guitar chords for Thai and English songs, with no barre chords.

- 105,710 songs; change key, auto capo suggestion, auto-scroll
- Moved Vercel → Cloudflare Pages: ~100k song pages served as static gzip data + one small function per page
- Mobile first: full-screen sheet, thumb-reach controls, TH / EN
- Comments with spam filtering

`Next.js 16` `React 19` `TypeScript` `Tailwind` `Cloudflare Pages`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🐷 money-jot** · AI expense tracker · *in daily use*

Pay as usual: the phone sends the bank slip, Claude reads it, the expense lands in Notion. No typing.

```
bank slip ─► iOS Shortcut ─► Cloudflare Worker ─► Claude reads ─► code decides ─► Notion + notification
```

- **AI reads, code decides:** the model only transcribes; amount, date, in/out and category come from tested TypeScript
- **No silent fallback:** model down → says so, records nothing; resends are deduped by image hash + reference no.
- Learns categories from your corrections · PWA for cash entries, budgets, recurring payments, CSV · 32 Vitest tests

`Cloudflare Workers` `TypeScript` `Claude API` `Notion API` `iOS Shortcuts` `Vitest`

</td>
</tr>
</table>

#### What I've worked on

| Project | What I did | Stack |
|---|---|---|
| **[CURE Platform](https://chularealestate.com)** live since Oct 2026 | One of 13 devs. Wrote the Knowledge Hub API + pages, migrations and pytest tests; reviewed and merged PRs | Next.js 14 · FastAPI · PostgreSQL · Docker |
| **CU Get Reg v2** Thinc. (2026) | Home page, mobile layouts, shared sidebar & markdown comment editor, TH/EN switch | Svelte |
| **[GoGoRental](https://github.com/pluemW1/GoneGone_Rental_Application)** course project | Backend base code & data models, Playwright E2E + Jest tests, fixed CI/CD | Next.js · Express · MongoDB |
| **[Watermelon Ripeness Classifier](https://github.com/pluemW1/watamelonapp)** high school | Tap a watermelon, a model says if it's ripe (MFCC features → Keras model) | TensorFlow · librosa · Streamlit |

#### Tools I use

`TypeScript` `Next.js` `Svelte` `Angular` · `.NET 8` `FastAPI` `Node.js` · `PostgreSQL` `MongoDB` · `Godot` · `Claude API` `Notion API` · `Docker` `Cloudflare` `Jest` `Vitest` `Playwright` `pytest`

#### Outside the code

🏆 POSN Computer Olympiad winner · Top 5 National Robot Challenge
🎪 Co-chair, Intania Museum 2026 — 925 staff, 875 first-year students attended
