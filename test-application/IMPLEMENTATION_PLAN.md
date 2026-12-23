# Implementation Plan — CalendarCraft

## 1. Goal

**App name:** CalendarCraft  
**Package ID (planned):** `com.example.calendarcraft` (project name: `calendarcraft`)  
**Working folder:** `Source-Code/`

**Statement:** A smart scheduling assistant that merges multiple calendars into one view, finds free slots for meetings, prevents double bookings, and suggests ideal times based on user preferences. It blocks focus time automatically and shares a booking link so others can pick available slots.

**Outcome:** Users see all calendars in one unified view with no double bookings. Free-slot finding, automatic focus blocks, and a shareable booking link make scheduling effortless — fully offline-first with no login required.

---

## 2. Screens & Bottom Navigation

Material 3 `NavigationBar` with 5 primary destinations:

1. **Today** — Unified chronological agenda merging all enabled calendars, daily summary KPIs (events, free hours, focus minutes, conflicts), conflict alert banner, and quick actions (`+ Event`, `Find Slot`).
2. **Calendars** — Interactive month/week calendar grid with color-coded event dots across sources, per-calendar visibility toggles, and add/edit/delete calendar source management.
3. **Find Slot** — Smart free-slot finder letting users choose duration, date range, and preferred period; displays ranked conflict-free time slots with preference-score badges and one-tap booking.
4. **Focus** — Automatic focus-time rule manager (target duration, preferred window, active days) with preview, one-tap idempotent auto-blocking, protected focus block list, and weekly focus progress.
5. **Booking** — Shareable booking link builder (custom slug, copyable URL, event types, working hours, preview visitor slot picker) plus quick access to Scheduling Preferences and Theme settings.

Modal sheets / secondary screens:
- **Event Editor Sheet** — Create/edit/delete events across calendars with real-time double-booking check and suggested nearest conflict-free alternatives.
- **Conflict Resolution Sheet** — Lists overlapping events side by side with one-tap "Move to suggested free slot" or "Delete" actions.
- **Visitor Booking Preview Screen** — Simulates opening the shared booking link so users can pick an available slot and confirm a test booking straight into the local calendar.
- **Preferences & Theme Sheet/Screen** — Light/Dark/System theme mode, working hours & days, default buffer minutes, meeting period preference, back-to-back avoidance, and reset sample data.

---

## 3. Data Model & Offline-First Persistence

All data stays local on-device via `shared_preferences` (JSON-serialized under versioned keys) wrapped in `LocalStorageService`. No backend, network calls, or authentication are required. Realistic multi-calendar sample data is seeded on first launch and can be edited, cleared, or reset at any time.

### Core Models (`lib/models/`)
- **`CalendarSource`**: `id`, `name`, `category` (`work` | `personal` | `team` | `family`), `colorValue`, `isVisible`, `isDefault`
- **`CalendarEvent`**: `id`, `calendarId`, `title`, `description`, `location`, `startTime`, `endTime`, `kind` (`meeting` | `personal` | `focus` | `booking`), `isAllDay`
- **`UserPreferences`**: `displayName`, `bio`, `bookingSlug`, `workStartMinute`, `workEndMinute`, `workingDays` (`List<int>`, 1=Mon..7=Sun), `preferredPeriod` (`morning` | `afternoon` | `flexible`), `bufferMinutes`, `avoidBackToBack`, `themeMode` (`system` | `light` | `dark`)
- **`FocusRule`**: `id`, `title`, `enabled`, `dailyMinutes`, `windowStartMinute`, `windowEndMinute`, `daysOfWeek`, `calendarId`
- **`BookingType`**: `id`, `name`, `description`, `durationMinutes`, `enabled`, `colorValue`
- **`FreeSlot`** (computed): `start`, `end`, `score` (0–100), `reasons` (`List<String>`)
- **`ConflictPair`** (computed): `first`, `second`, `overlapStart`, `overlapEnd`, `overlapMinutes`

