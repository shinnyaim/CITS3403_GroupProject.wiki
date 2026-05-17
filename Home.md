Welcome to the CITS3403_GroupProject wiki!

# CITS3403 Group Project — Rubric Checklist

## 1. CONTENT — All requested features implemented

- ✅ Client-server architecture (Flask backend + JS frontend)
- ✅ Users can login and logout (Flask-Login)
- ✅ User data persisted between sessions (game sessions saved in DB, resume functionality)
- ✅ Users can view other users' data (leaderboard shows all players)
- ✅ Application provides entertainment value (game concept is engaging and thematic)
- ✅ Multiple game features: timer, event cards, morale/progress tracking, scoring, grading
- ✅ Profile page with avatar selection and personal stats
- ✅ Game log with resume capability for in-progress sessions
- ✅ Session management (start, update, end, resume)

---

## 2. DESIGN — Engaging, effective, intuitive

- ✅ Cohesive retro pixel-art theme across all pages (Press Start 2P font, yellow/black palette)
- ✅ Custom pixel-art background image and animated cloud canvas
- ✅ Clear navigation flow (index menu → setup → loading → game → outcome)
- ✅ Visual feedback: animated progress bars, blinking timer, pulsing buttons
- ✅ Loading screen with progressive teammate card reveals
- ✅ Outcome page with grade, emoji, and descriptive feedback
- ✅ How To Play page explaining game mechanics clearly
- ⚠️ Game round page could be overwhelming — three-column layout may confuse on first visit
- ⚠️ No onboarding tooltip or first-time-user guidance during gameplay

---

## 3. HTML — Valid code, wide range of elements, Jinja templates

- ✅ Template inheritance: all pages extend `base.html` with `{% extends %}` and `{% block %}`
- ✅ Three block types used: `content`, `extra_css`, `extra_js`
- ✅ Jinja conditionals: `{% if current_user.is_authenticated %}`, `{% if request.endpoint %}`
- ✅ Jinja variables: `{{ url_for() }}`, `{{ current_user.username }}`
- ✅ Flash messages: `{% with messages = get_flashed_messages() %}`
- ✅ Wide range of elements: forms, tables, modals, progress bars, nav, canvas, images, buttons, inputs
- ✅ Semantic use of `<nav>`, `<main>`, `<h1>`–`<h6>`, `<table>`, `<form>`
- ✅ ARIA attributes on progress bars (`role="progressbar"`, `aria-valuenow`, etc.)
- ✅ Bootstrap modals used correctly (instructions, game log, avatar selection)
- ❌ **FIX**: `base.html` viewport meta tag syntax error — comma outside `content` attribute: should be `content="width=device-width, initial-scale=1.0"`
- ❌ **FIX**: `base.html` loads Bootstrap CSS twice (v4.6.2 and v4.4.1) — remove one
- ❌ **FIX**: `auth.html` signup form has duplicate `<input type="hidden" name="action" value="signup"/>`
- ❌ **FIX**: `profile.html` has unclosed `<div>` tags — modal nesting is broken
- ❌ **FIX**: `How_to_play.html` has stray backtick character: `<div class="mt-4">`` `
- ⚠️ Consider running HTML through W3C validator — the lectures mentioned this as expected practice
- ⚠️ Some pages use inline `onclick` handlers (e.g., `onclick="window.location.href='...'"`) — prefer `addEventListener` for cleaner separation of concerns

---

## 4. CSS — Valid code, wide range of selectors/classes, responsive

