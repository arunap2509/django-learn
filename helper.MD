Install `pipenv` which will help you create a virtual env and also
manage dependencies

Then install django - `pipenv install django`

run `pipenv shell` to create a new virtual env

create project `django-admin startproject <name>`

you can then use `django-admin` or `python manage.py <command>` to run
admin level commands

to start an app run `python manage.py startapp <name>`

to run the app `python3 manage.py runserver`

when you create or update a model you have to run
    -  `python3 manage.py makemigrations`
    -  `python3 manage.py migrate`

to create super user and access admin panel run
    - `python3  manage.py createsuperuser`
