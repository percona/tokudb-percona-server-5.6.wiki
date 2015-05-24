## Percona Server Blueprints
[Percona uses launchpad for source control](https://launchpad.net/percona-server).  Since Percona tracks feature requests using blueprints on launchpad, we created a sequence of blueprints that describe changes to the Percona code to support TokuDB.

## [Blueprint Summary](https://blueprints.launchpad.net/percona-server/+spec/tokudb-server-support) and other patches

[Multiple XA Storage Engines](https://blueprints.launchpad.net/percona-server/+spec/multiple-xa-storage-engines)

[Multiple Clustering Keys](https://blueprints.launchpad.net/percona-server/+spec/multiple-clustering-keys)

[Multiple Clustering Keys and the Query Optimizer](https://blueprints.launchpad.net/percona-server/+spec/multiple-clustering-keys-query-opt)

[Jemalloc](https://blueprints.launchpad.net/percona-server/+spec/mtr-valgrind-statically-linked-jemalloc) (Implemented with LD_PRELOAD in mysqld_safe)

[Prepare index and range scans](https://blueprints.launchpad.net/percona-server/+spec/prepare-index-range-scan)

[Support TokuDB compression algorithms](https://blueprints.launchpad.net/percona-server/+spec/support-tokudb-compression-algorithms)

[Run SQL bench on TokuDB](https://blueprints.launchpad.net/percona-server/+spec/run-sql-bench-on-tokudb)

Run MySQL tests on TokuDB.

[Define DB_TYPE_TOKUDB because dynamic plugins in MySQL have too many bugs.](https://github.com/Tokutek/tokudb-engine/wiki/Patch-to-define-DB_TYPE_TOKUDB)

[Hot optimize table](https://blueprints.launchpad.net/percona-server/+spec/allow-writes-during-table-optimization) implemented as alter table recreate table in the TokuDB storage engine.

[Read free replication for TokuDB](https://blueprints.launchpad.net/percona-server/+spec/rfr-tokudb)

## [Blueprints in progress](https://blueprints.launchpad.net/percona-server?searchtext=tokudb)

[Auto increment any key part](https://blueprints.launchpad.net/percona-server/+spec/tokudb-auto-increment) 

[Offload upserts to the storage engine](https://blueprints.launchpad.net/percona-server/+spec/tokudb-offload-upserts)