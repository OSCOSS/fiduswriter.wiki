# Installation
For Ubuntu 14.04 LTS

```shell
sudo apt-get update && sudo apt-get upgrade
```
#### Installing and configuring database server
Instructions for setting up postgresql as database:
```shell
sudo apt-get install python-dev libpq-dev postgresql
```
Postgres installation creates a user with name **postgres** but this user doesn't have any home directory. All postgres settings are owned by this user. Enter into postgres user terminal.
```shell
sudo -i -u postgres
```
Enter into postgres database prompt:
```shell
psql
```
Create a user for your postgres database while you are on database terminal. In the below command, change the _username_ and _password_ as per you choice. 

```shell
create user username with createdb password 'password';
```

Create database, replace _username_ with the username you used in the above step.
```shell
create database oscoss owner username encoding 'utf-8';
```

Exit from postgresql terminal
```shell
\q
```
Exit from the postgres user login
```shell
exit
```

Try connecting to postgres database from command line. Replace the _username_ in the below command to the username you have created in the earlier step. Running below command will ask you password, enter the password you used while creating database user.
```shell
psql -h localhost -d oscoss -U username
```
You can quit from the database by writing
```shell
\q
```
#### Creating python virtual machine.
Creating python virtual machine (assuming you have fresh VM and don't have pip and virtual environment):
```shell
wget https://bootstrap.pypa.io/get-pip.py
```
```shell
sudo python get-pip.py
```
```shell
sudo pip install -U virtualenv
```
```shell
virtualenv ~/venv
```
The next command, activating virtual environment, should be run every time you start your linux terminal for working on python code as this will allow to use python that is installed in this virtual environment.
```shell
source ~/venv/bin/activate
```
#### Git
If you don't have git installed, run:
```shell
sudo apt-get install git-core
```
Clone fiduswriter repository
```shell
git clone https://github.com/fiduswriter/fiduswriter.git
```
#### Configuring django for fiduswriter
Move to fiduswriter directory that was created when you cloned the repository. Remaning steps should be run from fiduswriter directory.

##### Email setup
You might want to create a dummy gmail address for yourself and use that email id and password for configuring SMTP that is provided by Gmail. In fiduswriter directory, you will find a file with name _configuration.py_. Look for the code where you find following SERVER_INFO, ADMINS, EMAIL_ blocks and make them look like the following code. Replace the your_dummy_email@gmail.com to the dummy email id your created before.
```python
SERVER_INFO = {
    # This determines whether the server is used for testing and will let the users know
    # upon signup know that their documents may disappear.
    'TEST_SERVER': True,
    # This is the contact email that will be shown in various places all over the site.
    'CONTACT_EMAIL': 'your_dummy_email@gmail.com',
}

ADMINS = (
     ('Your Name', 'your_dummy_email@gmail.com'),
)

EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = 'your_dummy_email@gmail.com'
EMAIL_HOST_PASSWORD = 'your_dummy_email_password'
EMAIL_PORT = 587
EMAIL_SUBJECT_PREFIX = '[Fidus Writer]'
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = 'your_dummy_email@gmail.com'
```
For Google to authorize a third party server to access your account via SMTP now, you have to enable “Less Secure Apps” on your gmail account. You can read a full explanation of what risks that subjects you to, and get a full explanation here, but essentially, any apps that aren’t using security protocols that Google deems mandatory, will be blocked unless you enable the ability for less secure apps to access your gmail account.

To turn it on, visit this page https://www.google.com/settings/security/lesssecureapps (you should login to your dummy gmail account you created in previous steps).

##### Database connection settings
In the fiduswriter directory, you will find a file with name _configuration.py_. Look for the code block that starts with "DATABASES = {" and replace it with the code block written below:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'oscoss',              # The database name
        'USER': 'username',            # The username that you created in postgresql.
        'PASSWORD': 'password',        # The password that you used for the above username.
        'HOST': '127.0.0.1', 
        'PORT': '',                                           
        'CONN_MAX_AGE': 15              
    }
}
```
#### Python package dependencies for fiduswriter
Run the below command from inside fiduswriter directory (ensure that you have virtual environment activated, this is important!)
```shell
pip install -r requirements.txt
```
Install python library for connecting with postgres database
```shell
pip install psycopg2==2.6.1
```
Initialize the fiduswriter site and create a super user by typing
```shell
python manage.py init
```
Set up an admin user by typing:
```shell
python manage.py createsuperuser
```
Run Django development server and connect with fiduswriter:
```shell
python manage.py runserver
```
Now you can see the fidus writer page by navigating to http://localhost:8000 . You should be able to signup and you will get email from the settings you did previous steps.

If you are setting up your machine for production use, you should use WSGI web server and a reverse proxy like Nginx. For one of the possible scenarios, look at Advance configuration page on this wiki.