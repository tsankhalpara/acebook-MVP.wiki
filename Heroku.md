## Step 1 - create app

Go to https://www.heroku.com/

Click ‘New’ on the right hand side

Click ‘Create new app’

Type in App name and choose a region

Type in app name (eg. acebook-heroku)

Click on Create app


## Step 2 - link to app

In terminal:

Change to project directory 

Type heroku git:remote -a acebook-heroku



## Step 3 - push and migrate database

git push heroku develop:master

(develop being our branch on GitHub, master being the Heroku branch)

heroku run rake db:migrate



## Pushing code changes

git push heroku develop:master