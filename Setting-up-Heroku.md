## Setting up Heroku ##
I created an account with Heroku and then set up the app (acebook-metaperverse) following the steps provided on their website. At the time of building Acebook Metaperverse, the integration of Github and Heroku was disabled. When this integration is enabled you can simply connect the Github repo on the Heroku app manager page. However, without this integration, you can still push the acebook-metaperverse repo to the Heroku server directly (from the project repo on your computer) by using Heroku Command Line interface. This is done through the following steps:

**1. Install the Heroku CLI**

The steps required to do this can be found [here](https://devcenter.heroku.com/articles/heroku-cli).

**2. Perform login with the heroku login command**

In the command line run `heroku login`
You will be prompted with your default browser window for completing the login at the Heroku portal.

**3. You need to add a new remote for your git repo with Heroku CLI.**

Run `heroku git:remote -a acebook-metaperverse`

**4. git remote -v to check if the remote has been set successfully**

You should see something like this appear as a response, in addition to your Github repos:

`heroku  https://git.heroku.com/acebook-metaperverse.git (fetch)`

`heroku  https://git.heroku.com/acebook-metaperverse.git (push)`

**5. Push your branch to the new heroku remote**

`git push heroku main`

**6. You should see the progress of your deployment being displayed in the terminal**

Once this has been done, the [acebook-metaperverse](https://acebook-metaperverse.herokuapp.com/) Heroku site was up and running. However, the site was frequently crashing. This was likely due to the database not being accessible in Heroku. The Wiki page "Making the database accessible on Heroku" outlines the process of migrating the database so it can be accessed on Heroku.