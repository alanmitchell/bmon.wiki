Instructions for Webfaction Hosting Service

[Detailed Documentation from Web Faction](http://docs.webfaction.com/software/django/getting-started.html).

* Create Website
  * Install on subdomain
  * Application is Django 1.7.3 using Python 2.7.  Does not support Python 3.x.  Screenshot of Application create (django_app_create.png)
  * Static Media app.  Screenshot (static_app_create.png)
  * Screenshot of Website create (website_create.png)
  * Test progress by going to your website URL (bms.ahfctest.webfactional.com in this example) and you should get an "It Worked" page in response.

Skip the section on "Create a Database", since BMON uses the SQLite file-based database.

In the "Configuring Django" section, follow the instructions to delete the `myproject` default project that was created for you, as we will install the `bmon` project instead.

Configuring Django

Now, configure the Django application to use the static media application, send email, and connect to the database.

Note
Do you have your own project ready to go or do you want to start a project with a name other than the default? To substitute myproject by creating a new project or uploading your own:

Open an SSH session.
Enter cd $HOME/webapps/django_app, where django_app is the name of the Django application as it appears on the control panel, and press Enter.
Enter rm -rf ./myproject and press Enter.
If applicable, upload your project directory to $HOME/webapps/django_app.
Otherwise, enter ./bin/django-admin.py startproject project.
Open $HOME/webapps/django_app/apache2/conf/httpd.conf in a text editor.
Change the WSGIDaemonProcess‘s python-path option. Replace this line:
WSGIDaemonProcess <django_app> processes=2 threads=12 python-path=/home/<username>/webapps/<django_app>:/home/<username>/webapps/<django_app>/myproject:/home/<username>/webapps/<django_app>/lib/<python>
with this line:
WSGIDaemonProcess <django_app> processes=2 threads=12 python-path=/home/<username>/webapps/<django_app>:/home/<username>/webapps/<django_app>/<project>:/home/<username>/webapps/<django_app>/lib/<python>
where
<django_app> is the name of Django application,
<username> is your username,
<python> is the Python version associated with the application (for example, python2.7), and
<project> is the name of your Django project.
Change WSGIScriptAlias / /home/username/webapps/django_app/myproject/myproject/wsgi.py to WSGIScriptAlias / /home/username/webapps/django_app/project/project/wsgi.py.
Save your changes and close the file.
Be sure to update your Django settings to use your new database and media applications.

Connecting Django to a Database

Open an SSH session to your account.
In a text editor, open /home/username/webapps/django_app/project/project/settings.py, where django_app is the name of the application as it appears on the control panel and project is the name of Django project (myproject, by default).
Add a tuple to ADMINS containing your name and your email address. For example, add ('Jane Doe', 'jane@example.com') to the ADMINS tuple.
In DATABASES, set ENGINE to 'django.db.backends.postgresql_psycopg2'.
In DATABASES, set NAME and USER to the database name and username you specified in Creating a Database.
In DATABASES, set PASSWORD to the database user’s password.
Configuring Django to Find Static Media and Admin Media

While continuing to edit /home/username/webapps/django_app/project/project/settings.py:

Django automatically includes your INSTALLED_APPS‘s static files (for example, the files in someapp/static and the Django admin media), but to include additional directories of static files, set STATICFILES_DIRS to a tuple of directory paths. For example:
STATICFILES_DIRS = (
    '/path/to/static/files/',
    '/path/to/other/static/files/',
)
Set STATIC_ROOT to '/home/username/webapps/static_media_app/' where static_media_app is the name of the static media application.
Configuring Django to Send Email Messages

While continuing to edit /home/username/webapps/django_app/project/project/settings.py:

At the end of the file, add EMAIL_HOST = 'smtp.webfaction.com'.
At the end of the file, add EMAIL_HOST_USER = 'mailbox_username'.
At the end of the file, add EMAIL_HOST_PASSWORD = 'mailbox_password'.
At the end of the file, add DEFAULT_FROM_EMAIL = 'valid_email_address'.
At the end of the file, add SERVER_EMAIL = 'valid_email_address'.
Enabling the Django Admin Site

While continuing to edit /home/username/webapps/django_app/project/project/settings.py:

Uncomment 'django.contrib.admin' and 'django.contrib.admindocs' to the INSTALLED_APPS tuple.
Save and close the file.
Open /home/username/webapps/django_app/project/project/urls.py with a text editor.
Uncomment from django.contrib import admin, admin.autodiscover(), (r'^admin/doc/', include('django.contrib.admindocs.urls')), and (r'^admin/', include(admin.site.urls)),.
Save and close the file.
Synchronizing the Database and Storing Static Files

Now, use manage.py to store your static files and synchronize the database.

Change to the project directory. Enter cd /home/username/webapps/django_app/project and press Enter.
Enter pythonX.Y manage.py syncdb and press Enter. The database will be updated. You may be prompted to create a superuser; if so, create one now.
Enter pythonX.Y manage.py collectstatic and press Enter. The static files for installed apps and the files in STATICFILES_DIRS are copied to your static media application.
Restarting Apache

The final stage of the process is to restart Apache.

Change to Apache’s bin directory. Enter cd /home/username/webapps/django_app/apache2/bin and press Enter.
Enter ./restart and press Enter.
You can now open http://domain/admin and admire your admin site.

See also
If you run into any problems with your new Django application, see [Django Troubleshooting](http://docs.webfaction.com/software/django/troubleshooting.html#django-troubleshooting).