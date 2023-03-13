# Install postgresql

Type:
```
sudo apt-get -y install postgresql postgresql-contrib
```

Create a new user:
```
sudo -u postgres createuser --superuser pia
```

Connect and change the pia password:

```
sudo -u postgres psql
```
```
\password pia
```