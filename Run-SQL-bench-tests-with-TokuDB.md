We run sql bench tests with TokuDB to expose TokuDB to a wide variety of SQL statements.  We do NOT use sql bench tests with TokuDB to measure performance or to compare performance with any other storage engines.

[[Install Percona Server with TokuDB|Install-binary-tarballs]]

[[Run mysqld with jemalloc|Run-mysqld-with-jemalloc]]

[[Install the TokuDB plugins|Install-the-TokuDB-plugins]]

Run SQL bench tests using [run.sql.bench.bash](https://github.com/Tokutek/tokudb-percona-server-5.6/blob/master/run.sql.bench.bash)
```
run.sql.bench.bash --mysqlbuild=percona-server-5.6.19-rel67.0-618-90.Linux.x86-64
```