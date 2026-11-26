# ¡Habla! — Learn Spanish From Zero to Translator

**Version 4.0 · Big Expansion**

¡Habla! is a mobile-first Spanish learning game that takes you from absolute zero toward the vocabulary of a working translator. It is built around one rule: **only practical, real-world Spanish.** No "the cat is on the table." You learn what you will actually say and hear at work, at the store, at the doctor, on the phone, on the street and on the news, and every single word comes with phonetic pronunciation so you never have to guess how to say it.

It is one self-contained file. No install, no account, no internet needed after you open it. Your progress saves on your device.

---

## Contents of this package

| Path | What it is |
|---|---|
| `index.html` | **The game.** Open it in any modern browser (phone or computer). Everything is inside this one file. |
| `README.md` | This file: a full description of the game. |
| `CHANGELOG.md` | What changed in each version. |
| `QA_REPORT.md` | What was tested before release and the results. |
| `docs/WORLD_GUIDE.md` | Every world, unit and lesson in order, with word counts. |
| `docs/ACHIEVEMENTS.md` | All 594 achievements with how to earn each one. |
| `data/vocabulary.csv` | Every word and phrase (Spanish, pronunciation, English, notes) for spreadsheets or flashcard apps. |
| `data/vocabulary.json` | The same content, structured by world → unit → lesson. |
| `source/content/` | The plain-text lesson files the game is built from. |

To play: open `index.html`. On a phone, open it in the browser and use "Add to Home Screen" for an app-like experience.

---

## The game at a glance

| | |
|---|---|
| Words and phrases | **5,157** in the main course, plus **184** in the optional 18+ world |
| Worlds | **44** (43 main worlds + 1 optional 18+ bonus world) |
| Units | **202** |
| Lessons | **1,245** short lessons (about 5 words each) |
| Map nodes | **1,491** (lessons, unit bosses, world finales, test-outs) |
| Exercise types | **16** (including 10 multiple-choice drill kinds) |
| Achievements | **594** across 18 categories |
| Levels | **100+**, with 18 rank titles from "Turista Perdido" to "Maestro Supremo" |
| Real-world level bands | Pre-A1 up to B2 vocabulary |
| Language of the app | English, with Spanish and phonetics everywhere |

---

## The learning approach

### Baby steps
The course starts with the five vowel sounds and works up in small, visible steps. Lessons are deliberately short (about 5 new words) so you can finish one in a couple of minutes and always see progress. Long topics are automatically split into parts ("1/2", "2/2").

### Phonetics for everything
Every word and phrase shows a respelling in plain English sounds, not IPA symbols:

- **CAPITAL letters** mark the stressed syllable: `trabajo` → `trah-BAH-hoh`
- Hyphens separate syllables.
- Vowels are always the same sound: **ah, eh, ee, oh, oo**.
- **"h"** in a respelling is the English "h" sound (Spanish *j*, and *g* before e/i): `gente` → `HEN-teh`
- Silent Spanish *h* is simply left out: `hola` → `OH-lah`
- *ñ* is `ny`, *ll* is `y`, *rr* is a rolled `rr`, *qu* is `k`, *v* is `b`.

