# lib/data/

## 1. Responsibility

This folder is the app's only connection to the outside world: the Supabase
backend client and storage adapters, the REST API clients (Central Bank of
Uzbekistan rates, cloud expense templates, Google Gemini), and the services that
save data on the phone with `shared_preferences`. It contains no UI and no
Riverpod state.

## 2. Files in this Directory

- `group_storage_service.dart` - **storage service** (Member 1). `GroupStorageService`
  saves and loads apartment groups and activity logs under
  `splitsplit_groups_v1` and `splitsplit_group_activity_v1`, with a
  `seedDemoOnStartup` flag overridden by the Supabase adapter.
- `expense_storage_service.dart` - **storage service** (Member 2). `ExpenseStorageService`
  saves and loads expenses as one JSON list under the key `splitsplit_expenses_v1`.
- `currency_api_service.dart` - **REST API service** (Member 4). `CurrencyApiService`
  fetches live UZS rates with `http.get` from `https://cbu.uz/uz/arkhiv-kursov-valyut/json/`
  (keeps USD, EUR, RUB, KZT) and expense templates from `api/templates.json` in our
  GitHub repo. Turns network problems into a readable `CurrencyApiException`.
- `member_storage_service.dart` - **storage service** (Member 4). `MemberStorageService`
  saves and loads all roommates as one JSON list under the key `splitsplit_members_v1`.
- `repayment_storage_service.dart` - **storage service** (Member 3). `RepaymentStorageService`
  saves and loads recorded repayments under the key `splitsplit_repayments_v1`.
- `gemini_ai_service.dart` - **Cloud AI service + storage** (Member 5). `GeminiAiService`
  sends prompts to Gemini's `generateContent` endpoint with `http.post`
  (Telegram message parser and budget advisor). `AiLocalStorage` saves settings,
  the shopping checklist and AI insights, and `clearDemoData()` powers "Reset Demo Data".
- `supabase/` - **Supabase backend layer**:
  - `supabase_config.dart` - holds `SUPABASE_URL` and `SUPABASE_ANON_KEY` (read
    from `--dart-define` or local `defaultValue`) and `isConfigured`.
  - `backend_client.dart` - defines `BackendClient`, `AppUser`,
    `memberIdForUser()`, and `SupabaseBackendClient` for Auth/session restore,
    group creation with owner + invite code, RPC calls (`join_group_by_code`,
    `add_member_by_username`, `is_username_taken`), Postgres row mapping,
    append-only/diff-based syncing, and Realtime subscriptions.
  - `supabase_storage_adapters.dart` - `SupabaseGroupStorage`,
    `SupabaseMemberStorage`, `SupabaseExpenseStorage`, and
    `SupabaseRepaymentStorage`, which subclass the local storage services and
    track known IDs for diff-based sync without touching teammates' services.

## 3. Main Logic / Flow

**REST / AI calls:** a Notifier in `lib/state/` calls a service method ->
the service sends `http.get` / `http.post` with a timeout -> checks the status
code -> `jsonDecode` -> model `fromJson` -> returns typed objects. On no internet,
a timeout, a bad status code or invalid JSON it throws an exception with a short
message. The Notifier stores the result as `AsyncValue`, and the screen shows
Loading, Error + Retry, or Empty through `AsyncStateView`.

**Local storage:** `SharedPreferences.getInstance()` -> read one JSON string by its key ->
`jsonDecode` -> model `fromJson`. Saving does the reverse with `toJson` ->
`jsonEncode` -> `setString`. `null` means nothing was saved yet (first launch),
so the Notifier saves the demo data. Damaged JSON throws `FormatException`, so the
app keeps the demo data instead of crashing. All keys start with `splitsplit_`.

**Supabase sync:** when Supabase is configured, `main.dart` overrides the four
local storage providers with the adapters in `supabase/`. Each adapter tracks
the IDs from its last fetch and passes them to `BackendClient.sync*` so deletes
only remove known IDs and concurrent changes by other roommates are not
overwritten. Append-only tables (`group_activity_logs` and `repayments`) insert
only new rows (`ignoreDuplicates: true`) to satisfy Row Level Security policies.
Membership actions (`join_group_by_code`, `add_member_by_username`) call Postgres
RPCs, and Realtime events notify `AuthNotifier` to refresh providers.

## 4. Dependencies (Uses / Used By)

- **Uses:** `lib/models/` (`Group`, `ActivityLogItem`, `Expense`, `Roommate`,
  `CurrencyRate`, `ExpenseTemplate`, `Repayment`, AI models) and the packages
  `http`, `shared_preferences`, and `supabase_flutter`.
- **Used by:** `lib/state/` (`auth_provider.dart`, `group_provider.dart`,
  `expense_provider.dart`, `balance_provider.dart`, `member_api_provider.dart`,
  `ai_settings_provider.dart`), `lib/main.dart` (Supabase initialization), and
  `test/` (`group_test.dart`, `expense_test.dart`, `balance_test.dart`,
  `member_api_test.dart`, `supabase_backend_test.dart`).
  Screens in `lib/ui/` never call these services directly.
