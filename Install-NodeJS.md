```
$ curl -sL https://rpm.nodesource.com/setup_current.x | sudo bash -

## Installing the NodeSource Node.js 15.x repo...


## Inspecting system...

+ rpm -q --whatprovides redhat-release || rpm -q --whatprovides centos-release || rpm -q --whatprovides cloudlinux-release || rpm -q --whatprovides sl-release
+ uname -m

## Confirming "el7-x86_64" is supported...

+ curl -sLf -o /dev/null 'https://rpm.nodesource.com/pub_15.x/el/7/x86_64/nodesource-release-el7-1.noarch.rpm'

## Downloading release setup RPM...

+ mktemp
+ curl -sL -o '/tmp/tmp.wJfpmUdmMW' 'https://rpm.nodesource.com/pub_15.x/el/7/x86_64/nodesource-release-el7-1.noarch.rpm'

## Installing release setup RPM...

+ rpm -i --nosignature --force '/tmp/tmp.wJfpmUdmMW'

## Cleaning up...

+ rm -f '/tmp/tmp.wJfpmUdmMW'

## Checking for existing installations...

+ rpm -qa 'node|npm' | grep -v nodesource

## Run `sudo yum install -y nodejs` to install Node.js 15.x and npm.
## You may also need development tools to build native addons:
     sudo yum install gcc-c++ make
## To install the Yarn package manager, run:
     curl -sL https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
     sudo yum install yarn
```

