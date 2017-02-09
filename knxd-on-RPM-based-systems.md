On RPM-based systems (RedHat, CentOS, Fedora, ...) it is possible to compile and install knxd. Here are some points to watch out for.

## Centos 7, RHEL 7 ##

Just use the provided specfile found in `rpm/knxd.spec`

## Centos 6, RHEL 6 ##

- You can only use the knxd-0.10.x releases, the compiler is too old on those systems to support more recent releases
- working spec file to build v0.10.x on RHEL 6/7 can be found here: https://github.com/mike-kfed/knxd/blob/stablerpm/rpm/knxd.elX.spec
- it is not advised to run knxd with usb devices on RHEL 6, because libusb is superancient and flaky
- **pthsem** is needed, download and compile pthsem-2.0.8

##Compiler environment##
You will need a working compiler environment with the required header files for some key components. Depending on which features you want to activate in knxd, some libraries may be needed. Typically, if you want to compile knxd with usb support, you will need libusb and its headers. These often have names that end with -devel.

Furthermore, you will need automake and libtool, as the make process for knxd needs these.

To download knxd, using git is the easiest way.

##Using bootstrap.sh##
Not yet tested

##Making RPMs##
The code to make RPMs can be called using the make RPM command. However, the master branch of early 2016 does not work yet, as some files are missing.

##Manual installation for systemd##
Whilst the RPM code is in the making, you can take these steps to set up a working systemd service:
* define a new group and user named knxd
* copy the systemd/knxd.socket and systemd/knxd.service to your systemd folder (e.g. /etc/systemd/system)
* use systemctl daemon-reload to refresh the systemd system with your changes
* copy the systemd/knxd.conf file to the /etc folder. Adapt it as needed. Ensure the KNXD_OPTS reflect the correct options you want to use.
* ensure the knxd binary is correctly installed.
* start first the socket, then the service.

##Tested on##
Please add here which RPM-based systems where knxd was compiled and installed, and whether it worked.
* Fedora 21, compiled and installed OK, USB connection does not work (Issue 126)
* CentOS 7, compiled and installed OK (stable branch)

##Steps to build your own on RHEL6##

```bash
# install needed tools
sudo yum -y install git rpm-build make gcc gcc-c++ libtool systemd-devel
# get, build and install pthsem
wget https://www.auto.tuwien.ac.at/~mkoegler/pth/pthsem_2.0.8.tar.gz
rpmbuild -ta pthsem_2.0.8.tar.gz
sudo rpm -i ~/rpmbuild/RPMS/x86_64/*.rpm
# get and build knxd rpm
git clone https://github.com/knxd/knxd.git
cd knxd
git checkout stable
mkdir -p rpm/{SRPMS,RPMS}
./bootstrap.sh
./configure
cd ..
cp -a knxd knxd-0.10.14
rm -rf knxd-0.10.14/.git
tar czf knxd/knxd-0.10.14.tar.gz knxd-0.10.14
rpmbuild -ba rpm/knxd.spec
sudo rpm -i rpm/RPMS/x86_64/knxd-0.10.14-0.x86_64.rpm
```

