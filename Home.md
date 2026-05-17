Welcome to the CITS3403_GroupProject wiki!

# CITS3403 Group Project — Rubric Checklist

## 1. CONTENT — All requested features implemented

- ✅ 

---

## 2. DESIGN — Engaging, effective, intuitive

- ✅

---

## 3. HTML — Valid code, wide range of elements, Jinja templates

- ✅

---

## 4. CSS — Valid code, wide range of selectors/classes, responsive

- ⚠️ Several CSS files override global `body` styles (e.g., `How_to_play.css` sets `body { padding }`, `outcome.css` sets `body { overflow: hidden }`) — scope these to page-specific wrapper classes instead
- ⚠️ Consider validating CSS through W3C CSS validator as mentioned in lectures

---

## 5. JAVASCRIPT — Valid code, validation, DOM manipulation, AJAX


- ⚠️ `functions.py` contains `checkCreds(storedPW, inputPw)` which does plaintext comparison — not used in routes but could confuse a marker. Remove or update to use hash checking

---

## 6. FLASK CODE — Organised, commented, non-trivial logic

- ✅

---

## 7. DATA MODELS — Well-considered schema, authentication, migrations

- ✅

---

## 8. TESTING — 5+ unit tests, 5+ Selenium tests

- ✅

---

## 9. SECURITY — Passwords, CSRF, environment variables

- ✅

---

## 10. README — Description, members, launch instructions, test instructions

✅ 
---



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