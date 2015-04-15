The Percona Server build script inputs the Percona Server source from the percona-server-5.6 repo, and inputs the TokuDB source from the tokudb-engine, the ft-index, and the tokudb-percona-server-5.6 repos.  It stitches these repos together and runs the build-binary.sh to build the binary tarballs.

The build script outputs two tarballs: one tarball with the Percona Server binaries, and a second tarball with the TokuDB binaries. 

See [make.percona.server.with.tokudb.bash Percona-Server-5.6.23-72.1 tokudb-7.5.7-rc3 release](https://github.com/Tokutek/tokudb-percona-server-5.6/blob/master/make.percona.server.with.tokudb.bash)