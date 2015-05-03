# Version
* Percona-Server-5.6.24-72.2-t1
* tokudb-7.5.7-rc3

# Fractal tree tests
* lex6
* cmake Debug; ctest -j16
  *         2204 - ydb/helgrind_helgrind2.tdb (Failed)
  *         2205 - ydb/helgrind_helgrind3.tdb (Failed)
  *         2207 - ydb/helgrind_test_groupcommit_count.tdb (Failed)
  *         2211 - ydb/drd_tiny_test_stress0.tdb (Failed)
  *         2213 - ydb/drd_mid_test_stress0.tdb (Failed)
* cmake Release; ctest -j16 -D ExperimentalMemCheck
  * 	3007 - ydb/directory_lock.tdb (Failed)
* stress tests
  * PASS 4033 tests

# mysql-test debug
* sebastian
* FAIL=7 
* funcs.out:Completed: Failed 1/309 tests, 99.68% were successful.
* funcs.out:Failing test(s): engines/funcs.ai_reset_by_truncate
* iuds.out:Completed: All 13 tests were successful.
* parts.out:Completed: Failed 2/35 tests, 94.29% were successful.
* parts.out:Failing test(s): parts.partition_mgm_lc1_tokudb parts.partition_mgm_lc0_tokudb
* rpl.out:Completed: All 59 tests were successful.
* tokudb.add_index.out:Completed: All 29 tests were successful.
* tokudb.alter_table.out:Completed: All 66 tests were successful.
* tokudb.bugs.out:Completed: Failed 3/107 tests, 97.20% were successful.
* tokudb.bugs.out:Failing test(s): tokudb.bugs.1872 tokudb.bugs.dict_leak_3518 tokudb.bugs.db768
* tokudb.out:Completed: Failed 1/233 tests, 99.57% were successful.
* tokudb.out:Failing test(s): tokudb.cluster_key_part

# mysql-test debug valgrind
* sebastian
* FAIL=9
* funcs.valgrind.out:Completed: Failed 1/281 tests, 99.64% were successful.
* funcs.valgrind.out:Failing test(s): engines/funcs.ai_reset_by_truncate
* iuds.valgrind.out:Completed: All 12 tests were successful.
* parts.valgrind.out:Completed: Failed 2/25 tests, 92.00% were successful.
* parts.valgrind.out:Failing test(s): parts.partition_mgm_lc1_tokudb parts.partition_mgm_lc0_tokudb
* rpl.valgrind.out:Completed: All 55 tests were successful.
* tokudb.add_index.valgrind.out:Completed: All 30 tests were successful.
* tokudb.alter_table.valgrind.out:Completed: Failed 1/67 tests, 98.51% were successful.
* tokudb.alter_table.valgrind.out:Failing test(s): valgrind_report
* tokudb.bugs.valgrind.out:Completed: Failed 4/102 tests, 96.08% were successful.
* tokudb.bugs.valgrind.out:Failing test(s): tokudb.bugs.db768 tokudb.bugs.dict_leak_3518 tokudb.bugs.1872 valgrind_report
* tokudb.valgrind.out:Completed: Failed 1/219 tests, 99.54% were successful.
* tokudb.valgrind.out:Failing test(s): tokudb.cluster_key_part

# sql-bench release
* PASS=54 sql-bench Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com

# TPCH load and check release
* PASS tpch1G_tokudb Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com 1000000000
* PASS tpch10G_tokudb Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com 1000000000
* PASS tpch30G_tokudb Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com 1000000000

# ATC release
* PASS atc ontime Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com

# iibench inserts + check table release
* PASS iibench 1000000000 iibench_tokudb Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com mork.tokutek.com
* PASS iibench insert_only 1000000000 iibench_tokudb Percona-Server-5.6.24-rel72.2-tokudb-7.5.7-rc3-Linux.x86_64 mork.tokutek.com mork.tokutek.com

# Benchmarks
* PASS

# Backup
* TODO

***
# Version
* Percona-Server-5.6.23-72.1
* tokudb-7.5.6

# mysql-test debug mork
* FAIL=7
* funcs.out:Completed: Failed 1/309 tests, 99.68% were successful.
* funcs.out:Failing test(s): engines/funcs.ai_reset_by_truncate
* iuds.out:Completed: All 13 tests were successful.
* parts.out:Completed: Failed 2/44 tests, 95.45% were successful.
* parts.out:Failing test(s): parts.partition_mgm_lc1_tokudb parts.partition_mgm_lc0_tokudb
* rpl.out:Completed: All 59 tests were successful.
* tokudb.add_index.out:Completed: All 29 tests were successful.
* tokudb.alter_table.out:Completed: All 66 tests were successful.
* tokudb.bugs.out:Completed: Failed 3/102 tests, 97.06% were successful.
* tokudb.bugs.out:Failing test(s): tokudb.bugs.1872 tokudb.bugs.db768 tokudb.bugs.dict_leak_3518
* tokudb.out:Completed: Failed 1/233 tests, 99.57% were successful.
* tokudb.out:Failing test(s): tokudb.cluster_key_part

