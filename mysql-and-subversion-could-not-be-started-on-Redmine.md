`$ cd /opt/redmine-2.0.3-1/mysql
$ sudo chown mysql data/
$ cd data/
$ sudo chown -R mysql.mysql bitnami* ibdata1 ib_logfile*
$ sudo chown -R mysql mysql/
$ cd /opt/redmine-2.0.3-1/
$ sudo chown -R subversion.subversion subversion/
$ sudo chmod 777 subversion/tmp/`