This is the installation instruction to get HelloLily working on your machine.
This guide only covers the steps that developers need to take to be able to develop on HelloLily. If you are looking for a guide to get HelloLily running on your server please see the installation guide for live environments.

## 1. Assumptions
This text is written under the assumption that you already have some experience with Python, Django, Git, Pip and an IDE to your liking, if this is not the case, please read some docs on this beforehand:

* [Python](http://www.python.org/doc/)
* [Django](https://docs.djangoproject.com/en/dev/)
* [Git](http://git-scm.com/documentation)
* [IDE](http://wiki.python.org/moin/IntegratedDevelopmentEnvironments)
* [Pip](http://www.pip-installer.org/en/latest/index.html)

This text also assumes that you already have installed Python and Django, your IDE is up and running and you have pulled the source from this repository.

## 2. Setting up Git and Heroku and shizzle!

Ok so first things first, getting the project on your machine. To do this you need to add the ssh key of the new machine to an authorized github account and clone the project in a folder to your liking:

    git clone git@github.com:HelloLily/hellolily.git

after you have done this you need to setup Heroku, so you can push changes to the live environment. To do this you need to install the Heroku toolbelt and add the Heroku git repository as a remote. First install the [toolbelt](https://toolbelt.heroku.com/) and use the following command to login with your account:

    heroku login

Follow the steps to fill in your username and password and add your ssh key to Heroku with the following command (it should detect your key automatically):

    heroku keys:add

Now it is important that you have cd'd in the project folder. It is time to actually add the heroku remote:

    git remote add heroku git@heroku.com:hellolily.git

and after this fetch all the branches from the remote:

    git fetch heroku

Create a new branch and set it to track the remote branch:

    git branch heroku
    git branch --set-upstream heroku heroku/master

At this point you have two local branches set to track two remote branches:

    master  -> tracks ->  origin/master
    heroku  -> tracks ->  heroku/master

To be developing on the project you need to use the [git-flow](https://github.com/nvie/gitflow) extension (or at least the branching model), to set it up use the following commands (see docs for git-flow installation instructions):

    git checkout -t develop origin/develop

To create a new branch that tracks the remote develop branch on github. After you have done this you can use:

    git flow init

To initiate the project as a git flow project, after this you can use al those fancy git features.

## 3. Dependencies
The dependencies should be installed next. Do this by running the requirements.txt in Pip like so:

    pip install -r requirements.txt

## 4. Settings

To set it all up you need to run foreman to inject the settings from the .env file into the environment variables. See the [docs](http://theforeman.org/projects/foreman/wiki/Installation_instructions) for installation instructions on foreman. Now the .env file is not checked in with Git, because the privacy things go in there, like passwords and shizznit. Set the following in your .env:

    DEBUG=1
    DEV=1
    THUMBNAIL_DEBUG=1
    SECRET_KEY=key
    ADMINS=(('name', 'email'), )
    DEFAULT_FROM_EMAIL=email
    SERVER_EMAIL=email
    EMAIL_USE_TLS=1
    EMAIL_HOST=smtp.gmail.com
    EMAIL_HOST_USER=user
    EMAIL_HOST_PASSWORD=password
    EMAIL_PORT=587
    MULTI_TENANT=1
    DATAPROVIDER_API_KEY=key

== OLD/DEPRECATED ==
As you might have noticed there are two settings files, a normal Django settings.py and a sample_settings.py. In the sample_settings.py you find al the settings you need to override in your site_settings.py (which is not yet present so you'll have to create it yourself). The instructions in the sample file should prove sufficient to complete this step.

## 5. Database
The next step is to setup your database and sync it.  Prior to this step all previous steps must have successfully been completed. The synchronization of the database is done with the following command:

    python manage.py syncdb