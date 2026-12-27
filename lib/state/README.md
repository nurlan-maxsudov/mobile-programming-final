# lib/state/

## 1. Responsibility

This folder holds all Riverpod 3 state and business logic of SplitSplit: the
Notifiers that own each module's data, the pure calculation functions (equal
split, balances, debts, currency conversion) and the async states of the REST
API and AI calls. Screens only watch these providers and call their methods;
no calculation lives in a widget.

## 2. Files in this Directory

- `auth_provider.dart` - **auth & sync provider**. `AuthNotifier` / `authProvider`
  tracks the signed-in `AppUser`, restores persisted Supabase sessions, listens
  to `authStateChanges()` and Realtime updates (debounced refresh of all domain
  providers), and exposes `signIn`, `signUp`, `signOut`, `createGroup`,
  `joinGroupByCode`, and `addMemberByUsername`. `buildSupabaseOverrides()` builds
  the `ProviderScope` overrides that swap in Supabase storage adapters when
  `backendClientProvider` is set.
- `group_provider.dart` - **provider**. `GroupNotifier` keeps a
  `GroupState` (groups, activity log, search text): create, edit, archive,
  restore, delete and search groups, saved through `GroupStorageService`.
- `expense_provider.dart` - **provider**. `ExpenseNotifier` adds,
  edits and deletes expenses, filters them by group and category and sums a
  group's spending, saved through `ExpenseStorageService`.
- `balance_provider.dart` - **provider + split math**. Pure functions
  `allocateEqualShares`, `calculateBalances`, `calculatePairwiseDebts` and
  `debtBetween`; `BalanceNotifier` holds the recorded repayments, rejects a
  repayment larger than the real debt, and saves through `RepaymentStorageService`.
- `member_api_provider.dart` - **providers**. `MemberNotifier` for
  roommate add / edit / remove (saved through `MemberStorageService`),
  `CurrencyRatesNotifier` and `ExpenseTemplatesNotifier` (AsyncNotifiers for the
  REST API), plus helpers `convertToUzs`, `convertFromUzs` and `expenseFromTemplate`.
- `ai_settings_provider.dart` - **providers**. `AiParserNotifier` and
  `AiAdvisorNotifier` (Gemini calls), `AiInsightsNotifier`, `ChecklistNotifier`,
  `AppSettingsNotifier` and `SplitGuideNotifier`, all persisted through
  `AiLocalStorage` where needed.

## 3. Main Logic / Flow

**Local data (Notifier):** `build()` returns the starting list (demo data or
empty) and starts loading saved data from a storage service: JSON in
`shared_preferences`, or Supabase tables when the user is logged in. When loading
finishes, `state` is replaced and every watching screen rebuilds. Each user
action (add, edit, delete) sets a new immutable `state` and saves the whole
list again, so data survives an app restart.

**Network data (AsyncNotifier):** `build()` calls the REST or Gemini service and
Riverpod wraps the result in `AsyncValue`: loading, error or data. Screens show
these with `AsyncStateView` (REST screens) or the AI state widgets. The Retry
button calls `ref.invalidate(...)`, which runs `build()` again; the Telegram
parser and Budget Advisor retry by sending the same request again.

**Offline safety:** if `BalanceNotifier` cannot load (for example
no internet), it does not save over the stored repayments. Before the next
save it loads again; only when that works is the full list saved. Damaged
saved data (`FormatException`) is never overwritten.

**Balances:** balances and debts are never stored. Screens combine
expenses, roommates and `balanceProvider`'s repayments, then call
`calculateBalances` / `calculatePairwiseDebts`. Example: 200,000 UZS shared by
4 roommates gives each a 50,000 UZS share, so the payer is +150,000 UZS and the
others are -50,000 UZS. A 50,000 UZS repayment then brings that debt to 0.

**Services as providers:** every storage or API service is exposed through a
plain `Provider` (`groupStorageProvider`, `expenseStorageServiceProvider`,
`repaymentStorageProvider`, `memberStorageProvider`,
`currencyApiServiceProvider`, ...), so `main.dart` can override the four storage
providers with Supabase adapters when configured and tests can override them
with fakes. When Supabase Realtime emits a table change, `authProvider`
invalidates the four domain providers so watching screens reload fresh data.

## 4. Dependencies (Uses / Used By)

- **Uses:** `lib/models/` (data classes), `lib/data/` (storage, REST and Gemini
  services, Supabase adapters in `lib/data/supabase/`) and the package
  `flutter_riverpod`.
- **Used by:** `lib/app_router.dart` and `lib/ui/screens/` (they `ref.watch`
  providers and call Notifier methods) and `test/` (unit tests of the Notifiers
  and the balance math).
