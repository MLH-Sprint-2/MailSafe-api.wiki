Welcome to the MailSafe wiki!

docker guide[link](https://www.untangled.dev/2020/06/06/docker-django-local-dev/)

* Initilalize project `docker-compose run app sh -c "django-admin.py startproject app ."`
* `docker-compose run app sh -c "django-admin.py startproject app ."`
* `docker-compose run app sh -c "python manage.py startapp api"`
* `docker-compose up`

ARCHITECTURE

DATABASE
- Signup with Google? OAuth
- Username
- Password(hashed)
- Email primary
- @creation of user we make a fake email as well ( paid otherwise )

How WILL email forwarding thing work??
- mailGun (we can do)
- ForwardEmail (LUCAS)

FrontEnd
- React?
- 