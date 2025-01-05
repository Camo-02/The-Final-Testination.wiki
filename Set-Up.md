To clone and run this application, you'll need [Git](https://git-scm.com) and [sveltejs/kit](https://www.npmjs.com/package/@sveltejs/kit) which comes with [npm](http://npmjs.com). From your command line:

```bash
# Clone this repository
git clone https://github.com/Camo-02/The-Final-Testination

# Go into the repository
cd The-Final-Testination

# Install sveltejs/kit before running the front end
npm i @sveltejs/kit

## Run locally
A `.env` file is required in the root directory of the project. A `.env.sample` is available in the same directory with some sensible default values.

```sh
#### Run this first in one terminal and wait for the DB to start...
docker compose -f development.yml up # DB

#### ...then run this in a second terminal...
cd backend && ../scripts/addenv go run main.go # Backend

#### ...and then this in the third and last terminal
cd frontend && ../scripts/addenv npm run dev # Frontend
```
### Stop the compose

This command will stop the database

```sh
docker compose -f development.yml down
```