- ✅ CSS custom properties used extensively (`--color-primary`, `--accent`, `--bg-dark`, etc.)
- ✅ Wide range of selectors: class, ID, pseudo-classes (`:hover`, `:focus`), descendant, child
- ✅ Animations: `@keyframes` used for pulsing, blinking, fading, sliding effects across multiple pages
- ✅ Transitions on hover/focus states throughout
- ✅ Flexbox and grid layouts used (`display: flex`, `grid-template-columns: repeat(auto-fit, ...)`)
- ✅ Consistent theming across all 10+ CSS files
- ✅ `base.css` has media queries at 1024px, 768px, 480px for navbar
- ✅ `leaderboard.css` has 900px breakpoint
- ✅ `loading.css` has 900px breakpoint with card stacking
- ✅ `outcome.css` has 900px breakpoint with column stacking
- ❌ **FIX**: `gameRound.css` has NO media queries — the most important page is not responsive. The three-column layout (20% / flex / 20%) will break on mobile. Add breakpoints to stack teammates, game area, and event log vertically
- ⚠️ Several CSS files override global `body` styles (e.g., `How_to_play.css` sets `body { padding }`, `outcome.css` sets `body { overflow: hidden }`) — scope these to page-specific wrapper classes instead
- ⚠️ Consider validating CSS through W3C CSS validator as mentioned in lectures

---

## 5. JAVASCRIPT — Valid code, validation, DOM manipulation, AJAX

