Lily uses Celery to perform tasks in the background while the main thread focusses on handling requests.This makes the site more responsive and it enables Lily to perform more heavy duty tasks and have more control over workers. Redis is used as the broker backend and celerycam monitors the workers so they are visible in the Django admin panel. The Celery [site](http://celeryproject.org/) explains Celery as follows:

> "Celery is an asynchronous task queue/job queue based on distributed message passing. It is focused on real-time operation, but supports scheduling as well. The execution units, called tasks, are executed concurrently on a single or more worker servers using multiprocessing, Eventlet, or gevent. Tasks can execute asynchronously (in the background) or synchronously (wait until ready)."

## Installation
In order to get everything running locally you need to install a couple of dependencies, luckily most of them are bundeled into one easy package.

### Redis

First install Redis, this cannot be done using pip so follow one of these instructions:

On mac you can easily install redis via [Homebrew](http://mxcl.github.com/homebrew/) like so:

    brew install redis

For all other operating systems or if you don't have Homebrew, download redis and follow instructions [here](http://redis.io/download).

### Celery and related packages

Now for the easy part, if you have installed the requirements from the requirements.txt you can skip this, install the following packages via pip:
* redis
* django-celery

which will install the following packages, always make sure these are correctly installed:
* redis
* django-celery
* django-picklefield
* celery
* python-dateutil
* kombu
* anyjson
* amqlib
* ordereddict

## Run everything

Each of the following lines should be executed in seperate tabs/windows of the terminal/command prompt and in this order:

    redis-server /usr/local/etc/redis.conf
    foreman run python manage.py runserver
    foreman run "python manage.py celeryd -E -B --loglevel=INFO"
    foreman run python manage.py celerycam
