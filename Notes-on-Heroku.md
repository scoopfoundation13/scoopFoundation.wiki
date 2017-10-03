These notes are for developers who need to rebuild/deploy the Heroku application.

You'll need the Heroku CLI installed on your machine. Instructions here:

<https://devcenter.heroku.com/articles/heroku-cli>

See if the heroku app is already listed, in terminal run:

    $ git remote -v

Example output of command:

    origin https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin https://github.com/scoopfoundation13/scoopFoundation.git (push)

Add the remote repository if needed by running:

    $ heroku git:remote -a tranquil-gorge-29763

Now when checking the remote repositories:

    $ git remote -v
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (fetch)
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (push)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (push)

If you are behind in commits against the new remote branch, run:

    $ git pull heroku master

And then to deploy the app on Heroku run:

    $ git push heroku master

**The above deploys to the live production server!**

Read the following to use (or create) a Staging deploy target:
<https://devcenter.heroku.com/articles/multiple-environments>

And then to deploy the app to Staging run:

    $ git push staging master