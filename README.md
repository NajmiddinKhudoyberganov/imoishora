# Website for learning sign language built with Django

<img width="1843" height="889" alt="Screenshot From 2026-12-24 23-43-45" src="https://github.com/user-attachments/assets/43531c32-2d61-4786-b447-0ac5d6b25821" />


First get the repo on your machine:

```
$ git clone https://github.com/NajmiddinKhudoyberganov/imo_ishora_project.git
$ cd imo_ishora_project
```

Then install requirements:

```
$ pip install -r requirements.txt
```

Use SQLite for local development (otherwise the project expects a PostgreSQL database `sign_db`):

```
$ export USE_SQLITE=1
```

Apply the migrations and create an admin user:

```
$ python manage.py migrate
$ python manage.py createsuperuser
```

Finally, run the server 🎉

```
$ python manage.py runserver
```

The site opens at http://127.0.0.1:8000. Admin panel: `/admin/`
