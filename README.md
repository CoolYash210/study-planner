# 📚 Study Planner

A clean, single-file study planner web app built for BCA students. Add study tasks by subject, set due dates and priorities, mark them done, and watch your progress bar fill up.

## ✨ Features

- **Add tasks** with title, subject (with BCA subject suggestions), priority (High / Medium / Low), and due date
- **Mark done** with one tap — completed tasks get a checkmark and strikethrough
- **Progress bar** showing percentage done, plus Total / Done / Due-today stats
- **Filters:** All · Today · Done
- **Smart sorting:** unfinished tasks first, then by due date and priority
- **Overdue & due-today badges** so deadlines never sneak up on you
- **localStorage persistence:** tasks are saved in your browser and survive refreshes — no account, no server
- **Dark modern UI**, fully mobile responsive
- **Zero dependencies:** one HTML file, no frameworks, no build step

## ▶️ How to run

Just open `index.html` in any modern browser:

```bash
# Option 1: double-click index.html
# Option 2: serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🛠️ Tech

- HTML5 + CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (ES6)
- Browser `localStorage` for persistence

## 📁 Structure

```
study-planner/
├── index.html   # the whole app (markup, styles, logic)
└── README.md
```
