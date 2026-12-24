# Edit guide: Mortal Immortal Fate (English web-novel polish)

Files: /home/claude/chinesenovelstofix/mortalimmortalfate/mortalimmortalfate<N>.txt (one chapter each, plain text).
Glossary: /home/claude/chinesenovelstofix/mortalimmortalfate/mortalimmortalfate.csv (term_zh,term_en,category,notes). Auto-generated and sometimes sloppy: use it for names/terms, but the decisions below override it.
You only see English (no Chinese source). Do not retranslate; polish what's there.

## Goal
Publish-ready, natural English web novel. Smooth, idiomatic, vivid but not purple. Same story, same events, same dialogue meaning, same paragraph flow. NOT a summary: keep all content, length within about ±10% (usually slightly shorter is fine, because you cut padding).

## What to fix
- Stiff translationese: "Logically speaking", "it was unsightly", "an unsightly expression" (use grim/ugly/dark), "schadenfreude", "this person" for he/she, "that aged face of his", "carried out" etc. Rewrite as a native novelist would.
- Over-repetition of descriptors ("the brocade-robed young man" five times in a paragraph): use name/pronoun after first mention in a scene.
- Broken/truncated/garbled sentences, run-ons, comma splices, wrong pronouns, typos, tense slips (narration = past tense, thoughts may be italic-free plain), stray markdown (#, **, ---), stray Chinese characters, translator notes in brackets. Remove them cleanly.
- Awkward dialogue: make it sound like speech; keep each character's register (arrogant elder, bandit, polite junior...). Keep honorific flavor (Fellow Daoist, Senior, Junior Brother) but no clunky "Big Brother Li" style unless it is a real family address.
- Inconsistent terms/names inside and across chapters (see decisions).
- Chapter heading: first line must be exactly `Chapter N: Title` (no '#', no markdown, title in Title Case). Blank line after. Keep N and title meaning as is (fix title wording only if clearly unnatural).
- Paragraphs: plain text, blank line between paragraphs, straight double quotes " for dialogue, apostrophes straight ', em dashes as — (no spaces). No markdown at all. UTF-8, file ends with a single newline.

## Fixed terminology decisions (apply everywhere)
- 法力 → "magical power" (change "spiritual power" to "magical power" when it means the cultivator's own power; keep "spiritual Qi" (capital Q) for ambient energy). Never "magic power"/"mana".
- 洞府 → "cave abode" (not "immortal cave").
- 灵器 "spirit tool(s)"; 法器 "magic tool(s)"; 法宝 "magic treasure(s)"; 符宝 "talisman treasure". Tiers: low-/middle-/upper-/top-grade spirit tool (hyphenated, lowercase; "top-tier" → "top-grade").
- 灵石 "spirit stone(s)": low-grade / middle-grade / high-grade / top-grade.
- "spiritual herb(s)" (not "spirit herb"); "spiritual Qi"; "storage pouch"; "demonic beast(s)"; "spirit root"; "Qi Condensation", "Foundation Establishment", "Golden Core", "Nascent Soul", "Spirit Severing", "Void Return", "Body Integration", "Mahayana", "Tribulation Transcendence" (capitalised realms; layers like "the fifth layer of Qi Condensation"; "early/middle/late stage"; "Great Perfection").
- 丹田 "dantian" (lowercase). 
- Addresses: "Fellow Daoist X" (not "Daoist friend X"), "Senior Brother X", "Junior Brother", "Uncle-Master"/"Uncle X" per glossary, "Elder X", "Senior X". "Immortal Master" for 仙师.
- Places/orgs/items: spell exactly as in glossary (e.g. Immortal Gathering City, Tianyue Sect, Heaven's Craft Gate, Ice Snow Palace, Fire Spirit Valley, Divine Saber Sect, Green Dan Alliance, Old Locust Village). Glossary duplicates/contradictions: the first-listed / most-used form wins; e.g. 神仙大会 = "Immortal Gathering" (the event), 升仙大会 = "Ascension Gathering".
- Never invent new names. If a name is spelled two ways, pick the glossary one; if not in glossary, pick the majority spelling (grep the folder) and keep it.
- Pinyin names keep standard no-tone romanization, surname first (Li Yi, Chen Ming).
- Measure words: keep "zhang", "li" etc. if present but prefer plain English ("about ten feet") when it reads better and is not a cultural term; be consistent within the chapter.

## Method
For each assigned chapter: Read the whole file, then Write the full edited chapter back to the same path (same filename). Edit by genuinely rewriting sentences, not by regex. Check names against the glossary with grep when unsure (grep -i 'xxx' mortalimmortalfate.csv). Do NOT use git, do not touch other files, do not create extra files.
Final reply (max 120 words): chapters done, plus any unresolved name/term conflicts worth my attention (one line each).
