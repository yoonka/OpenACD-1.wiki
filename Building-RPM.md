Instructions were written for CentOS 5, but you should be able to build for other RPM-based platforms by making the necessary adjustments.

## Installing git
On a base CentOS system, install EPEL repository to get access to tools like git. Alternatively you can use rpmforge for install git.
```sh
rpm -Uvh http://download.fedora.redhat.com/pub/epel/5/i386/epel-release-5-4.noarch.rpm
yum install git
```

## Installing erlang version 13B04
CentOS 5 comes with version 12 and this is not a recent version enough. The sipXecs project builds a compatible version 
```sh
wget -O /etc/yum.repos.d/foo http://download.sipfoundry.org/pub/sipXecs/sipxecs-centos-snapshot.repo
yum install erlang
```

## Prerequisites
Tools need to build rpms
```sh
yum install make rpm-build
```

## Recommendation: non-root build user
It's best not to build as root user to catch subtle mistakes in build scripts and to keep you build environment stable. Here's how you can setup a build user.
```sh
adduser build
su - build
echo "%_topdir      $HOME/rpmbuild" >> ~/.rpmmacros
mkdir -p ~/rpmbuild/{BUILD,SOURCES,RPMS,SRPMS,SPECS}
```

## Building
Change working directory to root of the OpenACD source code directory and run
```sh
cd OpenACD
make rpm
```

## Tips/NOTES
If you have to modify any of the source in OpenACD to build, be sure to commit your changes otherwise they will not be put into tarball or RPM.


