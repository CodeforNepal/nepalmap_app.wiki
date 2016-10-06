# Local Installation

- Clone the repo
```shell
git clone https://github.com/Code4Nepal/nepalmap_app/
```

- Install pip
```
sudo apt-get -y install python-pip
```

- Install Virtualenv
```
pip install virtualenv
```

- Create virtualenv
```shell
cd nepalmap_app
mkvirtualenv nepalmap
```

- Activate the virtual environment. You'll see the virtual environment name before your username.
```
source nepalmap/bin/activate
```

- Install the required libraries
```
pip install -r requirements.txt
```
**Note**: 
- You must activate virtual environment every time you work on the project.
- If you get import errors, you're not inside the virtual environment.
- If you face issues during installation of GDAL, try the solutions on this [thread](http://gis.stackexchange.com/questions/28966/python-gdal-package-missing-header-file-when-installing-via-pip).
- If you face issues during installation of GDAL in OSX, try this solution [thread](http://stackoverflow.com/questions/6915700/gdal-install-on-mac-os-x-lion).


# Setup database and import data:

- Make sure postgres is [installed](https://www.postgresql.org/download/) on your system
- Run these commands to import the data into postgres.

```shell
psql -U postgres
create user wazimap_np with password 'wazimap_np';
create database wazimap_np;
grant all privileges on database wazimap_np to wazimap_np;
cat sql/*.sql | psql -U wazimap_np -W wazimap_np
```
**Note**: 
- If you get 'Peer authetication failure', check this [thread](http://stackoverflow.com/questions/18664074/getting-error-peer-authentication-failed-for-user-postgres-when-trying-to-ge)

# Run migrations on Django
```
python manage.py migrate
```

# Start coding :)
```shell
python manage.py runserver
```
