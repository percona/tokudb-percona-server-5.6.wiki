## Fractal tree unit tests
* [Run fractal tree unit tests](https://github.com/Tokutek/ft-index/wiki/Fractal-tree-unit-tests)
* Duration: 20 minutes on a 16 core machine
* Duration with valgrind: 4 hours on a 16 core machine

## Fractal tree code coverage

## Fractal tree stress tests
* [Run fractal tree stress tests](https://github.com/Tokutek/ft-index/wiki/Fractal-tree-stress-tests)
* Duration: currently unlimited

## TokuDB storage engine unit tests
* [Run the TokuDB storage engine unit tests](https://github.com/Tokutek/tokudb-engine/wiki/TokuDB-storage-engine-tests)
* Duration: 8 hours

## TokuDB MySQL tests
* [[Run TokuDB MySQL tests|Run-MySQL-tests-with-TokuDB]]
* Duration: 3 hours on an 8 core machine
* Duration with valgrind: 4 hours on an 8 core machine

## sql-bench
* [[Run sql bench tests with TokuDB|Run-SQL-bench-tests-with-TokuDB]]
* Duration: about 2.5 hours

## Various TPCH table loads with data and table verification
This test loads a TPC-H database with a given scale factor into TokuDB and verifies that the data is correct by comparing with a good copy of the data.  The test also verifies that fractal trees by running 'check table' on the various TokuDB tables.
* [Load various TPCH databases with data and table verification](https://github.com/Tokutek/tokudb-engine/wiki/TPC-H-load-and-check-test)
* Duration 1G: 5 minutes
* Duration 10G: 39 minutes
* Duration 30G: 2 hours

## iibench inserts + queries with table verification
* [](https://github.com/Tokutek/tokudb-engine/wiki/TPC-H-load-and-check-test)
* Duration: 24 hours on a big machine

## Benchmarks

## Hot Backup Unit Tests
* [Run the hot backup unit tests](https://github.com/Tokutek/tokudb-engine/wiki/Hot-backup-unit-tests)
* Duration: 8 hours on an 8 core machine

## Hot Backup
