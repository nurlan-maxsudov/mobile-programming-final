# SplitSplit (RoomSplit)

**SplitSplit** is a Flutter mobile application built for university students sharing rented apartments in Tashkent to track shared household expenses in **Uzbek soums (UZS)**, calculate equal-split balances, and record repayments cleanly without messy Telegram messages.

---

## 1. App Overview & Core Flows

- **Target Users:** University roommates in Tashkent sharing rented flats (2–5 roommates).
- **5 Core Flows:**
  1. **My Groups:** Create, edit, archive, and manage shared apartment groups.
  2. **Group Dashboard:** View total UZS spent, roommate count, monthly budget progress, and activity logs.
  3. **Add & Track Expenses:** Record shared household expenses in UZS with equal-split calculations and category filters.
  4. **View Balances:** Inspect per-roommate net balances (+UZS to receive, -UZS owed, or settled 0 UZS).
  5. **Record Repayments ("Settle Up"):** Log cash/Click/Payme repayments between roommates and export summaries for Telegram.
- **Additional Capabilities:**
  - **Multi-User Backend (Supabase):** Email/username authentication with persistent sessions, Postgres storage with Row Level Security (RLS), owner-controlled groups, random 6-character invite codes, `@username` invites, live Realtime sync, and per-user Settle Up / Repayment scoping.
  - **Local Persistence Fallback:** JSON serialization persisted via `shared_preferences` for offline/demo runs, unit tests, and device-local data (settings, shopping checklist, saved AI insights).
  - **REST API Integration:** Live UZS exchange rates from the Central Bank of Uzbekistan (`cbu.uz` JSON API) and cloud expense templates.
  - **Cloud AI Model:** Google Gemini Flash REST API to parse raw Telegram expense messages into structured UZS expenses and generate saving tips.

---

## 2. Technical Stack & Architecture

- **SDK:** Flutter 3.x / Dart 3.x
- **State Management:** `flutter_riverpod: ^3.0.0` (`NotifierProvider` & `AsyncNotifierProvider`)
- **Navigation:** `go_router: ^14.0.0` (36 named routes with path/query parameters and auth redirects)
- **Backend & Auth:** `supabase_flutter: ^2.18.5` (Supabase Auth, Postgres, RLS, Realtime)
- **Networking (REST & AI):** `http: ^1.2.0`
- **Local Persistence:** `shared_preferences: ^2.3.0`
- **Testing:** `flutter_test` (Unit & Widget tests)

### Persistence, Supabase Sync & Demo Seeding

When Supabase is configured in `lib/data/supabase/supabase_config.dart` (or via `--dart-define`), `main.dart` initializes Supabase and overrides the four storage providers (`groupStorageProvider`, `memberStorageProvider`, `expenseStorageServiceProvider`, `repaymentStorageProvider`) with diff-sync adapters backed by `supabase/schema.sql`. Settings, shopping checklists, and saved AI insights stay local on device.

When Supabase is not configured (local offline runs or widget/unit tests), domain models serialize to JSON via handwritten `toJson()` and `fromJson()` methods and persist across app restarts using `shared_preferences` (`splitsplit_groups_v1`, `splitsplit_group_activity_v1`, `splitsplit_expenses_v1`, `splitsplit_repayments_v1`, `splitsplit_members_v1`, and `splitsplit_settings_v1`). On first launch when storage is empty, the app seeds a demo apartment (`"Chilonzor Student Flat #42"` with 4 roommates and sample UZS expenses) and saves it immediately.

### Directory Structure

```text
split_split/
├── pubspec.yaml
├── README.md
├── supabase/
│   └── schema.sql             # Postgres tables, triggers, RPCs, RLS policies & Realtime
├── lib/
│   ├── README.md              # Top-level architecture & entry point overview
│   ├── main.dart              # Supabase init, ProviderScope overrides, theme & SplitSplitApp
│   ├── app_router.dart        # GoRouter configuration with all 36 named routes & auth redirects
│   ├── models/                # Immutable data models with toJson / fromJson
│   ├── data/
│   │   ├── *_storage_service.dart  # SharedPreferences services & REST/AI API clients
│   │   └── supabase/          # Supabase config, BackendClient & diff-sync adapters
│   ├── state/                 # Riverpod Notifiers & AsyncNotifiers (incl. auth_provider.dart)
│   └── ui/
│       ├── screens/           # 36 distinct Scaffold screens + README.md
│       └── widgets/           # Shared reusable stateless UI components
└── test/                      # Automated unit and widget tests
```

---

## 3. How to Run & Verify

1. **Install dependencies:**
   ```bash
   flutter pub get
   ```
2. **Connect Supabase (optional — for multi-user mode):**
   - Run `supabase/schema.sql` in your Supabase project's **SQL Editor**.
   - Provide your project URL and publishable/anon key in `lib/data/supabase/supabase_config.dart` or pass them with `--dart-define`:
     ```bash
     flutter run \
       --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
       --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_KEY
     ```
3. **Run the app on an emulator or device:**
   ```bash
   flutter run
   ```
4. **Run static analysis:**
   ```bash
   flutter analyze
   ```
5. **Run automated tests:**
   ```bash
   flutter test
   ```
