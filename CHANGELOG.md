# SWANKI version history

Each version adds 0.1. Full backups of every version from 2.9 on are in
`Documents\Anki\Add-ons\SWANKI\Versions` (SWANKI menu → Versions & backups).
To go back: close Anki, unzip a version over the add-on folder, restart Anki.
Older versions (2.1–2.8) only have their main file (`__init__.py`) saved, in
`Versions\Partial backups (2.1-2.8)`.

## 2.52 - Search panel
- **New: Search Panel,** a small web browser on the right side of Anki. Highlight words on a card and click Online, or press Ctrl+Alt+F on any card. With nothing highlighted, the same button or keys open and close the panel.
- **Engines:** DuckDuckGo, Google, Bing, Google Images, PubMed, Wikipedia. Click another one to run the same search there; the last one you used is remembered. Change the list under `search_engines` in the add-on config.
- **Your keys are safe:** while you type in the panel, Space, Enter and 1-4 don't answer the card. Esc in the search box goes back to the card.
- **Google** may show an "I'm not a robot" check in the panel. The arrow (top right of the page) opens the page in your normal browser.
- **Off switch:** Feature Switches > "Search panel". Online then uses Synapse or your browser, as before.

## 2.51 - Hide button
- **New: Hide,** top right on the home screen. Everything but the sidebar disappears so you can see the background. The button moves to the sidebar's outer edge as a "Show" tab; click it (or Home / Decks) to bring everything back.

## 2.50 - No more flicker, smaller, less blue
- **Fixed:** panels flickering or vanishing when the mouse moved, the page scrolled or a theme was animated. The live background blur caused it; panels are now nearly solid instead.
- **Default dark look:** neutral grey instead of blue-grey. Blue stays on buttons, links and the selected item.
- **Smaller:** home screen and deck overview panel 14% smaller, Anki's Stats window 15% smaller. Change `SCALE` and `STATS_ZOOM` in `tokens.py` to adjust.

## 2.49 - Pinball
- **New mini-game: Pinball,** a space table. ← → (or A D) work the flippers; hold Space and let go to launch. Bumpers, slingshots, a wormhole, three top lanes (all three raise the multiplier, up to 5×) and six SWANKI letters (+10,000).
- **Missions:** the ring in the middle shows your progress. Every third mission gives an extra ball.
- **Ball save:** each ball comes back once if you lose it in the first 8 seconds. Your best score is saved.

## 2.48 - Glass home screen
- **New home screen:** glass sidebar (Home, Decks, Stats, Browse, Settings, Sync), exam countdown, three number cards, Daily Goals, Study Heatmap and your decks on one page. Anki's own top and bottom bars are hidden there and come back in a deck or review.
- **Light and dark:** everything follows Anki's Light / Dark setting and your SWANKI theme, live. Every theme now has both versions, and accent colours are adjusted so text stays readable.
- **One set of colours:** `tokens.py` holds all colours, glass and shadows. The home screen, deck overview, Timer, Music, Report, Games, pop-ups and SWANKI dialogs use it.
- **Deck search:** type in Search on the Decks card to jump to any deck, including subdecks.
- **Go back any time:** Feature Switches > "Glass home screen" off brings back the older cards.
- **Unchanged:** review cards, Smelt and Temper windows, and all your data.
- **Fixed:** tick boxes in the Exam Countdown list were hard to see; "Focus music & timer" was missing its "&".
## 2.47 - Smelt safety check, sorting and pop-ups
- **Safety check rewritten:** plain sentences with a colour. Green = no problem with deleting that card, yellow = your call, red = keep it. It looks at the merge draft as it is now, so facts the draft adds no longer count as lost.
- **Same answer, worded differently** (α 1 -adrenergic / α1-adrenergic antagonism, SSRIs / selective serotonin reuptake inhibitors) now goes to For Review, not Look-alikes. Pairs with matching answers are shown from 50% similar. These never merge by themselves.
- **Fixed:** Greek letters and arrows were ignored, so α1 and β1, or ↑ and ↓, counted as the same answer.
- **Fixed:** the merge draft could list the other card's right answer as a "Wrong choice".
- **Fixed:** the merge draft kept the other card's choice letters, e.g. "(Choice B)". It now names the choice.
- **Tick boxes:** the whole left edge of a row ticks it. The button shows how many: Move 2 to Review, Apply (3).
- **Sort:** click Similarity to switch between highest and lowest first.
- **Pop-ups** (done message, Apply question, warnings) match the window.

