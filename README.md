# Weiss Schwarz Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Weiss Schwarz set (**174 sets**, **31,907 cards**).

**Browse the full [Weiss Schwarz Card Database](https://weissschwarz.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Weiss Schwarz set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://weissschwarz.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Weiss-Schwarz-Card-CSV/main/sets/Weiss-Schwarz-Attack-on-Titan.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Weiss-Schwarz-Card-CSV/main/sets/Weiss-Schwarz-Attack-on-Titan.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Weiss-Schwarz-Card-CSV/main/sets/Weiss-Schwarz-Attack-on-Titan.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Weiss-Schwarz-Card-CSV/main/sets/Weiss-Schwarz-Attack-on-Titan.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Weiss Schwarz Card Database](https://weissschwarz.tradingcarddex.com/database) covers every Weiss Schwarz set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Weiss Schwarz Card Database](https://weissschwarz.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Weiss Schwarz Card CSV Index

**Total: 174 sets (31,907 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [[OSHI NO KO]](https://weissschwarz.tradingcarddex.com/sets/oshi-no-ko-card-list) | 261 | [`sets/Weiss-Schwarz-OSHI-NO-KO.csv`](sets/Weiss-Schwarz-OSHI-NO-KO.csv) |
| [[OSHI NO KO] Vol.2](https://weissschwarz.tradingcarddex.com/sets/oshi-no-ko-vol-2-card-list) | 226 | [`sets/Weiss-Schwarz-OSHI-NO-KO-Vol-2.csv`](sets/Weiss-Schwarz-OSHI-NO-KO-Vol-2.csv) |
| [Accel World](https://weissschwarz.tradingcarddex.com/sets/accel-world-card-list) | 146 | [`sets/Weiss-Schwarz-Accel-World.csv`](sets/Weiss-Schwarz-Accel-World.csv) |
| [Accel World -Infinite Burst-](https://weissschwarz.tradingcarddex.com/sets/accel-world-infinite-burst-card-list) | 127 | [`sets/Weiss-Schwarz-Accel-World-Infinite-Burst.csv`](sets/Weiss-Schwarz-Accel-World-Infinite-Burst.csv) |
| [Adventure Time](https://weissschwarz.tradingcarddex.com/sets/adventure-time-card-list) | 178 | [`sets/Weiss-Schwarz-Adventure-Time.csv`](sets/Weiss-Schwarz-Adventure-Time.csv) |
| [Angel Beats! Re:Edit](https://weissschwarz.tradingcarddex.com/sets/angel-beats-re-edit-card-list) | 194 | [`sets/Weiss-Schwarz-Angel-Beats-Re-Edit.csv`](sets/Weiss-Schwarz-Angel-Beats-Re-Edit.csv) |
| [Arifureta: From Commonplace to World's Strongest](https://weissschwarz.tradingcarddex.com/sets/arifureta-from-commonplace-to-world-s-strongest-card-list) | 192 | [`sets/Weiss-Schwarz-Arifureta-From-Commonplace-to-Worlds-Strongest.csv`](sets/Weiss-Schwarz-Arifureta-From-Commonplace-to-Worlds-Strongest.csv) |
| [Attack on Titan](https://weissschwarz.tradingcarddex.com/sets/attack-on-titan-card-list) | 171 | [`sets/Weiss-Schwarz-Attack-on-Titan.csv`](sets/Weiss-Schwarz-Attack-on-Titan.csv) |
| [Attack on Titan Vol. 2](https://weissschwarz.tradingcarddex.com/sets/attack-on-titan-vol-2-card-list) | 150 | [`sets/Weiss-Schwarz-Attack-on-Titan-Vol-2.csv`](sets/Weiss-Schwarz-Attack-on-Titan-Vol-2.csv) |
| [Attack On Titan: Final Season](https://weissschwarz.tradingcarddex.com/sets/attack-on-titan-final-season-card-list) | 204 | [`sets/Weiss-Schwarz-Attack-On-Titan-Final-Season.csv`](sets/Weiss-Schwarz-Attack-On-Titan-Final-Season.csv) |
| [Avatar: The Last Airbender](https://weissschwarz.tradingcarddex.com/sets/avatar-the-last-airbender-card-list) | 203 | [`sets/Weiss-Schwarz-Avatar-The-Last-Airbender.csv`](sets/Weiss-Schwarz-Avatar-The-Last-Airbender.csv) |
| [Ayakashi Triangle](https://weissschwarz.tradingcarddex.com/sets/ayakashi-triangle-card-list) | 211 | [`sets/Weiss-Schwarz-Ayakashi-Triangle.csv`](sets/Weiss-Schwarz-Ayakashi-Triangle.csv) |
| [Azur Lane](https://weissschwarz.tradingcarddex.com/sets/azur-lane-card-list) | 517 | [`sets/Weiss-Schwarz-Azur-Lane.csv`](sets/Weiss-Schwarz-Azur-Lane.csv) |
| [Azur Lane Vol. 2](https://weissschwarz.tradingcarddex.com/sets/azur-lane-vol-2-card-list) | 333 | [`sets/Weiss-Schwarz-Azur-Lane-Vol-2.csv`](sets/Weiss-Schwarz-Azur-Lane-Vol-2.csv) |
| [BAKEMONOGATARI](https://weissschwarz.tradingcarddex.com/sets/bakemonogatari-card-list) | 149 | [`sets/Weiss-Schwarz-BAKEMONOGATARI.csv`](sets/Weiss-Schwarz-BAKEMONOGATARI.csv) |
| [BanG Dream!](https://weissschwarz.tradingcarddex.com/sets/bang-dream-card-list) | 204 | [`sets/Weiss-Schwarz-BanG-Dream.csv`](sets/Weiss-Schwarz-BanG-Dream.csv) |
| [BanG Dream! 10th Anniversary! Premium Booster](https://weissschwarz.tradingcarddex.com/sets/bang-dream-10th-anniversary-premium-booster-card-list) | 181 | [`sets/Weiss-Schwarz-BanG-Dream-10th-Anniversary-Premium-Booster.csv`](sets/Weiss-Schwarz-BanG-Dream-10th-Anniversary-Premium-Booster.csv) |
| [BanG Dream! Girls Band Party!](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-card-list) | 303 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party.csv) |
| [BanG Dream! Girls Band Party! 5th Anniversary](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-5th-anniversary-card-list) | 285 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-5th-Anniversary.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-5th-Anniversary.csv) |
| [BanG Dream! Girls Band Party! Countdown Collection Premium Booster](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-countdown-collection-premium-booster-card-list) | 300 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Countdown-Collection-Premium-Booster.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Countdown-Collection-Premium-Booster.csv) |
| [BanG Dream! Girls Band Party! MULTI LIVE](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-multi-live-card-list) | 253 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-MULTI-LIVE.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-MULTI-LIVE.csv) |
| [BanG Dream! Girls Band Party! Premium Booster](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-premium-booster-card-list) | 73 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Premium-Booster.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Premium-Booster.csv) |
| [BanG Dream! Girls Band Party! Vol.2](https://weissschwarz.tradingcarddex.com/sets/bang-dream-girls-band-party-vol-2-card-list) | 253 | [`sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Vol-2.csv`](sets/Weiss-Schwarz-BanG-Dream-Girls-Band-Party-Vol-2.csv) |
| [BanG Dream! Vol.2](https://weissschwarz.tradingcarddex.com/sets/bang-dream-vol-2-card-list) | 306 | [`sets/Weiss-Schwarz-BanG-Dream-Vol-2.csv`](sets/Weiss-Schwarz-BanG-Dream-Vol-2.csv) |
| [Batman Ninja](https://weissschwarz.tradingcarddex.com/sets/batman-ninja-card-list) | 167 | [`sets/Weiss-Schwarz-Batman-Ninja.csv`](sets/Weiss-Schwarz-Batman-Ninja.csv) |
| [Blue Archive](https://weissschwarz.tradingcarddex.com/sets/blue-archive-card-list) | 332 | [`sets/Weiss-Schwarz-Blue-Archive.csv`](sets/Weiss-Schwarz-Blue-Archive.csv) |
| [Blue Archive The Animation](https://weissschwarz.tradingcarddex.com/sets/blue-archive-the-animation-card-list) | 221 | [`sets/Weiss-Schwarz-Blue-Archive-The-Animation.csv`](sets/Weiss-Schwarz-Blue-Archive-The-Animation.csv) |
| [BOCCHI THE ROCK!](https://weissschwarz.tradingcarddex.com/sets/bocchi-the-rock-card-list) | 260 | [`sets/Weiss-Schwarz-BOCCHI-THE-ROCK.csv`](sets/Weiss-Schwarz-BOCCHI-THE-ROCK.csv) |
| [BOFURI: I Don't Want to Get Hurt, so I'll Max Out My Defense](https://weissschwarz.tradingcarddex.com/sets/bofuri-i-don-t-want-to-get-hurt-so-i-ll-max-out-my-defense-card-list) | 191 | [`sets/Weiss-Schwarz-BOFURI-I-Dont-Want-to-Get-Hurt-so-Ill-Max-Out-My-Defense.csv`](sets/Weiss-Schwarz-BOFURI-I-Dont-Want-to-Get-Hurt-so-Ill-Max-Out-My-Defense.csv) |
| [Bushiroad Event Cards](https://weissschwarz.tradingcarddex.com/sets/bushiroad-event-cards-card-list) | 82 | [`sets/Weiss-Schwarz-Bushiroad-Event-Cards.csv`](sets/Weiss-Schwarz-Bushiroad-Event-Cards.csv) |
| [Cardcaptor Sakura: Clear Card](https://weissschwarz.tradingcarddex.com/sets/cardcaptor-sakura-clear-card-card-list) | 170 | [`sets/Weiss-Schwarz-Cardcaptor-Sakura-Clear-Card.csv`](sets/Weiss-Schwarz-Cardcaptor-Sakura-Clear-Card.csv) |
| [Chainsaw Man](https://weissschwarz.tradingcarddex.com/sets/chainsaw-man-card-list) | 207 | [`sets/Weiss-Schwarz-Chainsaw-Man.csv`](sets/Weiss-Schwarz-Chainsaw-Man.csv) |
| [DANDADAN](https://weissschwarz.tradingcarddex.com/sets/dandadan-card-list) | 6 | [`sets/Weiss-Schwarz-DANDADAN.csv`](sets/Weiss-Schwarz-DANDADAN.csv) |
| [Date A Bullet](https://weissschwarz.tradingcarddex.com/sets/date-a-bullet-card-list) | 112 | [`sets/Weiss-Schwarz-Date-A-Bullet.csv`](sets/Weiss-Schwarz-Date-A-Bullet.csv) |
| [Date A Live](https://weissschwarz.tradingcarddex.com/sets/date-a-live-card-list) | 176 | [`sets/Weiss-Schwarz-Date-A-Live.csv`](sets/Weiss-Schwarz-Date-A-Live.csv) |
| [Date A Live Vol.2](https://weissschwarz.tradingcarddex.com/sets/date-a-live-vol-2-card-list) | 155 | [`sets/Weiss-Schwarz-Date-A-Live-Vol-2.csv`](sets/Weiss-Schwarz-Date-A-Live-Vol-2.csv) |
| [Dengeki Bunko](https://weissschwarz.tradingcarddex.com/sets/dengeki-bunko-card-list) | 392 | [`sets/Weiss-Schwarz-Dengeki-Bunko.csv`](sets/Weiss-Schwarz-Dengeki-Bunko.csv) |
| [Disgaea](https://weissschwarz.tradingcarddex.com/sets/disgaea-card-list) | 218 | [`sets/Weiss-Schwarz-Disgaea.csv`](sets/Weiss-Schwarz-Disgaea.csv) |
| [FAIRY TAIL 100 YEARS QUEST](https://weissschwarz.tradingcarddex.com/sets/fairy-tail-100-years-quest-card-list) | 236 | [`sets/Weiss-Schwarz-FAIRY-TAIL-100-YEARS-QUEST.csv`](sets/Weiss-Schwarz-FAIRY-TAIL-100-YEARS-QUEST.csv) |
| [Fairy Tail Chronicle Set](https://weissschwarz.tradingcarddex.com/sets/fairy-tail-chronicle-set-card-list) | 177 | [`sets/Weiss-Schwarz-Fairy-Tail-Chronicle-Set.csv`](sets/Weiss-Schwarz-Fairy-Tail-Chronicle-Set.csv) |
| [Fairy Tail ver.E](https://weissschwarz.tradingcarddex.com/sets/fairy-tail-ver-e-card-list) | 181 | [`sets/Weiss-Schwarz-Fairy-Tail-ver-E.csv`](sets/Weiss-Schwarz-Fairy-Tail-ver-E.csv) |
| [Fate/Apocrypha](https://weissschwarz.tradingcarddex.com/sets/fate-apocrypha-card-list) | 161 | [`sets/Weiss-Schwarz-Fate-Apocrypha.csv`](sets/Weiss-Schwarz-Fate-Apocrypha.csv) |
| [Fate/Grand Order Absolute Demonic Front: Babylonia](https://weissschwarz.tradingcarddex.com/sets/fate-grand-order-absolute-demonic-front-babylonia-card-list) | 166 | [`sets/Weiss-Schwarz-Fate-Grand-Order-Absolute-Demonic-Front-Babylonia.csv`](sets/Weiss-Schwarz-Fate-Grand-Order-Absolute-Demonic-Front-Babylonia.csv) |
| [Fate/Grand Order THE MOVIE Divine Realm of the Round Table: Camelot](https://weissschwarz.tradingcarddex.com/sets/fate-grand-order-the-movie-divine-realm-of-the-round-table-camelot-card-list) | 159 | [`sets/Weiss-Schwarz-Fate-Grand-Order-THE-MOVIE-Divine-Realm-of-the-Round-Table-Camelot.csv`](sets/Weiss-Schwarz-Fate-Grand-Order-THE-MOVIE-Divine-Realm-of-the-Round-Table-Camelot.csv) |
| [Fate/kaleid liner PRISMA ILLYA DX](https://weissschwarz.tradingcarddex.com/sets/fate-kaleid-liner-prisma-illya-dx-card-list) | 109 | [`sets/Weiss-Schwarz-Fate-kaleid-liner-PRISMA-ILLYA-DX.csv`](sets/Weiss-Schwarz-Fate-kaleid-liner-PRISMA-ILLYA-DX.csv) |
| [Fate/stay night [Heaven’s Feel]](https://weissschwarz.tradingcarddex.com/sets/fate-stay-night-heaven-s-feel-card-list) | 141 | [`sets/Weiss-Schwarz-Fate-stay-night-Heaven-s-Feel.csv`](sets/Weiss-Schwarz-Fate-stay-night-Heaven-s-Feel.csv) |
| [Fate/stay night [Heaven’s Feel] Vol.2](https://weissschwarz.tradingcarddex.com/sets/fate-stay-night-heaven-s-feel-vol-2-card-list) | 141 | [`sets/Weiss-Schwarz-Fate-stay-night-Heaven-s-Feel-Vol-2.csv`](sets/Weiss-Schwarz-Fate-stay-night-Heaven-s-Feel-Vol-2.csv) |
| [Fate/stay night [Unlimited Blade Works]](https://weissschwarz.tradingcarddex.com/sets/fate-stay-night-unlimited-blade-works-card-list) | 149 | [`sets/Weiss-Schwarz-Fate-stay-night-Unlimited-Blade-Works.csv`](sets/Weiss-Schwarz-Fate-stay-night-Unlimited-Blade-Works.csv) |
| [Fate/stay night [Unlimited Blade Works] Vol. II](https://weissschwarz.tradingcarddex.com/sets/fate-stay-night-unlimited-blade-works-vol-ii-card-list) | 128 | [`sets/Weiss-Schwarz-Fate-stay-night-Unlimited-Blade-Works-Vol-II.csv`](sets/Weiss-Schwarz-Fate-stay-night-Unlimited-Blade-Works-Vol-II.csv) |
| [Fate/Zero](https://weissschwarz.tradingcarddex.com/sets/fate-zero-card-list) | 153 | [`sets/Weiss-Schwarz-Fate-Zero.csv`](sets/Weiss-Schwarz-Fate-Zero.csv) |
| [Fate/Zero Chronicle Set](https://weissschwarz.tradingcarddex.com/sets/fate-zero-chronicle-set-card-list) | 147 | [`sets/Weiss-Schwarz-Fate-Zero-Chronicle-Set.csv`](sets/Weiss-Schwarz-Fate-Zero-Chronicle-Set.csv) |
| [Forbidden Door](https://weissschwarz.tradingcarddex.com/sets/forbidden-door-card-list) | 315 | [`sets/Weiss-Schwarz-Forbidden-Door.csv`](sets/Weiss-Schwarz-Forbidden-Door.csv) |
| [Frieren: Beyond Journey’s End](https://weissschwarz.tradingcarddex.com/sets/frieren-beyond-journey-s-end-card-list) | 276 | [`sets/Weiss-Schwarz-Frieren-Beyond-Journey-s-End.csv`](sets/Weiss-Schwarz-Frieren-Beyond-Journey-s-End.csv) |
| [Fujimi Fantasia Bunko](https://weissschwarz.tradingcarddex.com/sets/fujimi-fantasia-bunko-card-list) | 188 | [`sets/Weiss-Schwarz-Fujimi-Fantasia-Bunko.csv`](sets/Weiss-Schwarz-Fujimi-Fantasia-Bunko.csv) |
| [Fujimi Fantasia Bunko Vol.2](https://weissschwarz.tradingcarddex.com/sets/fujimi-fantasia-bunko-vol-2-card-list) | 408 | [`sets/Weiss-Schwarz-Fujimi-Fantasia-Bunko-Vol-2.csv`](sets/Weiss-Schwarz-Fujimi-Fantasia-Bunko-Vol-2.csv) |
| [Girls Band Cry Premium Booster](https://weissschwarz.tradingcarddex.com/sets/girls-band-cry-premium-booster-card-list) | 2 | [`sets/Weiss-Schwarz-Girls-Band-Cry-Premium-Booster.csv`](sets/Weiss-Schwarz-Girls-Band-Cry-Premium-Booster.csv) |
| [Goblin Slayer](https://weissschwarz.tradingcarddex.com/sets/goblin-slayer-card-list) | 165 | [`sets/Weiss-Schwarz-Goblin-Slayer.csv`](sets/Weiss-Schwarz-Goblin-Slayer.csv) |
| [GODDESS OF VICTORY: NIKKE](https://weissschwarz.tradingcarddex.com/sets/goddess-of-victory-nikke-card-list) | 376 | [`sets/Weiss-Schwarz-GODDESS-OF-VICTORY-NIKKE.csv`](sets/Weiss-Schwarz-GODDESS-OF-VICTORY-NIKKE.csv) |
| [GODDESS OF VICTORY: NIKKE Vol.2](https://weissschwarz.tradingcarddex.com/sets/goddess-of-victory-nikke-vol-2-card-list) | 318 | [`sets/Weiss-Schwarz-GODDESS-OF-VICTORY-NIKKE-Vol-2.csv`](sets/Weiss-Schwarz-GODDESS-OF-VICTORY-NIKKE-Vol-2.csv) |
| [Guilty Gear -Strive-](https://weissschwarz.tradingcarddex.com/sets/guilty-gear-strive-card-list) | 216 | [`sets/Weiss-Schwarz-Guilty-Gear-Strive.csv`](sets/Weiss-Schwarz-Guilty-Gear-Strive.csv) |
| [Gurren Lagann](https://weissschwarz.tradingcarddex.com/sets/gurren-lagann-card-list) | 158 | [`sets/Weiss-Schwarz-Gurren-Lagann.csv`](sets/Weiss-Schwarz-Gurren-Lagann.csv) |
| [Hatsune Miku -Project DIVA- f](https://weissschwarz.tradingcarddex.com/sets/hatsune-miku-project-diva-f-card-list) | 195 | [`sets/Weiss-Schwarz-Hatsune-Miku-Project-DIVA-f.csv`](sets/Weiss-Schwarz-Hatsune-Miku-Project-DIVA-f.csv) |
| [HATSUNE MIKU: COLORFUL STAGE!](https://weissschwarz.tradingcarddex.com/sets/hatsune-miku-colorful-stage-card-list) | 355 | [`sets/Weiss-Schwarz-HATSUNE-MIKU-COLORFUL-STAGE.csv`](sets/Weiss-Schwarz-HATSUNE-MIKU-COLORFUL-STAGE.csv) |
| [Hatsune Miku: Project DIVA F 2nd](https://weissschwarz.tradingcarddex.com/sets/hatsune-miku-project-diva-f-2nd-card-list) | 179 | [`sets/Weiss-Schwarz-Hatsune-Miku-Project-DIVA-F-2nd.csv`](sets/Weiss-Schwarz-Hatsune-Miku-Project-DIVA-F-2nd.csv) |
| [hololive production](https://weissschwarz.tradingcarddex.com/sets/hololive-production-card-list) | 663 | [`sets/Weiss-Schwarz-hololive-production.csv`](sets/Weiss-Schwarz-hololive-production.csv) |
| [hololive production feat. Weiss Schwarz Ambassadors Premium Set](https://weissschwarz.tradingcarddex.com/sets/hololive-production-feat-weiss-schwarz-ambassadors-premium-set-card-list) | 36 | [`sets/Weiss-Schwarz-hololive-production-feat-Weiss-Schwarz-Ambassadors-Premium-Set.csv`](sets/Weiss-Schwarz-hololive-production-feat-Weiss-Schwarz-Ambassadors-Premium-Set.csv) |
| [hololive production Premium Booster](https://weissschwarz.tradingcarddex.com/sets/hololive-production-premium-booster-card-list) | 162 | [`sets/Weiss-Schwarz-hololive-production-Premium-Booster.csv`](sets/Weiss-Schwarz-hololive-production-Premium-Booster.csv) |
| [hololive production Summer Collection Premium Booster](https://weissschwarz.tradingcarddex.com/sets/hololive-production-summer-collection-premium-booster-card-list) | 162 | [`sets/Weiss-Schwarz-hololive-production-Summer-Collection-Premium-Booster.csv`](sets/Weiss-Schwarz-hololive-production-Summer-Collection-Premium-Booster.csv) |
| [hololive production Vol.2](https://weissschwarz.tradingcarddex.com/sets/hololive-production-vol-2-card-list) | 411 | [`sets/Weiss-Schwarz-hololive-production-Vol-2.csv`](sets/Weiss-Schwarz-hololive-production-Vol-2.csv) |
| [Is it Wrong to Try to Pick Up Girls in a Dungeon?](https://weissschwarz.tradingcarddex.com/sets/is-it-wrong-to-try-to-pick-up-girls-in-a-dungeon-card-list) | 176 | [`sets/Weiss-Schwarz-Is-it-Wrong-to-Try-to-Pick-Up-Girls-in-a-Dungeon.csv`](sets/Weiss-Schwarz-Is-it-Wrong-to-Try-to-Pick-Up-Girls-in-a-Dungeon.csv) |
| [JoJo's Bizarre Adventure: Golden Wind](https://weissschwarz.tradingcarddex.com/sets/jojo-s-bizarre-adventure-golden-wind-card-list) | 246 | [`sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Golden-Wind.csv`](sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Golden-Wind.csv) |
| [JoJo's Bizarre Adventure: Stardust Crusaders Premium Booster](https://weissschwarz.tradingcarddex.com/sets/jojo-s-bizarre-adventure-stardust-crusaders-premium-booster-card-list) | 130 | [`sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Stardust-Crusaders-Premium-Booster.csv`](sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Stardust-Crusaders-Premium-Booster.csv) |
| [JoJo's Bizarre Adventure: Stone Ocean Premium Booster](https://weissschwarz.tradingcarddex.com/sets/jojo-s-bizarre-adventure-stone-ocean-premium-booster-card-list) | 131 | [`sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Stone-Ocean-Premium-Booster.csv`](sets/Weiss-Schwarz-JoJos-Bizarre-Adventure-Stone-Ocean-Premium-Booster.csv) |
| [Kaguya-sama: Love is War](https://weissschwarz.tradingcarddex.com/sets/kaguya-sama-love-is-war-card-list) | 178 | [`sets/Weiss-Schwarz-Kaguya-sama-Love-is-War.csv`](sets/Weiss-Schwarz-Kaguya-sama-Love-is-War.csv) |
| [Kaguya-Sama: Love is War?](https://weissschwarz.tradingcarddex.com/sets/kaguya-sama-love-is-war2-card-list) | 173 | [`sets/Weiss-Schwarz-Kaguya-Sama-Love-is-War.csv`](sets/Weiss-Schwarz-Kaguya-Sama-Love-is-War.csv) |
| [KanColle](https://weissschwarz.tradingcarddex.com/sets/kancolle-card-list) | 262 | [`sets/Weiss-Schwarz-KanColle.csv`](sets/Weiss-Schwarz-KanColle.csv) |
| [KanColle, 2nd Fleet](https://weissschwarz.tradingcarddex.com/sets/kancolle-2nd-fleet-card-list) | 152 | [`sets/Weiss-Schwarz-KanColle-2nd-Fleet.csv`](sets/Weiss-Schwarz-KanColle-2nd-Fleet.csv) |
| [KanColle: Arrival! Reinforcement Fleets from Europe!](https://weissschwarz.tradingcarddex.com/sets/kancolle-arrival-reinforcement-fleets-from-europe-card-list) | 138 | [`sets/Weiss-Schwarz-KanColle-Arrival-Reinforcement-Fleets-from-Europe.csv`](sets/Weiss-Schwarz-KanColle-Arrival-Reinforcement-Fleets-from-Europe.csv) |
| [KanColle: Fleet in the Deep Sea, Sighted!](https://weissschwarz.tradingcarddex.com/sets/kancolle-fleet-in-the-deep-sea-sighted-card-list) | 118 | [`sets/Weiss-Schwarz-KanColle-Fleet-in-the-Deep-Sea-Sighted.csv`](sets/Weiss-Schwarz-KanColle-Fleet-in-the-Deep-Sea-Sighted.csv) |
| [KILL la KILL](https://weissschwarz.tradingcarddex.com/sets/kill-la-kill-card-list) | 156 | [`sets/Weiss-Schwarz-KILL-la-KILL.csv`](sets/Weiss-Schwarz-KILL-la-KILL.csv) |
| [KILL la KILL Power Up Set](https://weissschwarz.tradingcarddex.com/sets/kill-la-kill-power-up-set-card-list) | 23 | [`sets/Weiss-Schwarz-KILL-la-KILL-Power-Up-Set.csv`](sets/Weiss-Schwarz-KILL-la-KILL-Power-Up-Set.csv) |
| [KonoSuba](https://weissschwarz.tradingcarddex.com/sets/konosuba-card-list) | 156 | [`sets/Weiss-Schwarz-KonoSuba.csv`](sets/Weiss-Schwarz-KonoSuba.csv) |
| [KONOSUBA -God’s blessing on this wonderful world! Re:Edit](https://weissschwarz.tradingcarddex.com/sets/konosuba-god-s-blessing-on-this-wonderful-world-re-edit-card-list) | 3 | [`sets/Weiss-Schwarz-KONOSUBA-God-s-blessing-on-this-wonderful-world-Re-Edit.csv`](sets/Weiss-Schwarz-KONOSUBA-God-s-blessing-on-this-wonderful-world-Re-Edit.csv) |
| [KonoSuba 2](https://weissschwarz.tradingcarddex.com/sets/konosuba-2-card-list) | 133 | [`sets/Weiss-Schwarz-KonoSuba-2.csv`](sets/Weiss-Schwarz-KonoSuba-2.csv) |
| [KonoSuba The Movie: Legend of Crimson](https://weissschwarz.tradingcarddex.com/sets/konosuba-the-movie-legend-of-crimson-card-list) | 149 | [`sets/Weiss-Schwarz-KonoSuba-The-Movie-Legend-of-Crimson.csv`](sets/Weiss-Schwarz-KonoSuba-The-Movie-Legend-of-Crimson.csv) |
| [LOG HORIZON](https://weissschwarz.tradingcarddex.com/sets/log-horizon-card-list) | 133 | [`sets/Weiss-Schwarz-LOG-HORIZON.csv`](sets/Weiss-Schwarz-LOG-HORIZON.csv) |
| [LOG HORIZON Power Up Set](https://weissschwarz.tradingcarddex.com/sets/log-horizon-power-up-set-card-list) | 23 | [`sets/Weiss-Schwarz-LOG-HORIZON-Power-Up-Set.csv`](sets/Weiss-Schwarz-LOG-HORIZON-Power-Up-Set.csv) |
| [Love Live!](https://weissschwarz.tradingcarddex.com/sets/love-live-card-list) | 191 | [`sets/Weiss-Schwarz-Love-Live.csv`](sets/Weiss-Schwarz-Love-Live.csv) |
| [Love Live! DX](https://weissschwarz.tradingcarddex.com/sets/love-live-dx-card-list) | 142 | [`sets/Weiss-Schwarz-Love-Live-DX.csv`](sets/Weiss-Schwarz-Love-Live-DX.csv) |
| [Love Live! DX Vol.2](https://weissschwarz.tradingcarddex.com/sets/love-live-dx-vol-2-card-list) | 242 | [`sets/Weiss-Schwarz-Love-Live-DX-Vol-2.csv`](sets/Weiss-Schwarz-Love-Live-DX-Vol-2.csv) |
| [Love Live! School idol festival 2 MIRACLE LIVE!](https://weissschwarz.tradingcarddex.com/sets/love-live-school-idol-festival-2-miracle-live-card-list) | 291 | [`sets/Weiss-Schwarz-Love-Live-School-idol-festival-2-MIRACLE-LIVE.csv`](sets/Weiss-Schwarz-Love-Live-School-idol-festival-2-MIRACLE-LIVE.csv) |
| [Love Live! School Idol Festival Series 10th Anniversary Premium Booster](https://weissschwarz.tradingcarddex.com/sets/love-live-school-idol-festival-series-10th-anniversary-premium-booster-card-list) | 187 | [`sets/Weiss-Schwarz-Love-Live-School-Idol-Festival-Series-10th-Anniversary-Premium-Booster.csv`](sets/Weiss-Schwarz-Love-Live-School-Idol-Festival-Series-10th-Anniversary-Premium-Booster.csv) |
| [Love Live! Sunshine!!](https://weissschwarz.tradingcarddex.com/sets/love-live-sunshine-card-list) | 173 | [`sets/Weiss-Schwarz-Love-Live-Sunshine.csv`](sets/Weiss-Schwarz-Love-Live-Sunshine.csv) |
| [Love Live! Sunshine!! Extra Booster](https://weissschwarz.tradingcarddex.com/sets/love-live-sunshine-extra-booster-card-list) | 167 | [`sets/Weiss-Schwarz-Love-Live-Sunshine-Extra-Booster.csv`](sets/Weiss-Schwarz-Love-Live-Sunshine-Extra-Booster.csv) |
| [Love Live! Vol. 2](https://weissschwarz.tradingcarddex.com/sets/love-live-vol-2-card-list) | 177 | [`sets/Weiss-Schwarz-Love-Live-Vol-2.csv`](sets/Weiss-Schwarz-Love-Live-Vol-2.csv) |
| [Lycoris Recoil](https://weissschwarz.tradingcarddex.com/sets/lycoris-recoil-card-list) | 202 | [`sets/Weiss-Schwarz-Lycoris-Recoil.csv`](sets/Weiss-Schwarz-Lycoris-Recoil.csv) |
| [Lycoris Recoil Premium Booster](https://weissschwarz.tradingcarddex.com/sets/lycoris-recoil-premium-booster-card-list) | 121 | [`sets/Weiss-Schwarz-Lycoris-Recoil-Premium-Booster.csv`](sets/Weiss-Schwarz-Lycoris-Recoil-Premium-Booster.csv) |
| [MACROSS Delta Premium Booster](https://weissschwarz.tradingcarddex.com/sets/macross-delta-premium-booster-card-list) | 154 | [`sets/Weiss-Schwarz-MACROSS-Delta-Premium-Booster.csv`](sets/Weiss-Schwarz-MACROSS-Delta-Premium-Booster.csv) |
| [Magia Record: Puella Magi Madoka Magica [Side Story] (Anime)](https://weissschwarz.tradingcarddex.com/sets/magia-record-puella-magi-madoka-magica-side-story-anime-card-list) | 170 | [`sets/Weiss-Schwarz-Magia-Record-Puella-Magi-Madoka-Magica-Side-Story-Anime.csv`](sets/Weiss-Schwarz-Magia-Record-Puella-Magi-Madoka-Magica-Side-Story-Anime.csv) |
| [Magia Record: Puella Magi Madoka Magica [Side Story] (Mobile)](https://weissschwarz.tradingcarddex.com/sets/magia-record-puella-magi-madoka-magica-side-story-mobile-card-list) | 158 | [`sets/Weiss-Schwarz-Magia-Record-Puella-Magi-Madoka-Magica-Side-Story-Mobile.csv`](sets/Weiss-Schwarz-Magia-Record-Puella-Magi-Madoka-Magica-Side-Story-Mobile.csv) |
| [Makeine: Too Many Losing Heroines!](https://weissschwarz.tradingcarddex.com/sets/makeine-too-many-losing-heroines-card-list) | 6 | [`sets/Weiss-Schwarz-Makeine-Too-Many-Losing-Heroines.csv`](sets/Weiss-Schwarz-Makeine-Too-Many-Losing-Heroines.csv) |
| [Miss Kobayashi's Dragon Maid](https://weissschwarz.tradingcarddex.com/sets/miss-kobayashi-s-dragon-maid-card-list) | 220 | [`sets/Weiss-Schwarz-Miss-Kobayashis-Dragon-Maid.csv`](sets/Weiss-Schwarz-Miss-Kobayashis-Dragon-Maid.csv) |
| [Mob Psycho 100](https://weissschwarz.tradingcarddex.com/sets/mob-psycho-100-card-list) | 169 | [`sets/Weiss-Schwarz-Mob-Psycho-100.csv`](sets/Weiss-Schwarz-Mob-Psycho-100.csv) |
| [Morfonica x RAISE A SUILEN](https://weissschwarz.tradingcarddex.com/sets/morfonica-x-raise-a-suilen-card-list) | 152 | [`sets/Weiss-Schwarz-Morfonica-x-RAISE-A-SUILEN.csv`](sets/Weiss-Schwarz-Morfonica-x-RAISE-A-SUILEN.csv) |
| [Mushoku Tensei: Jobless Reincarnation](https://weissschwarz.tradingcarddex.com/sets/mushoku-tensei-jobless-reincarnation-card-list) | 188 | [`sets/Weiss-Schwarz-Mushoku-Tensei-Jobless-Reincarnation.csv`](sets/Weiss-Schwarz-Mushoku-Tensei-Jobless-Reincarnation.csv) |
| [MyGO!!!!! x Ave Mujica](https://weissschwarz.tradingcarddex.com/sets/mygo-x-ave-mujica-card-list) | 302 | [`sets/Weiss-Schwarz-MyGO-x-Ave-Mujica.csv`](sets/Weiss-Schwarz-MyGO-x-Ave-Mujica.csv) |
| [Nazarick: Tomb of the Undead](https://weissschwarz.tradingcarddex.com/sets/nazarick-tomb-of-the-undead-card-list) | 190 | [`sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead.csv`](sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead.csv) |
| [Nazarick: Tomb of the Undead Vol.2](https://weissschwarz.tradingcarddex.com/sets/nazarick-tomb-of-the-undead-vol-2-card-list) | 161 | [`sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead-Vol-2.csv`](sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead-Vol-2.csv) |
| [Nazarick: Tomb of the Undead Vol.3 Extra Booster](https://weissschwarz.tradingcarddex.com/sets/nazarick-tomb-of-the-undead-vol-3-extra-booster-card-list) | 141 | [`sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead-Vol-3-Extra-Booster.csv`](sets/Weiss-Schwarz-Nazarick-Tomb-of-the-Undead-Vol-3-Extra-Booster.csv) |
| [NISEKOI -False Love-](https://weissschwarz.tradingcarddex.com/sets/nisekoi-false-love-card-list) | 151 | [`sets/Weiss-Schwarz-NISEKOI-False-Love.csv`](sets/Weiss-Schwarz-NISEKOI-False-Love.csv) |
| [NISEKOI Extra Booster](https://weissschwarz.tradingcarddex.com/sets/nisekoi-extra-booster-card-list) | 78 | [`sets/Weiss-Schwarz-NISEKOI-Extra-Booster.csv`](sets/Weiss-Schwarz-NISEKOI-Extra-Booster.csv) |
| [NISEMONOGATARI](https://weissschwarz.tradingcarddex.com/sets/nisemonogatari-card-list) | 125 | [`sets/Weiss-Schwarz-NISEMONOGATARI.csv`](sets/Weiss-Schwarz-NISEMONOGATARI.csv) |
| [No Game No Life](https://weissschwarz.tradingcarddex.com/sets/no-game-no-life-card-list) | 165 | [`sets/Weiss-Schwarz-No-Game-No-Life.csv`](sets/Weiss-Schwarz-No-Game-No-Life.csv) |
| [Persona 3 Reload Premium Booster](https://weissschwarz.tradingcarddex.com/sets/persona-3-reload-premium-booster-card-list) | 133 | [`sets/Weiss-Schwarz-Persona-3-Reload-Premium-Booster.csv`](sets/Weiss-Schwarz-Persona-3-Reload-Premium-Booster.csv) |
| [Persona 30th Anniversary](https://weissschwarz.tradingcarddex.com/sets/persona-30th-anniversary-card-list) | 315 | [`sets/Weiss-Schwarz-Persona-30th-Anniversary.csv`](sets/Weiss-Schwarz-Persona-30th-Anniversary.csv) |
| [Persona 4 ver.E](https://weissschwarz.tradingcarddex.com/sets/persona-4-ver-e-card-list) | 163 | [`sets/Weiss-Schwarz-Persona-4-ver-E.csv`](sets/Weiss-Schwarz-Persona-4-ver-E.csv) |
| [Persona 5](https://weissschwarz.tradingcarddex.com/sets/persona-5-card-list) | 168 | [`sets/Weiss-Schwarz-Persona-5.csv`](sets/Weiss-Schwarz-Persona-5.csv) |
| [Poppin’Party x Roselia](https://weissschwarz.tradingcarddex.com/sets/poppin-party-x-roselia-card-list) | 131 | [`sets/Weiss-Schwarz-Poppin-Party-x-Roselia.csv`](sets/Weiss-Schwarz-Poppin-Party-x-Roselia.csv) |
| [Promo Cards](https://weissschwarz.tradingcarddex.com/sets/promo-cards-card-list) | 33 | [`sets/Weiss-Schwarz-Promo-Cards.csv`](sets/Weiss-Schwarz-Promo-Cards.csv) |
| [Puella Magi Madoka Magica](https://weissschwarz.tradingcarddex.com/sets/puella-magi-madoka-magica-card-list) | 154 | [`sets/Weiss-Schwarz-Puella-Magi-Madoka-Magica.csv`](sets/Weiss-Schwarz-Puella-Magi-Madoka-Magica.csv) |
| [Puella Magi Madoka Magica the Movie -Rebellion-](https://weissschwarz.tradingcarddex.com/sets/puella-magi-madoka-magica-the-movie-rebellion-card-list) | 133 | [`sets/Weiss-Schwarz-Puella-Magi-Madoka-Magica-the-Movie-Rebellion.csv`](sets/Weiss-Schwarz-Puella-Magi-Madoka-Magica-the-Movie-Rebellion.csv) |
| [Rascal Does Not Dream of a Dreaming Girl](https://weissschwarz.tradingcarddex.com/sets/rascal-does-not-dream-of-a-dreaming-girl-card-list) | 159 | [`sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-a-Dreaming-Girl.csv`](sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-a-Dreaming-Girl.csv) |
| [Rascal Does Not Dream of Bunny Girl Senpai](https://weissschwarz.tradingcarddex.com/sets/rascal-does-not-dream-of-bunny-girl-senpai-card-list) | 180 | [`sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-Bunny-Girl-Senpai.csv`](sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-Bunny-Girl-Senpai.csv) |
| [Rascal Does Not Dream of Santa Claus](https://weissschwarz.tradingcarddex.com/sets/rascal-does-not-dream-of-santa-claus-card-list) | 222 | [`sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-Santa-Claus.csv`](sets/Weiss-Schwarz-Rascal-Does-Not-Dream-of-Santa-Claus.csv) |
| [Rascal Does Not Dream Series](https://weissschwarz.tradingcarddex.com/sets/rascal-does-not-dream-series-card-list) | 218 | [`sets/Weiss-Schwarz-Rascal-Does-Not-Dream-Series.csv`](sets/Weiss-Schwarz-Rascal-Does-Not-Dream-Series.csv) |
| [Re:ZERO](https://weissschwarz.tradingcarddex.com/sets/re-zero-card-list) | 168 | [`sets/Weiss-Schwarz-Re-ZERO.csv`](sets/Weiss-Schwarz-Re-ZERO.csv) |
| [Re:ZERO -Starting Life in Another World- Vol.3](https://weissschwarz.tradingcarddex.com/sets/rezero-starting-life-in-another-world-vol-3-card-list) | 231 | [`sets/Weiss-Schwarz-Re-ZERO-Starting-Life-in-Another-World-Vol-3.csv`](sets/Weiss-Schwarz-Re-ZERO-Starting-Life-in-Another-World-Vol-3.csv) |
| [Re:ZERO Memory Snow](https://weissschwarz.tradingcarddex.com/sets/re-zero-memory-snow-card-list) | 136 | [`sets/Weiss-Schwarz-Re-ZERO-Memory-Snow.csv`](sets/Weiss-Schwarz-Re-ZERO-Memory-Snow.csv) |
| [Re:ZERO Vol.2](https://weissschwarz.tradingcarddex.com/sets/re-zero-vol-2-card-list) | 137 | [`sets/Weiss-Schwarz-Re-ZERO-Vol-2.csv`](sets/Weiss-Schwarz-Re-ZERO-Vol-2.csv) |
| [Re:ZERO: The Frozen Bond](https://weissschwarz.tradingcarddex.com/sets/re-zero-the-frozen-bond-card-list) | 111 | [`sets/Weiss-Schwarz-Re-ZERO-The-Frozen-Bond.csv`](sets/Weiss-Schwarz-Re-ZERO-The-Frozen-Bond.csv) |
| [Rent-A-Girlfriend](https://weissschwarz.tradingcarddex.com/sets/rent-a-girlfriend-card-list) | 171 | [`sets/Weiss-Schwarz-Rent-A-Girlfriend.csv`](sets/Weiss-Schwarz-Rent-A-Girlfriend.csv) |
| [Revue Starlight](https://weissschwarz.tradingcarddex.com/sets/revue-starlight-card-list) | 193 | [`sets/Weiss-Schwarz-Revue-Starlight.csv`](sets/Weiss-Schwarz-Revue-Starlight.csv) |
| [Revue Starlight -Re LIVE-](https://weissschwarz.tradingcarddex.com/sets/revue-starlight-re-live-card-list) | 161 | [`sets/Weiss-Schwarz-Revue-Starlight-Re-LIVE.csv`](sets/Weiss-Schwarz-Revue-Starlight-Re-LIVE.csv) |
| [Revue Starlight The Movie](https://weissschwarz.tradingcarddex.com/sets/revue-starlight-the-movie-card-list) | 179 | [`sets/Weiss-Schwarz-Revue-Starlight-The-Movie.csv`](sets/Weiss-Schwarz-Revue-Starlight-The-Movie.csv) |
| [Rurouni Kenshin](https://weissschwarz.tradingcarddex.com/sets/rurouni-kenshin-card-list) | 268 | [`sets/Weiss-Schwarz-Rurouni-Kenshin.csv`](sets/Weiss-Schwarz-Rurouni-Kenshin.csv) |
| [RWBY](https://weissschwarz.tradingcarddex.com/sets/rwby-card-list) | 178 | [`sets/Weiss-Schwarz-RWBY.csv`](sets/Weiss-Schwarz-RWBY.csv) |
| [RWBY Premium Booster](https://weissschwarz.tradingcarddex.com/sets/rwby-premium-booster-card-list) | 121 | [`sets/Weiss-Schwarz-RWBY-Premium-Booster.csv`](sets/Weiss-Schwarz-RWBY-Premium-Booster.csv) |
| [Saekano How to Raise a Boring Girlfriend. flat](https://weissschwarz.tradingcarddex.com/sets/saekano-how-to-raise-a-boring-girlfriend-flat-card-list) | 141 | [`sets/Weiss-Schwarz-Saekano-How-to-Raise-a-Boring-Girlfriend-flat.csv`](sets/Weiss-Schwarz-Saekano-How-to-Raise-a-Boring-Girlfriend-flat.csv) |
| [Saekano the Movie: Finale](https://weissschwarz.tradingcarddex.com/sets/saekano-the-movie-finale-card-list) | 150 | [`sets/Weiss-Schwarz-Saekano-the-Movie-Finale.csv`](sets/Weiss-Schwarz-Saekano-the-Movie-Finale.csv) |
| [Saekano: How to Raise a Boring Girlfriend](https://weissschwarz.tradingcarddex.com/sets/saekano-how-to-raise-a-boring-girlfriend-card-list) | 171 | [`sets/Weiss-Schwarz-Saekano-How-to-Raise-a-Boring-Girlfriend.csv`](sets/Weiss-Schwarz-Saekano-How-to-Raise-a-Boring-Girlfriend.csv) |
| [SAO Alternative–Gun Gale Online](https://weissschwarz.tradingcarddex.com/sets/sao-alternative-gun-gale-online-card-list) | 178 | [`sets/Weiss-Schwarz-SAO-Alternative-Gun-Gale-Online.csv`](sets/Weiss-Schwarz-SAO-Alternative-Gun-Gale-Online.csv) |
| [SAO Alternative–Gun Gale Online–2 Premium Booster](https://weissschwarz.tradingcarddex.com/sets/sao-alternative-gun-gale-online-2-premium-booster-card-list) | 143 | [`sets/Weiss-Schwarz-SAO-Alternative-Gun-Gale-Online-2-Premium-Booster.csv`](sets/Weiss-Schwarz-SAO-Alternative-Gun-Gale-Online-2-Premium-Booster.csv) |
| [Shakugan no Shana Premium Booster](https://weissschwarz.tradingcarddex.com/sets/shakugan-no-shana-premium-booster-card-list) | 132 | [`sets/Weiss-Schwarz-Shakugan-no-Shana-Premium-Booster.csv`](sets/Weiss-Schwarz-Shakugan-no-Shana-Premium-Booster.csv) |
| [SPY x FAMILY](https://weissschwarz.tradingcarddex.com/sets/spy-x-family-card-list) | 218 | [`sets/Weiss-Schwarz-SPY-x-FAMILY.csv`](sets/Weiss-Schwarz-SPY-x-FAMILY.csv) |
| [Sword Art Online](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-card-list) | 161 | [`sets/Weiss-Schwarz-Sword-Art-Online.csv`](sets/Weiss-Schwarz-Sword-Art-Online.csv) |
| [Sword Art Online -Alicization-](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-alicization-card-list) | 168 | [`sets/Weiss-Schwarz-Sword-Art-Online-Alicization.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Alicization.csv) |
| [Sword Art Online -Alicization- Vol.2](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-alicization-vol-2-card-list) | 153 | [`sets/Weiss-Schwarz-Sword-Art-Online-Alicization-Vol-2.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Alicization-Vol-2.csv) |
| [Sword Art Online Animation 10th Anniversary](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-animation-10th-anniversary-card-list) | 213 | [`sets/Weiss-Schwarz-Sword-Art-Online-Animation-10th-Anniversary.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Animation-10th-Anniversary.csv) |
| [Sword Art Online Chronicle Set](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-chronicle-set-card-list) | 155 | [`sets/Weiss-Schwarz-Sword-Art-Online-Chronicle-Set.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Chronicle-Set.csv) |
| [Sword Art Online II](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-ii-card-list) | 111 | [`sets/Weiss-Schwarz-Sword-Art-Online-II.csv`](sets/Weiss-Schwarz-Sword-Art-Online-II.csv) |
| [Sword Art Online II Vol.2](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-ii-vol-2-card-list) | 79 | [`sets/Weiss-Schwarz-Sword-Art-Online-II-Vol-2.csv`](sets/Weiss-Schwarz-Sword-Art-Online-II-Vol-2.csv) |
| [Sword Art Online Re: Edit](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-re-edit-card-list) | 150 | [`sets/Weiss-Schwarz-Sword-Art-Online-Re-Edit.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Re-Edit.csv) |
| [Sword Art Online The Movie: -Ordinal Scale-](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-the-movie-ordinal-scale-card-list) | 133 | [`sets/Weiss-Schwarz-Sword-Art-Online-The-Movie-Ordinal-Scale.csv`](sets/Weiss-Schwarz-Sword-Art-Online-The-Movie-Ordinal-Scale.csv) |
| [Sword Art Online Vol.2](https://weissschwarz.tradingcarddex.com/sets/sword-art-online-vol-2-card-list) | 108 | [`sets/Weiss-Schwarz-Sword-Art-Online-Vol-2.csv`](sets/Weiss-Schwarz-Sword-Art-Online-Vol-2.csv) |
| [That Time I Got Reincarnated as a Slime](https://weissschwarz.tradingcarddex.com/sets/that-time-i-got-reincarnated-as-a-slime-card-list) | 176 | [`sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime.csv`](sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime.csv) |
| [That Time I Got Reincarnated as a Slime Vol.2](https://weissschwarz.tradingcarddex.com/sets/that-time-i-got-reincarnated-as-a-slime-vol-2-card-list) | 140 | [`sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime-Vol-2.csv`](sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime-Vol-2.csv) |
| [That Time I Got Reincarnated as a Slime Vol.3](https://weissschwarz.tradingcarddex.com/sets/that-time-i-got-reincarnated-as-a-slime-vol-3-card-list) | 165 | [`sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime-Vol-3.csv`](sets/Weiss-Schwarz-That-Time-I-Got-Reincarnated-as-a-Slime-Vol-3.csv) |
| [The Eminence in Shadow](https://weissschwarz.tradingcarddex.com/sets/the-eminence-in-shadow-card-list) | 286 | [`sets/Weiss-Schwarz-The-Eminence-in-Shadow.csv`](sets/Weiss-Schwarz-The-Eminence-in-Shadow.csv) |
| [The Fruit of Grisaia](https://weissschwarz.tradingcarddex.com/sets/the-fruit-of-grisaia-card-list) | 189 | [`sets/Weiss-Schwarz-The-Fruit-of-Grisaia.csv`](sets/Weiss-Schwarz-The-Fruit-of-Grisaia.csv) |
| [The iDOLM@STER Cinderella Girls](https://weissschwarz.tradingcarddex.com/sets/the-idolm-ster-cinderella-girls-card-list) | 266 | [`sets/Weiss-Schwarz-The-iDOLM-STER-Cinderella-Girls.csv`](sets/Weiss-Schwarz-The-iDOLM-STER-Cinderella-Girls.csv) |
| [The Melancholy of Haruhi Suzumiya](https://weissschwarz.tradingcarddex.com/sets/the-melancholy-of-haruhi-suzumiya-card-list) | 147 | [`sets/Weiss-Schwarz-The-Melancholy-of-Haruhi-Suzumiya.csv`](sets/Weiss-Schwarz-The-Melancholy-of-Haruhi-Suzumiya.csv) |
| [The Melancholy of Haruhi Suzumiya Extra Booster](https://weissschwarz.tradingcarddex.com/sets/the-melancholy-of-haruhi-suzumiya-extra-booster-card-list) | 73 | [`sets/Weiss-Schwarz-The-Melancholy-of-Haruhi-Suzumiya-Extra-Booster.csv`](sets/Weiss-Schwarz-The-Melancholy-of-Haruhi-Suzumiya-Extra-Booster.csv) |
| [The Melancholy Of Haruhi Suzumiya Power Up Set](https://weissschwarz.tradingcarddex.com/sets/the-melancholy-of-haruhi-suzumiya-power-up-set-card-list) | 22 | [`sets/Weiss-Schwarz-The-Melancholy-Of-Haruhi-Suzumiya-Power-Up-Set.csv`](sets/Weiss-Schwarz-The-Melancholy-Of-Haruhi-Suzumiya-Power-Up-Set.csv) |
| [The Quintessential Quintuplets](https://weissschwarz.tradingcarddex.com/sets/the-quintessential-quintuplets-card-list) | 332 | [`sets/Weiss-Schwarz-The-Quintessential-Quintuplets.csv`](sets/Weiss-Schwarz-The-Quintessential-Quintuplets.csv) |
| [The Quintessential Quintuplets 2](https://weissschwarz.tradingcarddex.com/sets/the-quintessential-quintuplets-2-card-list) | 219 | [`sets/Weiss-Schwarz-The-Quintessential-Quintuplets-2.csv`](sets/Weiss-Schwarz-The-Quintessential-Quintuplets-2.csv) |
| [The Quintessential Quintuplets Movie](https://weissschwarz.tradingcarddex.com/sets/the-quintessential-quintuplets-movie-card-list) | 215 | [`sets/Weiss-Schwarz-The-Quintessential-Quintuplets-Movie.csv`](sets/Weiss-Schwarz-The-Quintessential-Quintuplets-Movie.csv) |
| [The Quintessential Quintuplets Specials Premium Booster](https://weissschwarz.tradingcarddex.com/sets/the-quintessential-quintuplets-specials-premium-booster-card-list) | 105 | [`sets/Weiss-Schwarz-The-Quintessential-Quintuplets-Specials-Premium-Booster.csv`](sets/Weiss-Schwarz-The-Quintessential-Quintuplets-Specials-Premium-Booster.csv) |
| [The Seven Deadly Sins](https://weissschwarz.tradingcarddex.com/sets/the-seven-deadly-sins-card-list) | 171 | [`sets/Weiss-Schwarz-The-Seven-Deadly-Sins.csv`](sets/Weiss-Schwarz-The-Seven-Deadly-Sins.csv) |
| [The Seven Deadly Sins: Revival of The Commandments](https://weissschwarz.tradingcarddex.com/sets/the-seven-deadly-sins-revival-of-the-commandments-card-list) | 178 | [`sets/Weiss-Schwarz-The-Seven-Deadly-Sins-Revival-of-The-Commandments.csv`](sets/Weiss-Schwarz-The-Seven-Deadly-Sins-Revival-of-The-Commandments.csv) |
| [To Loveru Darkness 2nd](https://weissschwarz.tradingcarddex.com/sets/to-loveru-darkness-2nd-card-list) | 157 | [`sets/Weiss-Schwarz-To-Loveru-Darkness-2nd.csv`](sets/Weiss-Schwarz-To-Loveru-Darkness-2nd.csv) |
| [Tokyo Revengers](https://weissschwarz.tradingcarddex.com/sets/tokyo-revengers-card-list) | 202 | [`sets/Weiss-Schwarz-Tokyo-Revengers.csv`](sets/Weiss-Schwarz-Tokyo-Revengers.csv) |
| [Trial Deck: Disgaea ~Hour of Darkness~](https://weissschwarz.tradingcarddex.com/sets/trial-deck-disgaea-hour-of-darkness-card-list) | 1 | [`sets/Weiss-Schwarz-Trial-Deck-Disgaea-Hour-of-Darkness.csv`](sets/Weiss-Schwarz-Trial-Deck-Disgaea-Hour-of-Darkness.csv) |
| [Umamusume: Pretty Derby](https://weissschwarz.tradingcarddex.com/sets/umamusume-pretty-derby-card-list) | 388 | [`sets/Weiss-Schwarz-Umamusume-Pretty-Derby.csv`](sets/Weiss-Schwarz-Umamusume-Pretty-Derby.csv) |
| [Umamusume: Pretty Derby - Beginning of a New Era](https://weissschwarz.tradingcarddex.com/sets/umamusume-pretty-derby-beginning-of-a-new-era-card-list) | 203 | [`sets/Weiss-Schwarz-Umamusume-Pretty-Derby-Beginning-of-a-New-Era.csv`](sets/Weiss-Schwarz-Umamusume-Pretty-Derby-Beginning-of-a-New-Era.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