- ✅ DOM manipulation: `document.getElementById`, `document.querySelector`, `createElement`, `classList.toggle`, `textContent`, `innerHTML`
- ✅ AJAX/fetch: multiple `fetch()` calls to API endpoints with `GET` and `POST`, JSON parsing
- ✅ Event handling: `addEventListener` for DOMContentLoaded, click, input, keydown, submit
- ✅ Keyboard navigation on index page (ArrowUp/Down/Enter)
- ✅ Timer system with `setInterval`/`clearInterval` in game round
- ✅ Session state management via `sessionStorage` (morale, progress, currentDay, teammates, etc.)
- ✅ Dynamic UI updates: progress bars, day counter, event card rendering, event log
- ✅ Canvas animation (clouds.js) with requestAnimationFrame
- ✅ jQuery used for Bootstrap modals (`$('#modal').modal('show')`)
- ✅ Async/await pattern used in fetch calls
- ❌ **FIX**: No client-side form validation on auth forms — add checks for empty fields, email format, password length before submission (lectures covered this as an important use of JS events)
- ❌ **FIX**: `grp-project-name.js` doesn't validate empty group name input before proceeding
- ⚠️ `functions.py` contains `checkCreds(storedPW, inputPw)` which does plaintext comparison — not used in routes but could confuse a marker. Remove or update to use hash checking
- ⚠️ No error handling on some fetch calls (e.g., `loading.js` doesn't handle failed teammate fetch)

---

## 6. FLASK CODE — Organised, commented, non-trivial logic

- ✅ Blueprint architecture: `auth` and `main` blueprints for route separation
- ✅ Application factory pattern: `create_app()` in `__init__.py`
- ✅ Non-trivial server logic: score calculation, rank determination, grade conversion, leaderboard sorting, random teammate/event selection with filtering
- ✅ Multiple API endpoints serving JSON for client-side rendering
- ✅ Session management: start, update, end, resume with full state persistence
- ✅ Profile API computing aggregated stats across all completed games
- ✅ Configuration class with environment variables for secret key
- ✅ Testing configuration with in-memory database
- ❌ **FIX**: Auth forms use raw `request.form.get()` instead of WTForms `validate_on_submit()` — the lectures explicitly taught the three-step WTForms pattern (forms.py class → Jinja template with `form.hidden_tag()` → `validate_on_submit()` in route) and this is expected
- ⚠️ No server-side validation on form inputs (username length, email format, password strength)
- ⚠️ Some routes lack error handling (e.g., `update_session` doesn't check if session exists before modifying)

---

## 7. DATA MODELS — Well-considered schema, authentication, migrations

- ✅ Well-structured models: `User`, `GameSession`, `Teammate`, `EventCard`, `PlayerProfile`
- ✅ Proper relationships: `User` → `GameSession` (one-to-many), `Teammate` → `EventCard` (one-to-many), `User` → `PlayerProfile` (one-to-one)
- ✅ `UserMixin` from Flask-Login integrated into `User` model
- ✅ `user_loader` callback defined for Flask-Login
- ✅ Appropriate column types: Integer, String, Float, Text, DateTime
- ✅ Primary keys and foreign keys correctly defined
- ✅ `Flask-Migrate` listed in `requirements.txt`
- ✅ Seed file (`seed.py`) populates teammates and event cards
- ❌ **FIX**: No evidence of actual migration files — the slides state explicitly: "To get the highest marks you will need to perform at least two database migrations." Run `flask db init`, then make schema changes and run `flask db migrate` + `flask db upgrade` at least twice
- ⚠️ `GameSession.morale` defaults to 100 in the model but game starts at 70 in JS — inconsistency

---

## 8. TESTING — 5+ unit tests, 5+ Selenium tests

- ✅ 10 unit tests exist in `test.py`
- ✅ `setUp` and `tearDown` create/destroy test database correctly
- ✅ Uses `TestConfig` with in-memory SQLite database
- ✅ Test data seeded in `_seed_data()` helper
- ❌ **FIX**: All unit tests are trivial — they only test standalone utility functions (`passwordsMatch`, `isValidEmail`, `checkCreds`, `canAccessSession`, `updateProgress`). The lecturer explicitly warned: "We will this year be giving marks for the relevance of the tests... please write some tests, think about what tests would be useful for your application." Add tests that:
  - Test Flask routes via `self.client.get()` and `self.client.post()` (e.g., login, signup, API endpoints)
  - Test game session creation and state updates
  - Test leaderboard data ordering
  - Test score calculation and grade conversion
  - Test edge cases (morale hitting 0, progress capping at 100)
  - Test authentication required routes return 401/redirect
- ✅ 5 Selenium tests exist in `test_system.py`
- ✅ Server starts in a separate daemon thread in `setUpClass` (as lectures required)
- ✅ WebDriver setUp/tearDown creates and quits Chrome driver per test
- ✅ Test 1: Invalid login shows error message — uses `WebDriverWait` + checks error text
- ✅ Test 2: Leaderboard has player rows — waits for rows, checks username text exists
- ✅ Test 3: Mobile responsiveness — resizes to 375×667, checks elements visible, checks no horizontal scroll
- ✅ Test 4: Login then view dashboard — enters valid credentials, waits for redirect, checks start button
- ✅ Test 5: Signup creates account — switches to signup tab, fills form with unique timestamped email, verifies redirect to `/profile`
- ✅ Uses `WebDriverWait` and `expected_conditions` for robust element waits (not `time.sleep`)
- ✅ Tests seed a real user in `setUpClass` for login test (good practice)
- ❌ **FIX**: `setUpClass` is defined TWICE — once at line 22 and again at line 97. The second definition overrides the first. Python only keeps the last definition of a method. This means the first `setUpClass` (which just starts the server) is never used. This likely works by accident since the second one also starts the server, but it's a code quality issue — merge them into one
- ⚠️ Test 2 (`test_leaderboard_has_players`) will fail on a fresh/empty database with no ended game sessions — the test assumes data exists. Consider seeding a completed game session in `setUpClass`, or handle the empty-state case
- ⚠️ `_login()` helper in `test.py` (unit tests) POSTs to `/auth/login` but your actual route is `/auth` — this helper would fail if used

---

## 9. SECURITY — Passwords, CSRF, environment variables

- ✅ Passwords stored as salted hashes using Werkzeug's `generate_password_hash` / `check_password_hash`
- ✅ `SECRET_KEY` loaded from environment variable via `os.getenv('SECRET_KEY')` and `python-dotenv`
- ✅ SQLAlchemy used for all database queries (protects against SQL injection as noted in lectures)
- ✅ Flask-Login used for session management with `@login_required` decorator
- ✅ Jinja auto-escapes template variables (XSS protection as noted in lectures)
- ❌ **CRITICAL FIX**: No CSRF tokens on any forms — `auth.html` login and signup forms have plain `<form method="POST">` without `{{ form.hidden_tag() }}` or any CSRF token. The lectures and slides are explicit: "please make sure you do have those in every form that you're creating." This is the single biggest security gap. Fix by either:
  - (Recommended) Creating WTForms classes and using `form.hidden_tag()` in templates
  - (Minimum) Adding `CSRFProtect(app)` from Flask-WTF and inserting `{{ csrf_token() }}` in forms
- ❌ **FIX**: API endpoints `/api/session/update` and `/api/session/end` lack authentication — anyone can POST with a guessed session ID. Add `@login_required` and verify `session.user_id == current_user.id`
- ❌ **FIX**: `/api/random-teammates` and `/api/random-event` are publicly accessible with no auth check
- ⚠️ `config.py` uses `os.getenv('SECRET_KEY')` without a fallback — if the env var is missing, `SECRET_KEY` will be `None`, which could cause security issues. Consider adding a check or fallback
- ⚠️ No password strength requirements enforced on signup

---

## 10. README — Description, members, launch instructions, test instructions

- ✅ Team member table with UWA IDs, names, GitHub usernames
- ✅ Unit test run instructions provided
- ✅ Selenium test run instructions provided
- ❌ **FIX**: Application description is placeholder text ("Description of app's purpose, explain design and use") — replace with actual description of the Group Project Simulator
- ❌ **FIX**: Launch instructions are placeholder ("...") — add actual steps (create venv, install requirements, set SECRET_KEY, flask db upgrade, python seed.py, flask run)
- ⚠️ App name at top is placeholder ("Name of App")

---

## PRIORITY FIX ORDER

1. **CSRF tokens** — Add to all forms. Biggest single mark impact (Security + Flask Code categories)
2. **Database migrations** — Run at least 2 migrations and commit the migration files
3. **Unit tests** — Replace/supplement trivial tests with route tests and game logic tests
4. **Game round responsiveness** — Add media queries to `gameRound.css`
5. **Auth on API routes** — Add `@login_required` and ownership checks to unprotected endpoints
6. **README** — Replace all placeholder text with actual content
7. **Client-side form validation** — Add JS validation to auth and group name forms
8. **HTML fixes** — Fix meta tag, duplicate Bootstrap, stray backtick, unclosed divs
9. **Selenium fix** — Merge duplicate `setUpClass` methods; seed leaderboard data for test 2
10. **Fix `_login()` test helper** — Route is `/auth` not `/auth/login`


# *** IMPORTANT ***
- Dont upload actual db to github, use SEED file
- Dont upload ignition key to github??? (keep in local environment) 

# MEETING 1 - 13/3/26

- Discussed potential project ideas
- Choice-based game OR Board game (Jo)
- Uni life sim (Nafis)
- Study planner (Shin)
- Notes application (Shin)
- Gym tracker (Nafis)

- Next meeting will have more detailed ideas.


# MEETING 2 - 16/3/26

- Discussed each idea in detail
- Choose the choice-based game to continue with

- Next to do:
  - User stories (10)
    - Split amongst ourselves
  - List of main pages
  - Which CSS framework to use


# MEETING 3 - 23/3/26
- Discussed UI
- Identify concerns with the plan 

Next to do:
- Consult with the lab facilitator 
- multiplayer 
- event cards database

# MEETING 4 - 30/3/26
- Discussed the skeleton of pages 
- Delegated which pages will be done by who
- Set a deadline for the end of the study break to complete the structure of the pages

# MEETING 5 - 8/4/26
- Discussed current progress
- Creating issues on github
- Created branches based on features we are working on

# MEETING 6 - 15/4/26
- Discussed how to do backend (Flask)
- Discussed the event cards and character cards

# MEETING 7 - 4/5/26
- Discussed what we have done so far
 - Html for gameplay 
 - Folder structure 

Need to next:
- Finish html for gameplay and leaderboard (Jo)
- Finish folder structure (Shin)
- Work out the logic for backend (Gameplay and leaderboard) (Nafis)

# MEETING 8 - 8/5/26
- Discussed what we have done so far 
 - Backend for gameround 
 - file structure after merging (class names)

NEXT TO DO:
- Leaderboard html and backend 
- User profile (saving username, email to db, gamelog with scores, save passwords??)
- Html pages resizing & adjusting elements
- Backend for gameround (home button, play button, random teammates again)
- Class names fix

# MEETING 9 13/5/26
- Discussed gameplay implemented so far, the leaderboard frontend.
- Debugged merging the authentication branch to main

NEXT TODO:
- Leaderboard backend 
- Game session saves and score save
- Jinja templates for the menu bar on pages
- 