## 2.46 - Smelt redesign
- **Smelt Duplicates has a new look:** pairs on the left, the two cards side by side on the right. It stays light even when Anki is dark. Drag the title bar to move it, an edge to resize it; double-click the title for full size.
- **Tick the pairs you want**, then Apply. Auto pairs start ticked, For Review pairs never do.
- **Keep either card:** use ⇄ or a Keep box. The safety check, tags and merge draft are redone for the card you keep. Suspend and Keep both are in the Keep box too.
- **Merge draft is plain text** now, not HTML. One line per fact, • for a bullet.
- **Look-alikes:** tick several and move them to review together.
- **Undo fix:** a run of more than about 14 pairs is now still one Edit › Undo step.
- Same matching rules, re-checks and backups as before.

## 2.45 - End-of-deck progress window
- **Finish a deck** and SWANKI now takes you back to the Decks screen and opens a progress window: XP gained, level bar, new level or rank, challenges completed, and your accuracy and pace against your last 7 days.
- Closes with Nice!, Esc or a click outside. Part of the **XP, levels + daily challenges** switch. Cards and scheduling are never touched.

## 2.44 — Smelt Duplicates
- **SWANKI menu → Smelt Duplicates…** finds cards in the **EVMS BMB - Psych Block** deck that ask the same thing and merges them into the better card. It only shows when that deck exists, and it never reads any other deck (AnKing / AnkiHub included).
- **Deck picker:** any level of the Psych deck tree, with **Include subdecks**. **Compare with…** looks only for overlap between two decks.
- **Three tabs:** **Auto** (≥90% similar, same answer, same subject, passes every delete-safety check, nothing to merge but tags), **For Review** (both cards side by side, each failed check, and an editable "Also from…" merge draft), and **Look-alikes** (similar wording, different answer; listed only).
- **Per pair:** No change · Merge, then delete · Merge, then suspend · Keep both (hidden on future scans).
- **Apply** changes nothing until you confirm. It re-checks every note first (still EVMS, no ankihub_id, not edited since the scan), saves a JSON backup to `user_files\smelt_backups\`, tags notes `consolidated_<date>`, and makes the whole run **one Edit › Undo step**. Counts go to `user_files\smelt_runs.csv`.

## 2.43 — Focus Timer task list upgrades
- **Edit tasks after adding them:** click ✎ (or double-click a task) to change its name, session estimate or project/subject. Enter saves, Esc cancels.
- **Drag to reorder:** click and drag a task above or below others. It follows your cursor and the other tasks slide out of the way. A plain click still picks the current task.
- **Three separate cards:** your open tasks, an "Add a task" card, and a Done card with Clear done. Ticked tasks move down to Done.
- **Subject list with delete:** the Project / subject box shows your saved subjects. Click one to fill it in, or click its ✕ to remove it from the list.
- **Deck picker:** a Deck ▾ button next to "What are you studying?" lists your Anki decks and subdecks, with search. Picking one fills in the deck's short name, and its top deck as the subject if that box is empty.

## 2.42 — Works with renamed note types
- "Show AnKing cards in NBME style" now finds your cloze design under the name **NMBE cloze** as well as the old **AnKing NMBE**.
- Menu and help text use the new note-type names (NMBE basic, NMBE cloze).

## 2.41 — Cleaner menu, click-away windows, Matrix umbrella
- **Minimal SWANKI menu:** Focus Music, Focus Timer, Mini-Games and Exam Countdown on top; everything else grouped under **Look**, **Stats** and **Settings**. No icons, short names, checkmarks for on/off items. Every feature and shortcut is still there.
- **Click away to close:** Focus Music, Focus Timer, Mini-Games and Report close when you click anywhere else in Anki (an empty spot on the Decks screen, for example). Music keeps playing and the timer keeps running. Switching between SWANKI windows or into another program leaves them open. Turn it off in Settings → Close Pop-ups on Outside Click.
- **Matrix umbrella:** with the Matrix rain theme, hold the right mouse button on an empty spot of the Decks screen. The rain lands on your cursor tip, splashes off and pours down both sides, leaving a dry patch underneath that follows you as you drag. Right-clicking a deck still opens its menu.
- **Focus Timer follows your theme:** the timer card's colors (Focus / Short break / Long break, Start button, round dots) match Neon, Matrix, USA flag and Bouncing logo, with darker shades in light mode. With no theme it looks as before.
- **Default Cursor** (Look → Cursor): one tick for the plain system cursor with no glow and the laser pen off; untick to get your previous cursor back.
- **Question Status marks:** UWorld-style green ✓ (correct) and red ✗ (incorrect) next to each number; the current card is highlighted in NBME blue.
- **During breaks** setting moved to Focus Music (keep playing, pause music, or pause music + ambience).
- Report checkboxes restyled as round green checks.
- The SWANKI on/off switch is now a plain "SWANKI Enabled" item.

## 2.40 — Focus Music and Focus Timer windows
- The Focus panel is now two small windows, styled like Synapse's:
  - **Focus Music** (♫ in the top bar, Ctrl+Alt+M): two tabs. **Sounds**: a big now-playing card with a spinning record, the 7 built-in focus sounds as tiles, and your own songs and folders. **Ambiance**: the master mixer and Stop all, your mixes (built-in and saved, with music), and every ambient layer with L / M / H levels. Toggles: *Resume playback on startup* and *Play when a focus session starts*.
  - **Focus Timer** (⏱ in the top bar, Ctrl+Alt+T; Ctrl+Alt+P still starts / pauses): the timer and four tabs: **Tasks**, **Settings** (− / + steppers, switches), **Statistics** (total Pomodoros, focus time, current and best streak, last-7-days chart, today, reset) and **Analytics** (study time per deck over 30 days, with subdecks you can open).
- Closing a window only hides it: music keeps playing and the timer keeps counting. The top bar shows the countdown while the timer runs.
- Fixed: the heatmap's date pop-up appeared far from the cursor when a theme was on.

## 2.30 — Deck overview, sleek music player, harder XP
- **Harder XP:** 1 XP per minute answering + 1 XP per 10 cards; challenges give 15–50 XP. Attending (lv 65) now takes about a year of 4 h/day; Legend (lv 100) about 2.5 years.
- **Deck overview panel** (after clicking a deck): review / learn / new progress, 30-day retention with a mood face, hard cards (3+ lapses) and finished cards (mature) you can click to browse, 30-day study time, and a Brainstorm cloud of the deck's most frequent bold / underlined / cloze terms.
- **Report → Study time by deck** (last 30 days, answering time per top-level deck).
- **Minimal Decks screen** (SWANKI menu): one compact strip instead of SWANKI's cards.
- **Accent color** (SWANKI menu): Auto, Ocean, Orchid, Forest, Deluge, Horizon, Dusty, Coral, Gold, used across SWANKI's widgets and windows.
- **Music player redesign:** album-art player, big play button, "SWANKI sounds" tiles and "My music" tabs (your own files work as before).
- **4 new built-in sounds:** Beta focus (18 Hz), Library, Jazz café, Cozy fireside.
- **Pomodoro:** day streak, best streak and sessions in the Focus panel, plus a mini "⏱ Focus" timer in Anki's top bar (click to start / pause).

## 2.22 — Games follow your theme
- Neon Run, Snake and Pong now follow Anki's Light / Dark / Follow system setting and your SWANKI theme (neon, Matrix, USA, default): backgrounds, snake and food colors, paddles, ball, text and menus. Neon Run uses lighter versions of each level's scenery in light mode.

## 2.21 — Built-in focus music
- Three tracks made live inside SWANKI (no files, no copyright): Lo-fi beats, Ambient piano, Alpha focus (10 Hz binaural, use headphones). They sit at the top of your music list and work with auto-play and saved mixes.

## 2.20 — XP, levels and daily challenges
- XP from Anki's own review log: 10 XP per minute answering (max 2 min per card) + 1 XP per card, plus daily challenge bonuses.
- Levels 1–100 with med-school ranks (Pre-Med → MS1 … Intern → Chief Resident → Attending … Legend of Medicine).
- 3 daily challenges, checked automatically. Level card with streak on the Decks screen.
- Your level and rank show on the leaderboard.

## 2.19 — Exam countdown and daily plan
- SWANKI → Exam countdown: add exams (name, date, decks).
- Countdown bars on the Decks screen plus today's plan: new cards per day needed to finish by the exam, reviews due, and whether you're on track.

## 2.18 — AnKing cards in NBME style (display only)
- SWANKI → "Show AnKing cards in NBME style": AnKing cards are drawn with your AnKing NMBE design, with the Question Status column and undo. Notes, history and AnkiHub updates are untouched.

## 2.17 — Feature switches
- SWANKI → Feature switches: turn each part of SWANKI on or off.

## 2.16 — Kill switch
- SWANKI → "SWANKI is ON/OFF" (Ctrl+Alt+K) pauses every SWANKI feature at once. Cards are never touched.

## 2.15 — Report and Games follow your theme
- Report and Games windows now follow Anki's Light / Dark / Follow system setting and the SWANKI theme, like the Focus panel. (The game play areas themselves stay dark.)

## 2.14 — Focus panel: auto-play, music in mixes, light mode
- Music can start by itself: Music → Auto-play (when the Focus panel opens / when a focus session starts / off).
- Saved mixes can include the song and music volume (tick "+ music"); ♫ marks mixes with music.
- Focus panel colors follow Anki's Light / Dark / Follow system setting and the SWANKI theme (neon, matrix, USA, default).
- Fixed the deck panel flickering during lightning on neon themes.

## 2.13 — Online leaderboard goes live
- Connected to the SWANKI Supabase server. Turn sharing on in Focus panel → Report → Leaderboard.

## 2.12 — Question Status column
- Numbered list on the left of NBME Question, NBME Question+ and AnKing NMBE cards, like UWorld.
- Starts fresh every study session: 1 = first card shown, 2 = second, and so on. A card you
  pressed Again on gets a new number when it comes back.
- Each number is colored by your answer (Again / Hard / Good / Easy); the current card is highlighted.
  Greyed numbers show how many cards are still due.
- Click a past number for a read-only preview of that card (never re-grades it).
- Top-left box shows "Item: N of total". Undo removes the last number. Display only: timing and
  scheduling are unchanged.

## 2.11 — Previous (undo) button on all NBME card types
- Previous button on NBME Question and NBME Question+ now undoes the last answer, same as Ctrl+Z
  (AnKing NMBE already had it).

## 2.10 — Version history and backups
- This changelog.
- Automatic zip backup of each new version, plus SWANKI → Versions & backups menu.

## 2.9 — Online leaderboard (built, not live yet)
- Focus panel → Report → Leaderboard: rankings by time spent answering cards (Today / This week /
  All time), opt-in sharing with a display name. Waiting on the Supabase server to be set up.

## 2.6 – 2.8 — Focus panel, games, laser cursor
- Focus panel (Ctrl+Alt+M): Pomodoro focus timer (Ctrl+Alt+P), ambient sounds, music player, tasks.
- Report window: focus history, charts, Pomofocus CSV import/export.
- Mini-games for breaks / attention reset.
- Laser cursor trail.

## 2.5 — Study heatmap
- Review heatmap on the Decks screen.

## 2.4 — Custom cursor
- Cursor shape, size, color and glow options.

## 2.3 — Neon photo themes
- Photo-based neon Decks-screen themes, with shuffle.

## 2.2 — Neon themes
- Neon City and Neon Rain Decks-screen themes, glow toggle.

## 2.1 and earlier
- Started as "Question Timer Ranges", renamed "SW Mods", then "SWANKI".
- Times each card until the answer is shown; today's counts by time range in the SW banner on the
  Decks screen; Question Timer history table.
- SWANKI top-bar menu; Matrix, USA flag and DVD themes.
