Adding Heroku remote app to recently checked out github project

See if the heroku app is listed:

    $ git remote -v
    origin https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin https://github.com/scoopfoundation13/scoopFoundation.git (push)

Add it if needed with:

    $ heroku git:remote -a tranquil-gorge-29763

Now when checking remotes:

    $ git remote -v
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (fetch)
    heroku	https://git.heroku.com/tranquil-gorge-29763.git (push)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (fetch)
    origin	https://github.com/scoopfoundation13/scoopFoundation.git (push)

If you are behind in commits to the new remote branch, run:

    $ git pull heroku master

To deploy the app:

    $ git push heroku master