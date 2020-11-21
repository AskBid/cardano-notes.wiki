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