Tap 🔊 to hear any word spoken (uses your device's Spanish voice) and the 🐢 slow button to hear it slowly. A built-in pronunciation guide in Settings explains every letter.

### Practical first
Worlds are ordered by usefulness. You learn greetings, numbers, shopping and customer-service language first, then daily life, travel, grammar, work, health and law, then slang, idioms and the craft of translation.

### Spaced repetition (the Review Vault)
Every word you learn enters the Vault, a seven-box memory system. Answer correctly and the word moves up a box and comes back later (intervals of about 1, 2, 4, 8, 16 and 32 days). Miss it and it drops back so you see it again soon. Words in the top boxes count as **mastered**. The Vault tells you how many words are due, and reviews earn XP and count toward quests.

---

## How a lesson works

1. **Intro** – a short note and one or two tips about the topic (for example how the letter J sounds).
2. **Teach cards** – each new word is shown with Spanish, phonetics, English and a memory note. Tap to hear it.
3. **Quiz** – a mixed set of questions on those words (see below). Wrong answers come back as retry questions.
4. **Result** – stars (1 to 3), XP, coins, new words learned, bonuses, streak progress and a progress snapshot showing how far you moved.

Bosses (at the end of every unit) and Finales (the end of each world) mix questions from everything you learned there. You need **80%** to pass and open what comes next. If you already know a unit you can **test out** of it.

---

## Exercise and drill types

**Core exercises**

- **Meaning** – pick the English for a Spanish word, or the reverse.
- **Listen** – hear a word and choose what you heard.
- **Match** – connect Spanish words with their meanings.
- **Build** – put word tiles in order to form the phrase.
- **Speak** – say it out loud (optional microphone check, or just practice with audio).
- **Grammar questions** – scenario questions written for each lesson ("A customer says…, what do you answer?").

**Multiple-choice drills (spelling-safe, no typing)**

Typing Spanish on a normal keyboard is awkward with accents and special letters, so ¡Habla! uses multiple choice with look-alike options instead:

| Drill | What it trains |
|---|---|
| Spelling | Pick the correctly spelled word among near-miss spellings |
| Listen & Spell | Hear it, then pick the correct spelling |
| Accent Marks | Spot where the written accent belongs |
| Fill in the Blank | Choose the word that completes a phrase |
| Gender | el or la? los or las? |
| Stress | Which syllable gets the emphasis? |
| Sound to Word | Read the phonetics and pick the Spanish word |
| Word to Sound | See the word and pick the correct pronunciation |
| True / False | Does this Spanish word really mean that? |
| Odd One Out | Which word does not belong with the group? |

Every drill has exactly one correct answer and unique options (checked automatically on all 31,000+ generated questions).

---

## The worlds

The course is organised into five **Road to Translator** stages. Each world has several units, each unit has lessons, and each unit ends with a boss. The complete list with every lesson is in `docs/WORLD_GUIDE.md`.

### Stage 1 · Survivor
Greet people, introduce yourself, handle customers at work.
- 🌎 **Primeros Pasos** (First Steps): Spanish sounds, greetings, introductions, survival phrases
- 🔢 **Números y Tiempo**: numbers, money, time, days and dates
- 🛒 **La Tienda**: store, parking lot and customer-service Spanish

### Stage 2 · Everyday Speaker
Food, home, family, cars, tech, getting around.
- 🏠 Vida Diaria · ⚙️ Motor Gramatical (the grammar engine) · 🧭 La Ciudad y los Viajes · 🏃 Verbos y Palabras Pequeñas (verb bootcamp) · 🍳 Comida y Cocina · 🏡 El Hogar · ❤️ Familia, Amigos y Sentimientos · 🚗 Autos y Carretera · 🏬 Tienda y Servicio al Cliente · 📱 Tecnología y Redes

### Stage 3 · Storyteller
Past and future, opinions, culture, hobbies, school, real conversation.
- ⏳ Pasado y Futuro · 💬 Conversación y Cultura · 🌦️ Naturaleza, Clima y Animales · ⚽ Deportes, Hobbies y Diversión · 🎒 Escuela y Educación
- **New in v4:** 👶 Bebés, Niños y Crianza · 🎉 Fiestas, Tradiciones y Cultura · 🍽️ Restaurante, Hotel y Servicio · 🔧 Herramientas y Reparaciones · 🐕 Mascotas y Veterinario · 💈 Belleza, Bienestar y Mente · 🌱 Jardín, Campo y Aire Libre

### Stage 4 · Professional
Work, trades, medicine, law and paperwork, advanced grammar.
- 🏥 Salud y Emergencias · 🩺 Cuerpo y Medicina a Fondo · 💼 Trabajo y Negocios · 🏗️ Oficios y Construcción · ⚖️ Gobierno, Ley y Papeleo · 🧠 Gramática Avanzada
- **New in v4:** 🤝 Cuidado de Personas (caregiving and elder care) · 🏦 Dinero, Bancos y Seguros · 🚚 Almacén, Logística y Transporte · 🔗 Conectores y Conversación Fluida · ✉️ Cartas, Correos y Mensajes

### Stage 5 · Translator-in-Training
Slang, idioms, false friends, translation craft and ethics.
- 🗣️ La Calle: Español Real (street slang) · 🪤 Modismos y Falsos Amigos · 🎓 Academia del Traductor · 🏆 Gimnasio del Traductor
- **New in v4:** 🗺️ Dialectos y Regiones (the same word in Mexico, Spain, the Caribbean and South America) · 📰 Noticias, Política y Mundo · 🔬 Ciencia y Tecnología

### Optional bonus world · 18+
🔞 **Lo Que Realmente Oyes** (What You Actually Hear): the curse words, insults and rude slang you hear every day, with notes on how strong each one is and where it is used. It is **off by default**, hidden until you switch it on in Settings (with a confirmation), kept apart from the main course and never used as a wrong answer in normal lessons. It does not count toward your course percentage.

### Highlights of the practical content
- **Work:** retail and big-box store Spanish, warehouse and logistics, delivery driving, construction trades, hospitality, customer service, interviews and resumes.
- **Health:** doctors, pharmacy, emergency rooms, anatomy, caregiving for elderly family members, memory care and mental wellness.
- **Money and paperwork:** banking, bills, loans, insurance claims, taxes, immigration and government forms.
- **Home and family:** housing, repairs and tools, babies and kids, school, pets, holidays and traditions.
- **Real life Spanish:** street slang, regional differences, texting and emails, connectors that make you sound natural, and news vocabulary.
- **Translator craft:** register, false friends, idioms, legal, medical, financial and technical vocabulary, and practice sets.

---

## Progress, rewards and motivation

The game is designed so you can always see that you are moving forward.

### XP and levels
Every correct answer earns XP, with combo bonuses for streaks of right answers. Levels start easy and gradually grow (each level needs a little more than the last). There are **100+ levels** and **18 rank titles**, each with a Spanish name and English meaning: Turista Perdido (Lost Tourist), Viajero, Aprendiz, Hablante, Conversador, Traductor Junior, Traductor, Traductor Senior, Maestro de Idiomas, Leyenda de la Traducción and finally Maestro Supremo.

### Progress everywhere
- A **progress strip** on the home screen shows your level, course percentage, words learned and your current real-world Spanish band.
- Each unit and world shows its own progress bar.
- After every session a **progress snapshot** shows what changed.
- **Word milestones** (10, 25, 50 … up to 5,000 words) pay bonus XP and coins.

### Streaks, quests and goals
- **Daily streak** with a calendar heat map of the last five weeks. Missing a day uses a **Streak Freeze** if you own one.
- **Daily XP goal** you choose: 100 (chill), 200 (regular), 300 or 500.
- **Three daily quests** (lessons, XP, correct answers, reviews, combos, perfect lessons, listening), with a bonus chest for clearing all three.
- **Weekly goal** equal to five days of your daily goal, with a reward.

### Chests and return bonuses
- A **Daily Chest** with loot that grows with your streak.
- **Welcome Back bonus:** come back after three or more days away and you get a friendly bonus chest. No guilt, no lost progress.
- Chests for beating bosses and world finales.

### Coins and the shop
Coins (💎) come from answers, lessons, quests, chests and achievements. Spend them on:
- **Streak Freeze** (protects your streak)
- **XP Boost x2** for 15 minutes
- **Mystery Box**
- **5 color themes**: Neon Cyan & Magenta (default), Sunset Cantina, Selva Verde, Royal Gold, Papel (light theme)
- **16 avatars**

### Real missions
Many units include a **real-world mission**: a small challenge to try Spanish outside the app ("tell one person your name in Spanish today"). Completing them earns coins and achievements.

---

## 594 achievements

Achievements are grouped into 18 categories, shown as collapsible sections in the Rewards tab. A **Next up** list shows the ones you are closest to, with progress bars, and tapping any locked achievement shows exactly how far along you are. If many unlock at once they are combined into one celebration instead of spamming you.

| Category | Examples | Count |
|---|---|---|
| Real-World Skills | One for finishing every lesson of every unit | 196 |
| World Trophies | Conqueror and Word Wizard for each world | 86 |
| Drill Specialist | Three tiers (I, II, III) for each of 15 drill types | 45 |
| Habits | Study days, hours spent, quest streaks, weekend warrior, early bird, night owl, welcome back | 31 |
| Words | From "Primeras Palabras" (10 words) to "Cinco Mil" (5,000) | 29 |
| Skills & Accuracy | Perfect lessons, combos, right answers, 90% and 95% accuracy | 28 |
| Bosses & Worlds | Boss defeats, worlds conquered, clean knockouts, test-outs | 25 |
| Collector | Shop purchases, themes, avatars, chests, coins held | 22 |
| Lessons | 1 to 900 lessons completed | 17 |
| Review & Speaking | Vault reviews and speaking drills | 17 |
| Levels | Level 2 up to level 100 | 16 |
| Real-World Levels | Reaching each real-world Spanish band and job ability | 16 |
| Streaks | 2 days up to a full year | 15 |
| Mastery | 10 to 5,000 mastered words | 13 |
| XP | 500 up to 150,000 total XP | 12 |
| Street Smarts (18+) | Only appears when the 18+ world is on | 10 |
| Missions | 1 to 100 real-world missions | 9 |
| Meta | Unlock 10, 25 … 400 achievements | 7 |

The full list is in `docs/ACHIEVEMENTS.md`.

---

## Your Real-World Report

On the **Me** tab, the Real-World Report turns your word count into plain-language meaning:

- **Spanish level band** based on how many words and phrases you know: Pre-A1 (just starting), A1 (beginner, 200 words), A1+ Survival (600), A2 (1,200), A2+ (2,000), B1 (3,000), B1+ (4,000) and B2 vocabulary (5,000).
- **What you could do now:** "Answer 'where is it?' and 'how much?' at a store," "Be a useful front-line bilingual helper," and so on, up to starting interpreter or translator study.
- **Everyday speech coverage:** a rough estimate of how much of everyday spoken Spanish your vocabulary covers.
- **Your next unlock** and how many more words it takes.
- **Pace projection:** about how many more study days to the next band at your current pace.
- **Skills finished:** the real-world skill units you have completed.

An honest note appears in the report itself: vocabulary is only part of fluency. Listening, speaking and grammar practice matter too, and the bands are rough guides rather than an official test.

---

## Screens

- **Learn:** the world map with a "Continue" button, banners for streaks and reviews, and every world with its units.
- **Review:** the Vault, with words due, mixed practice and weak-word drills.
- **Words:** your personal pocket phrasebook. Search and filter everything you have learned, tap to hear it.
- **Rewards:** daily chest, quests, weekly goal, shop, themes, avatars and all achievements.
- **Me:** profile, stats, five-week calendar, Real-World Report, Road to Translator, settings and backup.

---

## Settings

- Show or hide phonetics everywhere
- Auto-play Spanish audio
- Sound effects and vibration
- Microphone for speaking drills (optional)
- **Open map** (unlock every lesson instead of following the path)
- **Show 18+ lessons** (curse words and street slang, off by default)
- Daily XP goal and voice speed
- Test the Spanish voice, and a full pronunciation guide
- **Backup:** export a backup code and import it on another device, or reset everything

---

## Saving and privacy

- Progress is saved automatically in your browser's local storage on your own device. There is no account and nothing is sent anywhere.
- To move to a new phone, use **Export backup** and **Import backup** on the Me tab.
- Clearing your browser's site data erases progress, so export a backup first if you plan to do that.

---

## Using the vocabulary data

`data/vocabulary.csv` opens in any spreadsheet app (Excel, Google Sheets, Numbers) and can be imported into flashcard programs. Columns: world number, world, unit, lesson, Spanish, pronunciation, English, note. Words that appear in more than one place are listed in each place they are taught.

---

## Things to know

- **Voices:** audio uses the speech voices built into your device. Quality varies by phone and browser. Spanish voices are free on modern iOS, Android, Windows and macOS.
- **Regional differences:** the course teaches widely understood Latin American Spanish and notes Spain and regional variants where they differ (see the **Regional Spanish** world).
- **Slang and curse words** change quickly and mean different things in different countries. The notes say where a word is common and how strong it is.
- **Vocabulary is not everything.** To reach professional translation level you will also need grammar practice, a lot of listening, reading real texts and eventually a certification course. ¡Habla! gives you a large, organised vocabulary base and the habit to keep going.

---

## Technical notes

- A single HTML file (about 575 KB) with all code, styles and lesson content inside. No frameworks, no server, no tracking.
- Works offline once opened; designed mobile-first and usable on desktop.
- Uses the browser's built-in speech synthesis for audio and, if you enable it, speech recognition for speaking drills.
- Save format is versioned and merged on load, so progress from earlier versions carries forward when new content is added.

---

## Credits

Designed and built for Tim as a practical, addictive way to learn Spanish. Content is original, written for this game.

Pronunciation respellings are a learning aid and approximate real Spanish sounds; for best results listen to the audio and to native speakers.

¡Mucha suerte, y a hablar! 🇲🇽🇪🇸🇦🇷🇨🇴
