###'Git' all of your sources
```
git clone -b 5.6 git@github.com:percona/percona-server percona-server
git clone git@github.com:percona/tokudb-engine tokudb-engine
git clone git@github.com:percona/PerconaFT ft-index
```
###Alternative way of download using https instead
```
git clone -b 5.6 https://github.com/percona/percona-server percona-server  
git clone https://github.com/percona/tokudb-engine tokudb-engine
git clone https://github.com/percona/perconaFT ft-index
```
###Set up symlinks so that tokudb-engine appears as a server storage engine and PerconaFT/ft-index appears as a part of tokudb-engine
```
ln -s ../../tokudb-engine/storage/tokudb percona-server/storage
ln -s ../../../ft-index tokudb-engine/storage/tokudb
```
###Do out-of-source build and install, installed server binaries will be in ./percona-server-install
```
mkdir percona-server-build
cd percona-server-build
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../percona-server-install -DMYSQL_MAINTAINER_MODE=OFF ../percona-server
make install # -j<num_cpus>
```
###See these links for testing and setup
[Install the TokuDB plugins](https://github.com/percona/tokudb-percona-server-5.6/wiki/Install-the-TokuDB-plugins)  
[Run MySQL tests with TokuDB](https://github.com/percona/tokudb-percona-server-5.6/wiki/Run-MySQL-tests-with-TokuDB)