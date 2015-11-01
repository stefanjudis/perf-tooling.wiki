# Deployment Process

In order to deploy the project adding the completed milestone, please follow the checklist presented below :bowtie: 

_Before starting the process be sure that you have [Node.js](https://nodejs.org/en/), [NPM](https://www.npmjs.com/) and [Heroku](https://devcenter.heroku.com/) installed and set up correctly_

- [ ] Run `git checkout master` - select the `master` branch
- [ ] Run `git fetch origin` - be sure all branches are updated and synced
- [ ] Run `npm run server` - build and start the app
- [ ] Go to [http://localhost:3000](http://localhost:3000) and verify if all resources listed on the current milestone are available and that there aren't any errors
- [ ] Run `heroku login` - to authenticate in Heroku
- [ ] Open two separate terminal sessions and run `heroku logs --tail` in the first in order to monitor the treats logs as streams of time-ordered events
- [ ] In the other terminal session run `git push heroku master` to start the deploying process
- [ ] Close the deployed milestone
- [ ] :relaxed: :tada: :beers: 