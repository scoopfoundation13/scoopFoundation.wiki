These notes are for developers who need to rebuild/deploy the Heroku application.

## Setup

You'll need the Heroku CLI installed on your machine. Instructions here:

<https://devcenter.heroku.com/articles/heroku-cli>

### See if the heroku app is already listed

In terminal run:

    $ git remote -v

Example output of command:

    origin https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin https://github.com/scoopfoundation13/scoopFoundation.git (push)

If it's not there (like in the example above), add the remote repository by running:

    $ heroku git:remote -a tranquil-gorge-29763

Now when checking the remote repositories:

    $ git remote -v
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (fetch)
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (push)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (push)

If you are behind in commits against the new remote branch, run:

    $ git pull heroku master

## Deploy to Prod

**To deploy the app to Production run:**

    $ git push heroku master


## Staging

Read the following to use (or create) a **Staging** deploy target:
<https://devcenter.heroku.com/articles/multiple-environments>

**To deploy the app to Staging run:**

    $ git push staging master

**To deploy a branch to Staging:**

    $ git push staging [yourBranchName]:master


## Heroku Environment variables

    // Update keys in: stripeTestKeys.js
    module.exports = {
    "STRIPE_SECRET_TEST": "sk_test_...",
    "STRIPE_PUBLIC_TEST": "pk_test_...",
    "STRIPE_PUBLIC_LIVE": "pk_live_..."

    // Referenced in: index.js
    <StripeProvider apiKey={stripeTestKeys.STRIPE_PUBLIC_LIVE}>

    // environment config referenced in: server.js
    var stripe = require("stripe")(process.env.STRIPE_SECRET_LIVE ||
    stripeTestKeys.STRIPE_SECRET_TEST);

    // In terminal: Add environment variables STRIPE_SECRET_LIVE 
    // and STRIPE_PUBLIC_LIVE to Heroku app
    $ heroku config:set STRIPE_SECRET_LIVE=YOUR_sk_live_KEY --remote heroku
    $ heroku config:set STRIPE_PUBLIC_LIVE=YOUR_pk_live_KEY --remote heroku

    // REVIEW CONFIG
    $ heroku config --remote heroku