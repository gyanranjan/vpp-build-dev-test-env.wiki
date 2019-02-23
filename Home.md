Welcome to the vpp-build-dev-test-env wiki!


Step 1>
cp -n ~/.m2/settings.xml{,.orig} ;  wget -q -O - https://raw.githubusercontent.com/opendaylight/odlparent/master/settings.xml > ~/.m2/settings.xml
sudo apt-get update

Step 2>
 sudo apt-get install python-ply  python-cffi 

Go To /home/<your host login name> and run the below steps

Step 3>
git clone https://gerrit.fd.io/r/vpp

git checkout tags/v18.10-rc2 -b v18.10-rc2

##Do not rin install-deps
**make  install-ext-deps build pkg-deb**

Step 4> 

echo "jvpp-ioamexport
jvpp-core
jvpp-gtpu
jvpp-ioamexport
jvpp-ioampot
jvpp-ioamtrace
jvpp-nat
jvpp-pppoe
jvpp-registry
jvpp-core
jvpp-ioamtrace
jvpp-nsh
jvpp-registry
jvpp-benchmark
jvpp-ioamexport
jvpp-ioampot
jvpp-benchmark
jvpp-acl" | xargs -I {}        mvn install:install-file -Dfile=`pwd`/build-root/build-vpp-native/japi/java/{}-18.10.jar  -DgroupId=io.fd.vpp -DartifactId={} -Dversion=18.10-SNAPSHOT  -Dpackaging=jar  | grep -B3 "FAILURE"  

step 4.5>
cd build-root
sudo dpkg -i *.deb

/etc/vpp/startup.conf disable dpdk

Step 5>
git clone https://gerrit.fd.io/r/honeycomb
git checkout tags/v1.18.10-RC1 -b v1.18.10-RC1
mvn install

step 6>
https://gerrit.fd.io/r/hc2vpp
git checkout tags/v1.18.10-RC1 -b v1.18.10-RC1
mvn install

Step7>
/etc/vpp/startup