# mysql-test release mork
* FAIL=7
* funcs.out:Completed: Failed 1/309 tests, 99.68% were successful.
* funcs.out:Failing test(s): engines/funcs.ai_reset_by_truncate
* iuds.out:Completed: All 13 tests were successful.
* parts.out:Completed: Failed 2/41 tests, 95.12% were successful.
* parts.out:Failing test(s): parts.partition_mgm_lc1_tokudb parts.partition_mgm_lc0_tokudb
* rpl.out:Completed: All 59 tests were successful.
* tokudb.add_index.out:Completed: All 28 tests were successful.
* tokudb.alter_table.out:Completed: All 66 tests were successful.
* tokudb.bugs.out:Completed: Failed 3/98 tests, 96.94% were successful.
* tokudb.bugs.out:Failing test(s): tokudb.bugs.1872 tokudb.bugs.db768 tokudb.bugs.dict_leak_3518
* tokudb.out:Completed: Failed 1/233 tests, 99.57% were successful.
* tokudb.out:Failing test(s): tokudb.cluster_key_part

# mysql-test debug valgrind sebastian
* FAIL=2
* funcs.valgrind.out:valgrind_report                          w0 [ pass ]       
* funcs.valgrind.out:Completed: Failed 1/281 tests, 99.64% were successful.
* iuds.valgrind.out:valgrind_report                          w0 [ pass ]       
* iuds.valgrind.out:Completed: All 12 tests were successful.
* parts.valgrind.out:valgrind_report                          w0 [ pass ]       
* parts.valgrind.out:Completed: Failed 2/25 tests, 92.00% were successful.
* rpl.valgrind.out:valgrind_report                          w0 [ pass ]       
* rpl.valgrind.out:Completed: All 55 tests were successful.
* tokudb.add_index.valgrind.out:valgrind_report                          w0 [ pass ]       
* tokudb.add_index.valgrind.out:Completed: All 30 tests were successful.
* tokudb.alter_table.valgrind.out:valgrind_report                          w0 [ fail ]
* tokudb.alter_table.valgrind.out:Completed: Failed 1/67 tests, 98.51% were successful.
* tokudb.alter_table.valgrind.out:Failing test(s): valgrind_report
* tokudb.bugs.valgrind.out:valgrind_report                          w0 [ fail ]
* tokudb.bugs.valgrind.out:Completed: Failed 4/97 tests, 95.88% were successful.
* tokudb.bugs.valgrind.out:Failing test(s): tokudb.bugs.db768 tokudb.bugs.dict_leak_3518 tokudb.bugs.1872 valgrind_report
* tokudb.valgrind.out:valgrind_report                          w0 [ pass ]       
* tokudb.valgrind.out:Completed: Failed 1/219 tests, 99.54% were successful.

# sql-bench release mork
* PASS=54 sql-bench Percona-Server-5.6.23-rel72.0-tokudb-7.5.6-rc4-Linux.x86_64 mork.tokutek.com

# RQG
* TODO

# TPCH load and check release mork
* PASS tpch1G_tokudb Percona-Server-5.6.23-rel72.0-Linux.x86_64 mork.tokutek.com 1000000000
* PASS tpch10G_tokudb Percona-Server-5.6.23-rel72.0-Linux.x86_64 mork.tokutek.com 1000000000
* PASS tpch30G_tokudb Percona-Server-5.6.23-rel72.0-Linux.x86_64 mork.tokutek.com 1000000000

# ATC release mork
* PASS atc ontime Percona-Server-5.6.23-rel72.0-Linux.x86_64 mork.tokutek.com

# iibench + queries release mork
* PASS iibench 1000000000 iibench_tokudb Percona-Server-5.6.23-rel72.0-Linux.x86_64 mork.tokutek.com mork.tokutek.com

# fractal tree tests release lex6
* ctest
  * PASS drd/helgrind tests
* ctest ExperimentalMemCheck
  * PASS directory lock test
* stress tests
  * PASS 4 days

# Benchmarks release lex6
* RUNNING sysbench oltp 60 tables 4000000 rows 64 clients

# Backup
* tokudb-backup-0.16-percona-server-5.6.23 available
* TODO