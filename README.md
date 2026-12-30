# StudyStack
Know what to learn next. Know when you will finish.

Built for Vibe Coding Competition 2026, IMS Noida (Theme: Career, Skills & Personal Growth)

## Features
- 21 target roles: 13 core careers and 8 future and emerging ones
- Tick the skills you already know and get a readiness score
- Week-by-week plan based on your study hours
- For each skill: where to learn, how to learn and a practice task
- Role links to study sites, YouTube channels and GitHub resources
- Progress saved in your browser, with a reset button

## How to run
Download the project and open `index.html` in a browser. There is no build step. Internet is needed only for the learning links.

## How it works
- Readiness = completed skills / total skills × 100
- Missing skills are added to a week until the next one would exceed your weekly hours. A skill longer than that gets its own week.

## Project structure
    index.html
    css/style.css
    js/data.js      roles, skills and resources
    js/storage.js   saving with localStorage
    js/planner.js   gap and plan logic
    js/app.js       events and rendering

## Add a role or skill
Edit `js/data.js`. Skills use the helper
`sk(id, name, category, hours, label, url, how, practice, yt)`,
where `yt` is optional.

## Limitations
No login or sync, and no AI. Hours and resources are estimates, not live market data.
