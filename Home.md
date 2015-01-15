# Ruby database admin

Run ruby-db-admin as daemonize.
```bash
$ cd ruby-db-admin
$ nohup ruby db_admin.rb &
```

### Install SQLite native support(If use sqlite)
You can modify [db_admin](https://github.com/gazeldx/ruby-db-admin/blob/master/db_admin.rb) to use other database.

Ubuntu: 
```bash
$ sudo apt-get install sqlite3 libsqlite3-dev
```

CentOS: There still a problem(`undefined symbol: sqlite3_initialize`) for me to run ruby-db-admin with sqlite on CentOS 5.9. You can use other databases or try CentOS 6.x
   
```bash
gem sqlite3 requires sqlite 3.6.16+. CentOS has v3.3.6. So we need install new version of SQLite manually.
$ yum install sqlite-devel

$ cd /usr/local/src/
$ wget "http://www.sqlite.org/sqlite-autoconf-3071000.tar.gz"
$ tar xzf sqlite-autoconf-3071000.tar.gz
$ cd sqlite-autoconf-3071000
$ ./configure
$ make
$ make install
We finished now. You can test by typing
$ man sqlite3
```

Mac: Naturally support sqlite.

## TODOS
0 Support select. Support update boolean and dateTime data. 

1 Support team use one distribution in local network env.

2 Show caution if database is remote.

3 Switch Multiple DB.

4 No connect to sqlite as default.

### Others
1 Allowed connect from web. Pass user pass parameters from web.

2 DB cloud in coding, needn't install.

...