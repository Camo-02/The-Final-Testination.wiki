# The Final Testination

**"The Final Testination" is an open-source gamified web application created by [Unige](https://www.unige.it) students.**

---

## Table of Contents
- [Key Features](#key-features)
- [Set Up](#set-up)
- [Run Locally](#run-locally)
- [Stop Compose](#stop-compose)
- [Tests Locally](#tests-locally)
- [Download](#download)
- [Google Authentication](#google-authentication)
- [Emailware](#emailware)
- [Credits](#credits)
- [License](#license)

---

## Key Features

- **Login with Google**: Easily sign in using your Google account.
- **Email registration**: Register with a personal email address for access.
- **Level system**: 3 pre-existing levels with the option to add new ones.
- **Hints feature**: Get helpful hints to overcome challenges and progress.
- **User profile**: Track your completed levels and time spent.
- **Leaderboard**: Compare your performance with others on the leaderboard.

---

## Set Up

To clone and run this application, you'll need [Git](https://git-scm.com) and [sveltejs/kit](https://www.npmjs.com/package/@sveltejs/kit) which comes with [npm](http://npmjs.com). From your command line:

```bash
# Clone this repository
git clone https://github.com/Camo-02/The-Final-Testination

# Go into the repository
cd The-Final-Testination

# Install sveltejs/kit before running the front end
npm i @sveltejs/kit

## :runner: Run locally

A `.env` file is required in the root directory of the project. A `.env.sample` is available in the same directory with some sensible default values.

```sh
# Run this first in one terminal and wait for the DB to start...
docker compose -f development.yml up # DB

# ...then run this in a second terminal...
cd backend && ../scripts/addenv go run main.go # Backend

# ...and then this in the third and last terminal
cd frontend && ../scripts/addenv npm run dev # Frontend

