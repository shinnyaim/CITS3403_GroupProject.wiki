Welcome to the CITS3403_GroupProject wiki!

# Group Project Simulator — TODO Checklist

---

## 🔴 CRITICAL — Backend (Course Requirements)

- [ ] **Authentication (Sign-up / Login)**
  Add a `User` model with hashed passwords (werkzeug), Flask-Login for session management, login/register routes with Flask-WTF forms. The "Sign Up / Log in" menu item currently goes nowhere.

- [ ] **CSRF Protection**
  Add a `SECRET_KEY` to your config and use `form.hidden_tag()` in every form (starting with the group name form). Course explicitly teaches this.

- [ ] **Jinja Template Inheritance (`base.html`)**
  Create a `base.html` with shared `<head>`, CDN links, nav, and footer using `{% block %}` / `{% extends %}`. Have all pages extend it instead of duplicating boilerplate.

- [ ] **Save Game State to Database**
  Create a `GameSession` model (`user_id`, `morale`, `progress`, `days_left`, `seen_card_ids`, `teammates`, `group_name`). Replace `sessionStorage` with DB reads/writes so players can resume after closing the browser, as the spec requires.

- [ ] **Store Completed Runs in Database**
  On game end, save a `GameResult` row (`user_id`, `final_progress`, `final_morale`, `days_taken`, `grade`, `group_name`, `end_reason`) so the leaderboard and profile history have data to pull from.

- [ ] **Protect Game Routes (`@login_required`)**
  The game, loading, and outcome pages should only be accessible to logged-in users.

---

## 🟡 REQUIRED FEATURES — Not Yet Implemented

- [ ] **Leaderboard Page**
  Spec says: ranked players, sortable by progress → time → morale. Needs a route, a database query, and a template. The "LEADERBOARD" button on the outcome page currently does nothing.

- [ ] **User Profile Page**
  Should show username, avatar (optional), and a history of previous game runs with grades.

- [ ] **Game Log / Resume**
  The modal on the home page says "No previous games found" and is hardcoded. Hook it up to the database to list the user's saved/completed games.

---

## 🟠 BUG FIXES — Spec Mismatches

- [ ] **Fix Outcome Grading Thresholds**
  Spec requires *both* progress AND morale checks (e.g. HD = progress ≥ 90 AND morale ≥ 60). Currently `outcome.js` only checks progress and ignores morale for grading.

- [ ] **Fix Teammate Count**
  The How to Play page says "2 are randomly assigned" but the loading screen and game round assign 3 teammates. Pick one and be consistent.

- [ ] **Add Error Handling to `fetchEventCard()`**
  No try/catch around the fetch calls in `gameround.js`. If the server errors or runs out of cards, the game silently breaks.

---

## 🔵 CODE QUALITY — HTML/CSS Cleanup

- [ ] **Fix `How_to_play.html` Structure**
  Missing the `<html>` opening tag, and `<body>` is never properly closed. Should have valid document structure.

- [ ] **Consistent Static File Paths**
  `index.html` uses `../static/` while other pages use `/static/`. Stick with `/static/` everywhere since that's what Flask serves.

- [ ] **Remove Hardcoded Placeholder in `gameRound.html`**
  The event card still has "The Unsolicited Rewrite" hardcoded. JS overwrites it on load, but it flashes briefly before the real card loads.

---

## 🟢 NICE TO HAVE — Polish

- [ ] **Timer Blinking Effect**
  CSS comment says "REMEMBER TO ADD A BLINKING EFFECT BETWEEN RED AND WHITE" on the timer. Add a CSS animation for this.

- [ ] **AJAX Search on Leaderboard**
  Course gives marks for AJAX requests that transfer data without reloading. A search/filter on the leaderboard (e.g. search by username) would be a natural place to demonstrate this.

- [ ] **Mobile Responsiveness**
  Most layouts use fixed pixel widths (`width: 1200px`, `860px`, `550px`). These will break on smaller screens. Use Bootstrap's grid or relative units.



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