For additional installs:
```
## New
$      sudo yum install gcc-c++ make
Loaded plugins: extras_suggestions, langpacks, priorities, update-motd
nodesource                                                                                                                                            | 2.5 kB  00:00:00
nodesource/x86_64/primary_db                                                                                                                          |  17 kB  00:00:00
Package 1:make-3.82-24.amzn2.x86_64 already installed and latest version
Resolving Dependencies
--> Running transaction check
---> Package gcc-c++.x86_64 0:7.3.1-12.amzn2 will be installed
--> Processing Dependency: gcc(x86-64) = 7.3.1-12.amzn2 for package: gcc-c++-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libmpfr.so.4()(64bit) for package: gcc-c++-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libmpc.so.3()(64bit) for package: gcc-c++-7.3.1-12.amzn2.x86_64
--> Running transaction check
---> Package gcc.x86_64 0:7.3.1-12.amzn2 will be installed
--> Processing Dependency: cpp = 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libsanitizer >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libquadmath >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libmpx >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libitm >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libcilkrts >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: libatomic >= 7.3.1-12.amzn2 for package: gcc-7.3.1-12.amzn2.x86_64
--> Processing Dependency: glibc-devel >= 2.2.90-12 for package: gcc-7.3.1-12.amzn2.x86_64
---> Package libmpc.x86_64 0:1.0.1-3.amzn2.0.2 will be installed
---> Package mpfr.x86_64 0:3.1.1-4.amzn2.0.2 will be installed
--> Running transaction check
---> Package cpp.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package glibc-devel.x86_64 0:2.26-39.amzn2 will be installed
--> Processing Dependency: glibc-headers = 2.26-39.amzn2 for package: glibc-devel-2.26-39.amzn2.x86_64
--> Processing Dependency: glibc-headers for package: glibc-devel-2.26-39.amzn2.x86_64
---> Package libatomic.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package libcilkrts.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package libitm.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package libmpx.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package libquadmath.x86_64 0:7.3.1-12.amzn2 will be installed
---> Package libsanitizer.x86_64 0:7.3.1-12.amzn2 will be installed
--> Running transaction check
---> Package glibc-headers.x86_64 0:2.26-39.amzn2 will be installed
--> Processing Dependency: kernel-headers >= 2.2.1 for package: glibc-headers-2.26-39.amzn2.x86_64
--> Processing Dependency: kernel-headers for package: glibc-headers-2.26-39.amzn2.x86_64
--> Running transaction check
---> Package kernel-headers.x86_64 0:4.14.209-160.339.amzn2 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=============================================================================================================================================================================
 Package                                   Arch                              Version                                             Repository                             Size
=============================================================================================================================================================================
Installing:
 gcc-c++                                   x86_64                            7.3.1-12.amzn2                                      amzn2-core                             13 M
Installing for dependencies:
 cpp                                       x86_64                            7.3.1-12.amzn2                                      amzn2-core                            9.2 M
 gcc                                       x86_64                            7.3.1-12.amzn2                                      amzn2-core                             22 M
 glibc-devel                               x86_64                            2.26-39.amzn2                                       amzn2-core                            990 k
 glibc-headers                             x86_64                            2.26-39.amzn2                                       amzn2-core                            511 k
 kernel-headers                            x86_64                            4.14.209-160.339.amzn2                              amzn2-core                            1.1 M
 libatomic                                 x86_64                            7.3.1-12.amzn2                                      amzn2-core                             46 k
 libcilkrts                                x86_64                            7.3.1-12.amzn2                                      amzn2-core                             85 k
 libitm                                    x86_64                            7.3.1-12.amzn2                                      amzn2-core                             84 k
 libmpc                                    x86_64                            1.0.1-3.amzn2.0.2                                   amzn2-core                             52 k
 libmpx                                    x86_64                            7.3.1-12.amzn2                                      amzn2-core                             51 k
 libquadmath                               x86_64                            7.3.1-12.amzn2                                      amzn2-core                            189 k
 libsanitizer                              x86_64                            7.3.1-12.amzn2                                      amzn2-core                            641 k
 mpfr                                      x86_64                            3.1.1-4.amzn2.0.2                                   amzn2-core                            208 k

Transaction Summary
=============================================================================================================================================================================
Install  1 Package (+13 Dependent packages)

Total download size: 48 M
Installed size: 135 M
Is this ok [y/d/N]: y
Downloading packages:
(1/14): cpp-7.3.1-12.amzn2.x86_64.rpm                                                                                                                 | 9.2 MB  00:00:00
(2/14): gcc-7.3.1-12.amzn2.x86_64.rpm                                                                                                                 |  22 MB  00:00:00
(3/14): gcc-c++-7.3.1-12.amzn2.x86_64.rpm                                                                                                             |  13 MB  00:00:00
(4/14): glibc-devel-2.26-39.amzn2.x86_64.rpm                                                                                                          | 990 kB  00:00:00
(5/14): glibc-headers-2.26-39.amzn2.x86_64.rpm                                                                                                        | 511 kB  00:00:00
(6/14): kernel-headers-4.14.209-160.339.amzn2.x86_64.rpm                                                                                              | 1.1 MB  00:00:00
(7/14): libatomic-7.3.1-12.amzn2.x86_64.rpm                                                                                                           |  46 kB  00:00:00
(8/14): libcilkrts-7.3.1-12.amzn2.x86_64.rpm                                                                                                          |  85 kB  00:00:00
(9/14): libitm-7.3.1-12.amzn2.x86_64.rpm                                                                                                              |  84 kB  00:00:00
(10/14): libmpc-1.0.1-3.amzn2.0.2.x86_64.rpm                                                                                                          |  52 kB  00:00:00
(11/14): libmpx-7.3.1-12.amzn2.x86_64.rpm                                                                                                             |  51 kB  00:00:00
(12/14): libquadmath-7.3.1-12.amzn2.x86_64.rpm                                                                                                        | 189 kB  00:00:00
(13/14): libsanitizer-7.3.1-12.amzn2.x86_64.rpm                                                                                                       | 641 kB  00:00:00
(14/14): mpfr-3.1.1-4.amzn2.0.2.x86_64.rpm                                                                                                            | 208 kB  00:00:00
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                         74 MB/s |  48 MB  00:00:00
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
Warning: RPMDB altered outside of yum.
  Installing : mpfr-3.1.1-4.amzn2.0.2.x86_64                                                                                                                            1/14
  Installing : libmpc-1.0.1-3.amzn2.0.2.x86_64                                                                                                                          2/14
  Installing : cpp-7.3.1-12.amzn2.x86_64                                                                                                                                3/14
  Installing : libquadmath-7.3.1-12.amzn2.x86_64                                                                                                                        4/14
  Installing : libmpx-7.3.1-12.amzn2.x86_64                                                                                                                             5/14
  Installing : libsanitizer-7.3.1-12.amzn2.x86_64                                                                                                                       6/14
  Installing : libatomic-7.3.1-12.amzn2.x86_64                                                                                                                          7/14
  Installing : kernel-headers-4.14.209-160.339.amzn2.x86_64                                                                                                             8/14
  Installing : glibc-headers-2.26-39.amzn2.x86_64                                                                                                                       9/14
  Installing : glibc-devel-2.26-39.amzn2.x86_64                                                                                                                        10/14
  Installing : libcilkrts-7.3.1-12.amzn2.x86_64                                                                                                                        11/14
  Installing : libitm-7.3.1-12.amzn2.x86_64                                                                                                                            12/14
  Installing : gcc-7.3.1-12.amzn2.x86_64                                                                                                                               13/14
  Installing : gcc-c++-7.3.1-12.amzn2.x86_64                                                                                                                           14/14
  Verifying  : libitm-7.3.1-12.amzn2.x86_64                                                                                                                             1/14
  Verifying  : glibc-headers-2.26-39.amzn2.x86_64                                                                                                                       2/14
  Verifying  : gcc-c++-7.3.1-12.amzn2.x86_64                                                                                                                            3/14
  Verifying  : libcilkrts-7.3.1-12.amzn2.x86_64                                                                                                                         4/14
  Verifying  : kernel-headers-4.14.209-160.339.amzn2.x86_64                                                                                                             5/14
  Verifying  : libatomic-7.3.1-12.amzn2.x86_64                                                                                                                          6/14
  Verifying  : glibc-devel-2.26-39.amzn2.x86_64                                                                                                                         7/14
  Verifying  : cpp-7.3.1-12.amzn2.x86_64                                                                                                                                8/14
  Verifying  : libmpc-1.0.1-3.amzn2.0.2.x86_64                                                                                                                          9/14
  Verifying  : gcc-7.3.1-12.amzn2.x86_64                                                                                                                               10/14
  Verifying  : mpfr-3.1.1-4.amzn2.0.2.x86_64                                                                                                                           11/14
  Verifying  : libsanitizer-7.3.1-12.amzn2.x86_64                                                                                                                      12/14
  Verifying  : libmpx-7.3.1-12.amzn2.x86_64                                                                                                                            13/14
  Verifying  : libquadmath-7.3.1-12.amzn2.x86_64                                                                                                                       14/14

Installed:
  gcc-c++.x86_64 0:7.3.1-12.amzn2

Dependency Installed:
  cpp.x86_64 0:7.3.1-12.amzn2                        gcc.x86_64 0:7.3.1-12.amzn2           glibc-devel.x86_64 0:2.26-39.amzn2      glibc-headers.x86_64 0:2.26-39.amzn2
  kernel-headers.x86_64 0:4.14.209-160.339.amzn2     libatomic.x86_64 0:7.3.1-12.amzn2     libcilkrts.x86_64 0:7.3.1-12.amzn2      libitm.x86_64 0:7.3.1-12.amzn2
  libmpc.x86_64 0:1.0.1-3.amzn2.0.2                  libmpx.x86_64 0:7.3.1-12.amzn2        libquadmath.x86_64 0:7.3.1-12.amzn2     libsanitizer.x86_64 0:7.3.1-12.amzn2
  mpfr.x86_64 0:3.1.1-4.amzn2.0.2

Complete!
```


