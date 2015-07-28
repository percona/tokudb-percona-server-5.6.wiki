```
git clone -b 5.6 git@github.com:percona/percona-server percona-server-5.6
#git clone -b 5.6 https://github.com/percona/percona-server percona-server-5.6   # Alternative way of download
git clone git@github.com:Percona/tokudb-engine
ln -s ../../tokudb-engine/storage/tokudb percona-server-5.6/storage
git clone git@github.com:Percona/PerconaFT ft-index
ln -s ../../../ft-index tokudb-engine/storage/tokudb
mkdir percona-server-5.6-build
mkdir percona-server-5.6-install
cd percona-server-5.6-build
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../percona-server-5.6-install -DMYSQL_MAINTAINER_MODE=OFF ../percona-server-5.6
make install
```