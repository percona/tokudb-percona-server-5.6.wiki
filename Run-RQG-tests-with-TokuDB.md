This wiki describes the process used to run RQG combinations tests against a build of TokuDB.  To run RQG tests, it is helpful to have an SSD with a large amount of disk space available.  RQG test results can be voluminous, especially if there are many crashes, since RQG will tar up and save the vardirs, which contain the core file taken at the time of the crash.  For the purposes of this example, the SSD drive is mounted as **/data.ssd**

1. cd to /data.ssd

2. bzr branch lp:randgen    (This will copy the framework to the system under test)

3. copy the TokuDB build tarball and extract it to /data.ssd as well, while making a note of the extracted directory as this will be the ```<basedir>``` in later configuration steps.

4. cd to /data.ssd/randgen/conf/percona_qa/5.6/

5. edit the 5.6.cc file and add the ```<basedir>``` parameter as shown:
```
'--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=15 --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=20 --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=1  --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=17 --mask-level=1 --validator=Transformer
     --basedir=/data.ssd/<basedir> --mysqld=--enforce-storage-engine=InnoDB',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=1  --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=13 --mask-level=1 --validator=Transformer
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz2 --threads=1  --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz2 --threads=11 --mask-level=1 --validator=Transformer
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz2 --threads=25 --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz2 --threads=8 --mask-level=1 --validator=Transformer
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz3 --threads=10 --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz3 --threads=15 --no-mask
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz2 --threads=15 --mask-level=1 --validator=Transformer
     --basedir=/data.ssd/<basedir>',
  '--grammar=conf/percona_qa/5.6/5.6.yy --gendata=conf/percona_qa/5.6/5.6.zz1 --threads=1  --no-mask
     --basedir=/data.ssd/<basedir>'
```
6. Edit the 5.6.sh file to accurately reflect the WORKDIR and RQG_DIR locations.  The WORKDIR is essentially the location where the RQG Runtime directory will be written.  Inside the qa directory, RQG will place a directory named with a six digit number.  This directory will contain all failing RQG trial logs and var directories.
```
# User settings
WORKDIR=/data.ssd/qa
RQG_DIR=/data.ssd/randgen
```
7. Open a screen session.  Running RQG in screen is useful as the trials can take a long time.

8. Run 5.6.sh (the STDOUT from this script will show you the progress of the trials as well as where the runtime directory is located.  As an example, the above WORKDIR might translate into /data.ssd/qa/548322 as the runtime directory).