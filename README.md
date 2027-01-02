# DA Journey

A web app that runs my data analyst preparation: a day-by-day roadmap, practice problems that check my answers, and progress tracking. I planned it around my own study routine and built it with Claude (Anthropic). I have been using it since 26 November 2026.

For my data analysis work, see [data-analyst-journey](https://github.com/data-scientist-prem/data-analyst-journey).

**Built with:** JavaScript, Pyodide (Python and SQL in the browser), Google Drive API and GitHub Pages.

![A Python problem solved in the app, with my code checked as correct](images/practice-python.png)

## What it does

- **Roadmap:** 142 study days covering Excel, SQL, Power BI, Python, statistics, projects and interview preparation. Every task says what to do, why it matters, how to do it and when it counts as done.
- **Practice:** 295 Python and SQL problems, 285 of them run and checked in the browser, 110 Excel and Power BI drills with answer checks, and 185 quiz questions.
- **Replanning:** unfinished tasks move to the next study day, and the projected finish date updates.
- **Progress:** completion and accuracy by skill, total study time planned for finished tasks, a study streak, and a chart of planned against actual days.
- **Projects and job search:** briefs for nine projects, interview question banks and an application tracker.

![A past study day with its finished tasks and the details of one task](images/study-day.png)

*A past study day: 10 tasks done and 2 moved to later days. The day total (140 here) changes as the plan adjusts.*

## How it works

| Part | How it is done |
|---|---|
| App | One page in plain JavaScript, installable as a PWA, hosted on GitHub Pages |
| Python and SQL practice | Pyodide runs Python and SQLite inside the browser, so no server is needed |
| Progress backup | One JSON file in my own Google Drive. The app can open only the files it created |
| Sign-in | Google sign-in, locked to my account |
| Phone widget | A home screen widget reads a small file from Drive and shows my streak |
| Testing | Automated browser tests run before a release. They are kept outside this repository |

The live app is set up for my Google account only, which is why this page shows screenshots instead of a demo. This repository holds the app code and the learning content. My progress file, study notes and credentials are not in it.

## Who did what

- **Me:** designed the features and the rules (for example, a late-night session counts for the day it started, and a project day has no other study), tested the app through regular use, reported problems and decided which changes to make.
- **Claude:** wrote the code, the practice content and the tests, and built the changes I asked for.

## Learning sources

The roadmap links to lessons by CodeWithHarry, Satish Dhawale, Luke Barousse, codebasics and others. Practice files and project challenges belong to their creators: Satish Dhawale's public practice files and the codebasics resume project challenges.

## Author and contact

**Prem Gupta**, open to Data Analyst jobs and internships

- LinkedIn: [linkedin.com/in/gupta-prem](https://www.linkedin.com/in/gupta-prem/)
- Email: [premgupta1519@gmail.com](mailto:premgupta1519@gmail.com)

Version: v2027.01.02-1
