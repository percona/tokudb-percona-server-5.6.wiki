## Install the TokuDB storage engine 
```
mysql> install plugin tokudb soname 'ha_tokudb.so';
```
or
```
mysqld_safe --plugin-load=tokudb=ha_tokudb.so
```
or add to my.cnf
```
[mysqld]
plugin-load=tokudb=ha_tokudb.so
```
## Install the other TokuDB plugins
```
mysql> install plugin tokudb_trx soname 'ha_tokudb.so';
mysql> install plugin tokudb_locks soname 'ha_tokudb.so';
mysql> install plugin tokudb_lock_waits soname 'ha_tokudb.so';
mysql> install plugin tokudb_file_map soname 'ha_tokudb.so';
mysql> install plugin tokudb_fractal_tree_info soname 'ha_tokudb.so';
mysql> install plugin tokudb_fractal_tree_block_map soname 'ha_tokudb.so';
```