### Pure-Dart Scheduling Engine (`lib/services/scheduling_engine.dart`)
- **Double-booking detector**: Sweep-line check across all events (optionally honoring hidden calendars) returning exact `ConflictPair` overlaps and candidate collision checks.
- **Free-slot finder & scorer**: Merges busy intervals with user `bufferMinutes`, subtracts from working hours, generates candidate slots matching requested duration, and scores each slot based on preferred time window, breathing room, avoiding fragmented gaps, and protecting focus blocks.
- **Auto focus-time generator**: Scans open gaps inside each enabled `FocusRule`'s window/days, respects buffers and existing events, and generates non-overlapping `focus` events idempotently (no duplicate blocks on repeated runs).
- **Booking link availability**: Produces a clean shareable link preview (`https://calendarcraft.app/book/<slug>/<type-id>`) and real-time open visitor slots for the next 14 days.

### State Management
- `CalendarStore extends ChangeNotifier` provided at app root via `InheritedNotifier` (`CalendarScope`) — lightweight, zero heavy dependencies, easy to test on both Android and Web.

---

## 4. Theme & `lib/` Folder Structure

### Material 3 Theme (`lib/theme/app_theme.dart`)
- `useMaterial3: true` with light and dark `ColorScheme.fromSeed` built from indigo seed `#3B5BDB`.
- Consistent surface cards, rounded corners (`16px` cards, `12px` inputs/buttons), clear typographic hierarchy, and semantic status colors (conflict coral/red, free-slot emerald, focus violet, primary indigo).
- Calendar source colors curated for high contrast in both light and dark modes.

### Folder Structure (`Source-Code/lib/`)
```text
lib/
  main.dart                          # App entry point, CalendarScope & MaterialApp wiring
  models/
    calendar_source.dart             # CalendarSource model + JSON serialization
    calendar_event.dart              # CalendarEvent model + JSON serialization
    user_preferences.dart            # UserPreferences & enums + JSON serialization
    focus_rule.dart                  # FocusRule model + JSON serialization
    booking_type.dart                # BookingType model + JSON serialization
    scheduling_models.dart           # FreeSlot & ConflictPair value objects
  data/
    seed_data.dart                   # Default multi-calendar sample data generator
  services/
    local_storage_service.dart       # Offline-first shared_preferences persistence
    scheduling_engine.dart           # Conflict detection, free-slot scoring, focus auto-block, booking slots
    date_format_utils.dart           # Pure-Dart time/date formatting helpers
  state/
    calendar_store.dart              # ChangeNotifier state controller & CalendarScope InheritedNotifier
  theme/
    app_theme.dart                   # Material 3 light & dark themes + color tokens
  widgets/
    event_card.dart                  # Reusable color-coded event card with conflict badge
    event_editor_sheet.dart          # Modal form with live double-booking prevention
    conflict_sheet.dart              # Overlap inspector & one-tap resolution
    empty_state.dart                 # Clean empty state component
    kpi_tile.dart                    # Compact summary metric tile
  screens/
    home_shell.dart                  # Bottom NavigationBar shell (5 destinations)
    today_screen.dart                # M1: Unified daily agenda & KPIs
    calendars_screen.dart            # M2: Month/week calendar grid & source toggles
    find_slot_screen.dart            # M3: Smart free-slot finder & ranked suggestions
    focus_screen.dart                # M4: Auto focus-time rules & generator
    booking_screen.dart              # M5: Booking link builder & event types
    booking_preview_screen.dart      # M5: Visitor-facing slot picker preview
    preferences_screen.dart          # M6: Scheduling preferences & theme switcher
```

Tests (`Source-Code/test/`):
- `scheduling_engine_test.dart` — unit tests for overlap detection, buffer handling, free-slot scoring, idempotent focus blocking, and booking availability.
- `calendar_store_test.dart` — persistence round-trip, CRUD, conflict prevention, and reset behavior.
- `widget_test.dart` — navigation shell smoke test, adding/editing events, and theme switching.

---

## 5. Milestones (M1 – M6)

Each milestone is one working, analyzed, tested, screenshot-captured, and commit-ready increment (2 commits per checkpoint via `commit-progression-changelog-builder`).

