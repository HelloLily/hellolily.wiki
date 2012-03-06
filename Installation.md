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

## 4. Dependencies
The dependencies should be installed next. Do this by running the requirements.txt in Pip like so:

    pip install -r requirements.txt

## 3. Settings
As you might have noticed there are two settings files, a normal Django settings.py and a sample_settings.py. In the sample_settings.py you find al the settings you need to override in your site_settings.py (which is not yet present so you'll have to create it yourself). The instructions in the sample file should prove sufficient to complete this step.

## 4. Database
The next step is to setup your database and sync it.  Prior to this step all previous steps must have successfully been completed. The synchronization of the database is done with the following command:

    python manage.py syncdb