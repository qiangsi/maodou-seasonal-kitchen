# Maodou Seasonal Kitchen

> Built fresh for OpenGame Game Jam #1 (December 2026) · Puzzle & casual track

A cozy little kitchen that follows the 24 solar terms. Guests order, you pick ingredients, cook, and serve — dishes made with in-season ingredients earn +50% coins, while out-of-season ingredients cook 1 second slower per step. Chop, boil, stir-fry and steam — don't keep guests waiting!

## How to play

1. **Read the order**: each guest's bubble shows the dish they want.
2. **Prep**: tap two ingredients in the pantry to match a recipe (12 dishes, listed in the in-game recipe book).
3. **Cook**: tap stations in recipe order — Chop 2s, Boil 3s, Stir-fry 3s, Steam 4s — and wait for the progress bar.
4. **Serve**: the finished dish goes to the tray. Tap it, then tap the matching guest. A wrong serve costs 20% patience.
5. **Goal**: serve the target number of guests in 100 seconds (4 in level 1, +1 every 3 levels). No guest lost = 3 stars, 1 lost = 2 stars, finishing = 1 star.
6. **Upgrades**: spend coins on a Faster Knife (chop −0.5s), Faster Stove (all cooking −0.5s), Calm Customers (patience +20%), and Extra Tables (3rd, then 4th table).

## 24 solar terms · 24 levels

Lichun, Yushui, Jingzhe, Chunfen, Qingming, Guyu, Lixia, Xiaoman, Mangzhong, Xiazhi, Xiaoshu, Dashu, Liqiu, Chushu, Bailu, Qiufen, Hanlu, Shuangjiang, Lidong, Xiaoxue, Daxue, Dongzhi, Xiaohan, Dahan — one term per level, unlocked in order. Two-step dishes appear from level 7. Finishing all 24 shows a win screen. Endless mode is also available: guests keep coming, the run ends after 3 guests leave, chase your best score.

## The 12 dishes

| Dish | Ingredients | Steps | Season | Price |
|---|---|---|---|---|
| Spring Pancake | Pea shoots + Bamboo shoot | Chop → Stir-fry | Spring | 12 |
| Greens Spring Roll | Shepherd's purse + Pea shoots | Chop → Steam | Spring | 14 |
| Melon Cool Soup | Watermelon + Cucumber | Chop | Summer | 10 |
| Lotus Leaf Porridge | Lotus leaf + Cucumber | Boil | Summer | 11 |
| Cucumber Salad | Cucumber + Pea shoots | Chop | Summer | 9 |
| Pumpkin Soup | Pumpkin + Chestnut | Boil | Autumn | 13 |
| Steamed Crab | Crab + Pumpkin | Steam | Autumn | 20 |
| Chestnut Cabbage | Chestnut + Cabbage | Stir-fry | Autumn | 14 |
| Cured Pork Rice | Cured pork + Cabbage | Steam | Winter | 16 |
| Radish Soup | Radish + Cabbage | Boil | Winter | 11 |
| Cured Pork & Radish | Cured pork + Radish | Stir-fry | Winter | 15 |
| Winter Dumplings | Radish + Bamboo shoot | Chop → Boil | Winter | 15 |

In-season dishes earn +50%. A Spring Pancake sold in spring earns 18 coins.

## Controls

- Mouse throughout; keys `1-4` pick a station, `Space` pauses, `M` mutes, `Esc` returns to menu.
- In-game language switcher: Simplified Chinese (default) / Traditional Chinese / English / Japanese.
- Progress, coins, stars and endless best score are saved in browser localStorage.

## Tech

- Single-file HTML5: one `index.html`, zero external dependencies (no CDN, no fonts, no images, no APIs, no keys).
- First frame renders offline; the file is about 60 KB and loads in under 3 seconds; designed for desktop browser windows from 1024×640 to 1920×1080.
- Sound effects are synthesized with WebAudio (four station timbres, guest/patience cues, done/serve/fail jingles, pentatonic BGM loop), no audio files; emoji are used only for food icons, UI buttons use text labels.

## OpenGame compliance note

- Made fresh during the jam in December 2026; no gameplay code, levels or systems were reused from any earlier game — only the generic idea of "cooking" was borrowed.
- Free to play, no login wall, no ads, no payments, no crypto, no tracking; playable with desktop mouse and keyboard; a winning entry can stay on OpenGame for at least one year.
- Primary track: Puzzle & casual. Also suitable for cross-submission to the Chroma Awards games division (Puzzle & strategy / Arcade & party).

> v0.1.1 (2026-12-02): fixed serving — the tables/stations UI is no longer rebuilt every frame; tapping a table serves the matching dish from the tray directly; the first guest of level 1 always orders a pancake; Clear Hand can discard a selected tray dish; wrong serves show visible feedback; added a pause banner and small-screen layout.
> v0.1.2 (2026-12-02): table and station nodes are now created once per game and never rebuilt, so clicks always land on live nodes; real-DOM regression test passes (a 12-second-old reference still serves).
> v0.1.3 (2026-12-13): sound extension — distinct synthesized timbres for chop/boil/stir-fry/steam, guest-arrival chime, patience warning, guest-leaves and level-failed jingles, plus a low-volume pentatonic BGM loop (ducks on pause, fully silenced by mute). Gameplay and UI unchanged.