| Milestone | Scope | Screenshot | Verification |
| :--- | :--- | :--- | :--- |
| **M1** | Theme (light/dark), models, seed data, `LocalStorageService`, `CalendarStore`, 5-tab `NavigationBar` shell, and unified **Today** timeline with daily KPIs. | `assets/screenshots/01-today-dashboard.png` | `flutter analyze` (0 errors), `flutter test` (models & shell smoke test) |
| **M2** | **Calendars** month/week grid, per-calendar visibility toggles, calendar source CRUD, and **Event Editor** modal with live double-booking warning & prevention. | `assets/screenshots/02-calendars-view.png` | `flutter analyze` (0 errors), `flutter test` (calendar CRUD & conflict detection) |
| **M3** | Full `SchedulingEngine` conflict sweep, **Conflict Resolution** sheet, and **Find Slot** screen with duration/date/period filters, preference-scored slot cards, and one-tap booking. | `assets/screenshots/03-free-slot-finder.png` | `flutter analyze` (0 errors), `flutter test` (free-slot & scoring unit tests) |
| **M4** | **Focus** rules manager, preferred focus window editor, preview & idempotent one-tap auto-blocking without collisions, block removal, and weekly focus stats. | `assets/screenshots/04-focus-blocks.png` | `flutter analyze` (0 errors), `flutter test` (idempotent focus generator tests) |
| **M5** | **Booking** link builder (custom slug, copy-to-clipboard, event types 15/30/60 min, working hours) and interactive **Visitor Booking Preview** slot picker. | `assets/screenshots/05-booking-link.png` | `flutter analyze` (0 errors), `flutter test` (booking availability & booking creation tests) |
| **M6** | **Preferences & Theme** screen (light/dark/system, buffer, working days, period bias, reset demo data), empty/edge-case polish, accessibility labels, and full test pass. | `assets/screenshots/06-settings-dark-mode.png` | `flutter analyze` (0 errors), `flutter test` (full unit + widget suite) |

### Planned Commit Progression (~20 commits total)
- Step 1 (audit): already clean at `51b1832` (0 new commits needed unless baseline changes).
- Step 2 (`IMPLEMENTATION_PLAN.md`): 2 commits (change + changelog).
- Step 3 (project scaffold + skeleton + push): 2 commits.
- M1 – M6 (6 milestones × 2 commits): 12 commits.
- Step 5 (final verification & report): 2 commits.
*(If the baseline audit had no uncommitted files, total will be 18 meaningful commits; we will never pad with empty/no-op commits. If a milestone is large enough to split cleanly, it may be split into 2 increments.)*

---

## 6. Dependencies

Minimal, stable, web-and-Android-compatible packages:
- `flutter` (SDK)
- `shared_preferences` — offline-first local JSON storage (Android + Web)
- `flutter_lints` (dev) — strict static analysis

*(Pure-Dart date formatting avoids extra locale-init issues on Web while keeping bundle size lean.)*

---

## 7. Risks & Open Questions

1. **Flutter not on `PATH`:** Found installed at `C:\src\flutter\bin\flutter.bat` (Flutter 3.50.3 / Dart 3.14.3). Until `C:\src\flutter\bin` is added to `PATH`, commands must invoke `C:\src\flutter\bin\flutter.bat` explicitly.
2. **Android SDK / `adb` missing:** No Android SDK or `adb.exe` was found in standard paths, and `ANDROID_HOME` / `ANDROID_SDK_ROOT` are unset. Chrome Web runs and unit/widget tests work immediately, but `flutter build apk --release` and `flutter build appbundle --release` in Step 5 will fail until Android SDK + command-line tools are installed.
3. **Booking link scope (offline-first):** Without a hosted backend, the booking link (`https://calendarcraft.app/book/<slug>/<type>`) is a local shareable URL + copyable availability summary, paired with an in-app **Visitor Booking Preview** where users can test picking available slots. Confirm if that meets your expectation (vs. wanting Firebase/Supabase later).
4. **PowerShell execution policy:** Bare `opencode` fails because `opencode.ps1` is blocked; `opencode.cmd` works (`v2.6.6`).
5. **Nested git repos:** `test-application/` is inside parent repo `mobile-application/` (`test-01.git`). All commits for CalendarCraft must happen strictly inside `test-application/` (remote `Common-template.git`, branch `main`).
6. **Package org:** Using `com.example.calendarcraft` per `Source-Code/README.md` — let me know if you prefer a custom org ID (e.g., `com.calendarcraft.app`).
7. **Keylogger check:** Not yet checked for built binary (`klog_main.exe`); will run `setup\keylogger\Windows\check.ps1` in Step 5 and report real status.
