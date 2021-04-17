### Installation
after installation you can access psql by:
```
sudo -u postgres psql postgres
```
> first 'postgres' is user, second database.

then you need to create a psql user that has same name of the Ubuntu user you will use postgres from.
password is optional
```
CREATE ROLE sergio WITH LOGIN PASSWORD 'some-password.';
```
then you'll need to create a database with same name as user
```
CREATE DATABASE sergio WITH OWNER sergio;
```

### Connect to External Server
To connect to an external postgres server which has an open 5432 port do as follows:
[this is how you free postgress to listen to all addresses not just local](https://rimsovankiry.medium.com/enable-remote-access-to-postgresql-ccb6c5199a47) keep in mind that user maybe able to enter `psql` with no password on the local machine. but to access with same user from outside you need to set a password which can be different from that of the unix user password.
```
psql -U postgres -h 8x.1xx.xx.xx2 -p 5432 postgres 
``` 
where after -U there is the user, and the latest postgres is the database name.
You will be asked for a password after.

***


to allow postgress server access:
```
$ sudo -u postgres psql
postgres=# \l
postgres=# \c cexplorer
cexplorer=# CREATE USER userName WITH PASSWORD 'password';
```

in rails `config/database.yml`:
```ruby
development:
  <<: *default
  adapter: postgresql
  encoding: utf8
  database: cexplorer
  username: <%= ENV['PG_USERNAME'] %>
  password: <%= ENV['PG_PWD'] %>
  host: <%= ENV['IP_PG_SERVER'] %>
  port: 5432
  pool: 3 #maximum number of connections  
```
The environment variable are set in a `.env` file in the form `VAR_NAME=varValue` adding `.env` to `.gitignore`.