Yarn install:
```
$ sudo yum install yarn
Loaded plugins: extras_suggestions, langpacks, priorities, update-motd
No package yarn available.
Error: Nothing to do
[ec2-user@ip-172-26-6-250 node-v14.15.4-linux-x64]$      curl -sL https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
[yarn]
name=Yarn Repository
baseurl=https://dl.yarnpkg.com/rpm/
enabled=1
gpgcheck=1
gpgkey=https://dl.yarnpkg.com/rpm/pubkey.gpg
[ec2-user@ip-172-26-6-250 node-v14.15.4-linux-x64]$ sudo yum install yarn
Loaded plugins: extras_suggestions, langpacks, priorities, update-motd
yarn                                                                                                                                                  | 2.9 kB  00:00:00
yarn/primary_db                                                                                                                                       |  22 kB  00:00:00
Resolving Dependencies
--> Running transaction check
---> Package yarn.noarch 0:1.22.5-1 will be installed
--> Processing Dependency: nodejs for package: yarn-1.22.5-1.noarch
--> Running transaction check
---> Package nodejs.x86_64 2:15.5.1-1nodesource will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=============================================================================================================================================================================
 Package                              Arch                                 Version                                            Repository                                Size
=============================================================================================================================================================================
Installing:
 yarn                                 noarch                               1.22.5-1                                           yarn                                     1.2 M
Installing for dependencies:
 nodejs                               x86_64                               2:15.5.1-1nodesource                               nodesource                                31 M

Transaction Summary
=============================================================================================================================================================================
Install  1 Package (+1 Dependent package)

Total download size: 32 M
Installed size: 90 M
Is this ok [y/d/N]: y
Downloading packages:
warning: /var/cache/yum/x86_64/2/yarn/packages/yarn-1.22.5-1.noarch.rpm: Header V4 RSA/SHA512 Signature, key ID 6963f07f: NOKEY
Public key for yarn-1.22.5-1.noarch.rpm is not installed
(1/2): yarn-1.22.5-1.noarch.rpm                                                                                                                       | 1.2 MB  00:00:00
warning: /var/cache/yum/x86_64/2/nodesource/packages/nodejs-15.5.1-1nodesource.x86_64.rpm: Header V4 RSA/SHA512 Signature, key ID 34fa74dd: NOKEY B/s |  24 MB  --:--:-- ETA
Public key for nodejs-15.5.1-1nodesource.x86_64.rpm is not installed
(2/2): nodejs-15.5.1-1nodesource.x86_64.rpm                                                                                                           |  31 MB  00:00:00
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                         55 MB/s |  32 MB  00:00:00
Retrieving key from file:///etc/pki/rpm-gpg/NODESOURCE-GPG-SIGNING-KEY-EL
Importing GPG key 0x34FA74DD:
 Userid     : "NodeSource <gpg-rpm@nodesource.com>"
 Fingerprint: 2e55 207a 95d9 944b 0cc9 3261 5ddb e8d4 34fa 74dd
 Package    : nodesource-release-el7-1.noarch (installed)
 From       : /etc/pki/rpm-gpg/NODESOURCE-GPG-SIGNING-KEY-EL
Is this ok [y/N]: y
Retrieving key from https://dl.yarnpkg.com/rpm/pubkey.gpg
Importing GPG key 0x6963F07F:
 Userid     : "Yarn RPM Packaging <yarn@dan.cx>"
 Fingerprint: 9a6f 73f3 4beb 7473 4d8c 6914 9cbb b558 6963 f07f
 From       : https://dl.yarnpkg.com/rpm/pubkey.gpg
Is this ok [y/N]: y
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : 2:nodejs-15.5.1-1nodesource.x86_64                                                                                                                        1/2
  Installing : yarn-1.22.5-1.noarch                                                                                                                                      2/2
  Verifying  : 2:nodejs-15.5.1-1nodesource.x86_64                                                                                                                        1/2
  Verifying  : yarn-1.22.5-1.noarch                                                                                                                                      2/2

Installed:
  yarn.noarch 0:1.22.5-1

Dependency Installed:
  nodejs.x86_64 2:15.5.1-1nodesource

Complete!

```