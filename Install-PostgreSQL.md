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

Additional documentation:
- Basic installation on Debian: [wiki.debian.org/PostgreSql](https://wiki.debian.org/PostgreSql)
- For Ubuntu, you can use: [help.ubuntu.com/community/PostgreSQL](https://help.ubuntu.com/community/PostgreSQL)