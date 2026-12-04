<a href="https://play.google.com/store/apps/details?id=com.searchwars.app"><img src="assets/readme/banner.png" alt="SearchWars. Which gets more Google searches? 3,000+ questions, 11 categories, global leaderboard. Free on Google Play." width="100%"></a>

[![Check](https://github.com/ShazMoghaddam/searchwars/actions/workflows/check.yml/badge.svg)](https://github.com/ShazMoghaddam/searchwars/actions/workflows/check.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-2ecc71)](LICENSE)
[![Google Play](https://img.shields.io/badge/Google_Play-free-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.searchwars.app)
[![Flutter](https://img.shields.io/badge/Flutter-3-02569B?logo=flutter&logoColor=white)](https://flutter.dev)

# SearchWars

Which gets more Google searches? You see two things, such as pizza and sushi, and guess which one people search for more each month. Get it right and keep going; get it wrong and you lose a heart. It's simple to learn and hard to master.

<a href="https://play.google.com/store/apps/details?id=com.searchwars.app"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"></a>

## Features

- **3,187 questions** across 11 categories, or Shuffle for a random mix
- **3 lives** per game: one wrong answer costs a heart
- **Daily Challenge:** 10 new questions every day, with its own streak
- **2-player mode** to play with a friend on one phone
- **Global leaderboard**, all-time and weekly
- **Streaks and milestones**, plus best scores and stats per category
- **Share your score** with a friend

| Category | Questions |
| --- | --- |
| Sports (F1, football, basketball, tennis, boxing and MMA) | 937 |
| Celebrity | 260 |
| TV, film and music | 250 |
| Tech | 240 |
| Automotive | 225 |
| Gaming | 225 |
| Geography | 225 |
| History | 225 |
| Food and drink | 200 |
| Politics | 200 |
| Science and nature | 200 |
| **Total** | **3,187** |

## How it's built

[Flutter](https://flutter.dev) 3 (Dart). Best scores are saved on the device with `shared_preferences`. The leaderboard uses the Firebase Realtime Database through its REST API, so there's no Firebase SDK in the app.

```
lib/
├── main.dart              App start, loads the question set
├── constants.dart         Feature switches and settings
├── firebase_config.dart   Leaderboard database address
├── theme.dart             Colours and category colours
├── data/                  Question set loader and filters
├── models/                Game items, pairs and categories
├── services/              Scores, leaderboard, daily challenge, sound, sharing
├── screens/               Home, game, game over, leaderboard, stats, daily challenge
└── widgets/               Shared pieces: backgrounds, icons, streak banner
assets/data/dataset.json   All 3,187 question pairs
firebase_rules.json        Security rules for the leaderboard database
docs/, store/              Setup and distribution guides, Play Store listing and images
```

### Adding questions

Edit `assets/data/dataset.json`. Each entry is one pair:

```json
{
  "id": "unique_id",
  "category": "sports",
  "subcategory": "football",
  "subgroup": "players_current",
  "itemA": { "name": "Lionel Messi", "searchVolume": 18000000 },
  "itemB": { "name": "Cristiano Ronaldo", "searchVolume": 20000000 }
}
```

`searchVolume` is the average number of Google searches per month.

## Run it locally

You'll need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.x).

```bash
git clone https://github.com/ShazMoghaddam/searchwars.git
cd searchwars
flutter pub get
flutter run
```

**Release build for Google Play:**

```bash
./bump_version.sh
flutter build appbundle --release
# Output: build/app/outputs/bundle/release/app-release.aab
```

This needs your signing key in `android/key.properties`, which git ignores. There's more detail in [docs/setup.md](docs/setup.md) and [docs/distribution.md](docs/distribution.md).

**Leaderboard rules:** `firebase_rules.json` doesn't deploy itself. After changing it, paste it into **Firebase console → Realtime Database → Rules** and publish.

## Privacy

The only thing that leaves the device is a leaderboard entry: the name the player chooses, their score, category and country. There are no accounts, ads or analytics. See the [privacy policy](searchwars-privacy.html).

## Licence

[MIT](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for what's changed.

---

Created by **Shaz Moghaddam** · London\
[Website](https://shazmoghaddam.github.io/) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/)
