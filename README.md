# Purdue Game Day Parking

The Purdue Game Day Parking app shows users the dates of Purdue home basketball games and any conflicts with their courses that will require alternative parking.

## The Problem

As a commuter at Purdue University, I park in the Ross-Ade Stadium parking lot, as the other lots are generally full. However, on days with home basketball games, I cannot park there at certain times, or my car will be towed. To be proactive, I want to analyze which days home basketball games may conflict with my courses, so I can plan ahead for alternative parking.

## How It Works

1. When users visit the app, it fetches the Purdue Men's and Women's college basketball schedules and displays all weekday home games to the user.
2. Users can input their class times from their course schedule, which are saved in the browser's session.
3. The app will display which basketball games conflict with their course schedule, allowing them to proactively make alternative parking plans.

![System diagram](system-diagram.png)

## Tech Stack

- **Language:** Python
- **Libraries:** Flask / requests / datetime / zoneinfo
- **Data Storage:** Flask sessions
- **External tools:** ESPN public API (site.api.espn.com/apis/site/v2)

## Prerequisites

- [Python 3.13+](https://www.python.org/downloads/) (May work with older versions)
- pip (included with most Python installations)
- Git (to clone the repository)
- An internet connection (the app fetches live schedules from ESPN)

## Setup

```bash
git clone https://github.com/V0rsity/game-day-parking
cd game-day-parking
pip install -r requirements.txt
```

## Usage

1. Run the following command in the terminal
```bash
python run.py
```

2. View the application at http://localhost:8080, as seen below

![Example screen](/app-screenshots/example-screen.png)

3. Courses can be added using the course form.

![Course form](/app-screenshots/course-form.png)

4. They are then viewed on the course list.

![Course list](/app-screenshots/course-list.png)

5. The games list shows any courses that may conflict with the game's tow time, marked by likelihood of a conflict.

![Games list](/app-screenshots/games-list.png)

## Web Hosting

Purdue Game Day Parking can be used online at https://purdue-gameday-parking.vercel.app

**A note on web hosting:** I wrote a Dockerfile to be used on Vercel because their default Flask build required all static assets to be in the /public directory instead of the /static directory. I wanted to keep the assets in /static so *python run.py* would work as normal. I chose Vercel because it is something I am familiar with.

## Roadmap

- [x] Frontend + Mobile design
- [x] Web hosting
- [ ] Exclude games on class breaks
- [ ] View exam conflicts
- [ ] Include Friday football games
- [ ] Select courses from Purdue course catalogue (api.purdue.io)

## Video Demo

https://www.youtube.com/watch?v=CF0qlBWeHJM

## Author

Luke Lehman, https://github.com/V0rsity.
