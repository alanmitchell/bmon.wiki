List the skills needed for this installation process.  Somewhere at a higher level of the documentation, describe the three roles of people using this app:
* IT Administrator (most needed skills: Linux, Django, Git)
* App Administrator
* App User

Instructions for Installing on the [Webfaction Hosting Service](https://www.webfaction.com/).  Point out which sections will be different on different servers.

[Detailed Documentation from Web Faction](http://docs.webfaction.com/software/django/getting-started.html).

## Create the Website and Install the Django Application

* Log into the Webfaction Control Panel and click `DOMAINS/WEBSITES` from the menu bar.

* Click the button `Add new website`

* In the `Name` field, type in `bmon`

* It is highly recommended that an Encrypted website (https) be created, because the BMON application utilizes a password-protected log in screen for adminstrative access to the application.  Those passwords will travel the Internet encrypted if an https site is used.  Select `Encrypted website (https)`.  You will need to install an SSL certificate in order for users to not receive a security warning when they access the site.  For the Webfaction host, [see their SSL documentation](http://docs.webfaction.com/user-guide/websites.html#secure-sites-https).

* In the `Domains` field, select or type in the domain or subdomain where you want to acess the BMON site.  For this example, we are accessing the site on the subdomain `bmon.ahfctest.webfactional.com`, so we type that into the field.  If your domain does not exist, you will get a prompt that will allow you to create the domain or subdomain.

* Click the `Add an application` button and select `Create a new application`.
    - For the `Name` of the application, use `bmon_django`; the `App category` is `Django`; the `App type` is a Django release of 1.7.3 or greater, paired with Python 2.7.  (BMON does not work with Django versions prior to 1.7). Also, the BMON app does not support Python 3.x. Leave other fields at their default values.  Click the `Save` button to complete the Application setup.

* Now we need to create the app to serve static files such as JavaScript files, stylesheets, and images.  As before, click the `Add an application` button and select `Create a new application`.
    - For the `Name` of the application, use `bmon_static`; the `App category` is `Static`; the `App type` is `Static only (no .htaccess)`; enter `static` into the URL field (for the example, the final value in that field reads `https://bmon.ahfctest.webfactional.com/static`). Click the `Save` button to complete the Application setup.

* The website configuration is now complete.  The website screen in this example looks like:
![Website Create Screenshot](https://github.com/alanmitchell/bmon/blob/master/docs/images/website_create.png)

* The click the `Save` button on the website screen to complete the application setup.

* Test progress by going to your website URL (`https://bmon.ahfctest.webfactional.com` in this example) and you should get an "It Worked" page in response.  This may not function immediately, as some time is required for the server to process website configuration.

## Installing the BMON Project

1. Open an SSH session.

2. Navigate to the Django application directory by entering `cd $HOME/webapps/bmon_django` and pressing Enter.

3. We first need to remove the sample project that was created when we installed Django.  Enter `rm -rf ./myproject` and press Enter.

4. Clone the BMON project into this directory by executing:
---TO DO: This URL may change if project transferred to AHFC or made public
```
git clone https://github.com/alanmitchell/bmon.git
```
You should now have a `bmon` directory containing the BMON software.

5. Changes are required so that Django runs this project instead of the `myproject` project you just removed.  Execute the `cd $HOME/webapps/bmon_django/apache2/conf` command to move to that directory.  Then, change all the occurrences of `myproject` to `bmon` in the file `httpd.conf` by executing the following command:
```sh
sed -i "s/myproject/bmon/g" httpd.conf
```

## Install Python Packages

---TO DO: Webfaction specific script. Describe overall intent.

The BMON application requires a number of Python code packages that are not installed on the server by default.  To install these packages, first change into the BMON directory, `cd $HOME/webapps/bmon_django/bmon`, and then run the following shell script
```sh
./install_packages.sh
```
This script can  take a few minutes to complete.  There is some chance the installation process will be killed due to excessive memory usage, and you will receive an email to that effect from Webfaction.  The email will contain a link that will take you to a Webfaction Support ticket.  Inform Webfaction that you are temporarily installing Python packages, and they will temporarily relax the memory limit.

## Creating the BMON Django Settings File

Django requires a `settings.py` file to provide essential information for running a project.  We will start with a sample settings file and make necessary changes.

1. Move to the `$HOME/webapps/bmon_django/bmon/bmon` directory and create a `settings.py` file from the sample located there:
```sh
cp settings_example.py settings.py
```

2.  Open `settings.py` in an editor, e.g. `nano settings.py`.  

Connecting Django to a Database

Open an SSH session to your account.
In a text editor, open /home/<username>/webapps/django_app/project/project/settings.py, where django_app is the name of the application as it appears on the control panel and project is the name of Django project (myproject, by default).
Add a tuple to ADMINS containing your name and your email address. For example, add ('Jane Doe', 'jane@example.com') to the ADMINS tuple.
In DATABASES, set ENGINE to 'django.db.backends.postgresql_psycopg2'.
In DATABASES, set NAME and USER to the database name and username you specified in Creating a Database.
In DATABASES, set PASSWORD to the database user’s password.
Configuring Django to Find Static Media and Admin Media

While continuing to edit /home/<username>/webapps/django_app/project/project/settings.py:

Django automatically includes your INSTALLED_APPS‘s static files (for example, the files in someapp/static and the Django admin media), but to include additional directories of static files, set STATICFILES_DIRS to a tuple of directory paths. For example:
STATICFILES_DIRS = (
    '/path/to/static/files/',
    '/path/to/other/static/files/',
)
Set STATIC_ROOT to '/home/<username>/webapps/static_media_app/' where static_media_app is the name of the static media application.
Configuring Django to Send Email Messages

While continuing to edit /home/<username>/webapps/django_app/project/project/settings.py:

At the end of the file, add EMAIL_HOST = 'smtp.webfaction.com'.
At the end of the file, add EMAIL_HOST_USER = 'mailbox_username'.
At the end of the file, add EMAIL_HOST_PASSWORD = 'mailbox_password'.
At the end of the file, add DEFAULT_FROM_EMAIL = 'valid_email_address'.
At the end of the file, add SERVER_EMAIL = 'valid_email_address'.
Enabling the Django Admin Site

While continuing to edit /home/<username>/webapps/django_app/project/project/settings.py:

Uncomment 'django.contrib.admin' and 'django.contrib.admindocs' to the INSTALLED_APPS tuple.
Save and close the file.
Open /home/<username>/webapps/django_app/project/project/urls.py with a text editor.
Uncomment from django.contrib import admin, admin.autodiscover(), (r'^admin/doc/', include('django.contrib.admindocs.urls')), and (r'^admin/', include(admin.site.urls)),.
Save and close the file.
Synchronizing the Database and Storing Static Files

Now, use manage.py to store your static files and synchronize the database.

Change to the project directory. Enter cd /home/<username>/webapps/django_app/project and press Enter.
Enter pythonX.Y manage.py syncdb and press Enter. The database will be updated. You may be prompted to create a superuser; if so, create one now.
Enter pythonX.Y manage.py collectstatic and press Enter. The static files for installed apps and the files in STATICFILES_DIRS are copied to your static media application.
Restarting Apache

The final stage of the process is to restart Apache.

Change to Apache’s bin directory. Enter cd /home/<username>/webapps/django_app/apache2/bin and press Enter.
Enter ./restart and press Enter.
You can now open http://domain/admin and admire your admin site.

See also
If you run into any problems with your new Django application, see [Django Troubleshooting](http://docs.webfaction.com/software/django/troubleshooting.html#django-troubleshooting).

## Migrate and Load Initial Data
## Cron Jobs

## Time Savers

It is useful, but optional, to define a couple aliases in your `.bashrc` file located in the home directory.  These will allow for quick navigation to the BMON application directory and easy restarting of the Django application:
```
alias cddj='cd ~/webapps/bmon_django/bmon'
alias rsdj='~/webapps/bmon_django/apache2/bin/restart'
```

## Steps for Upgrading the BMON Software

The BMON software is continually being upgraded.  In order to update your installation to the latest release, follow these steps:

1. Open an SSH shell session to the server and navigate to the `/home/<username>webapps/bmon_django/bmon` directory (or use the `cddj` alias if you defined one in your `.bashrc` file.)
2. Execute a `git pull` command to update your local copy of the BMON software to the most recent version.
3. Copy all the static files of the application to the folder where they are served from.  Do this by executing the command `./manage.py collectstatic`.
4. Restart the Django application by navigating to the Apache bin directory, `/home/<username>/webapps/bmon_django/apache2/bin` and then executing the command `./restart` (or use the `rsdj` alias if you defined one).