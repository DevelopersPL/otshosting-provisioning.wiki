This is a log output of cloud-init enabled machine from first boot.
Full system provisioning including TFS compilation takes less than 15 minutes.

```
chroot@test:/# cat /var/log/cloud-init-output.log 
Cloud-init v. 0.7.5 running 'init-local' at Thu, 20 Mar 2014 00:42:55 +0000. Up 0.35 seconds.
Cloud-init v. 0.7.5 running 'init' at Thu, 20 Mar 2014 00:42:56 +0000. Up 0.73 seconds.
ci-info: ++++++++++++++++++++++++++++++++++++++++++++Net device info++++++++++++++++++++++++++++++++++++++++++++
ci-info: +----------+------+---------------+-----------------+-------------------------------------------------+
ci-info: |  Device  |  Up  |    Address    |       Mask      |                    Hw-Address                   |
ci-info: +----------+------+---------------+-----------------+-------------------------------------------------+
ci-info: |    lo    | True |   127.0.0.1   |    255.0.0.0    |                        .                        |
ci-info: | venet0:0 | True | 176.31.82.126 | 255.255.255.255 | 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00 |
ci-info: |  venet0  | True |   127.0.0.2   | 255.255.255.255 | 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00 |
ci-info: +----------+------+---------------+-----------------+-------------------------------------------------+
ci-info: ++++++++++++++++++++++++++Route info+++++++++++++++++++++++++++
ci-info: +-------+-------------+---------+---------+-----------+-------+
ci-info: | Route | Destination | Gateway | Genmask | Interface | Flags |
ci-info: +-------+-------------+---------+---------+-----------+-------+
ci-info: |   0   |   0.0.0.0   | 0.0.0.0 | 0.0.0.0 |   venet0  |   U   |
ci-info: +-------+-------------+---------+---------+-----------+-------+
2014-03-20 00:43:51,550 - util.py[WARNING]: Running seed_random (<module 'cloudinit.config.cc_seed_random' from '/usr/lib/python2.7/dist-packages/cloudinit/config/cc_seed_random.pyc'>) failed
Generating public/private rsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_rsa_key.
Your public key has been saved in /etc/ssh/ssh_host_rsa_key.pub.
The key fingerprint is:
96:d0:f1:52:f3:1c:40:ec:f1:c4:d6:4e:64:9c:de:33 root@test
The key's randomart image is:
+--[ RSA 2048]----+
|        .o=o.+o. |
|       . +o++o=  |
|      . o..=o+ . |
|       . o. . oE.|
|        S       o|
|       .         |
|                 |
|                 |
|                 |
+-----------------+
Generating public/private dsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_dsa_key.
Your public key has been saved in /etc/ssh/ssh_host_dsa_key.pub.
The key fingerprint is:
ce:98:c3:95:63:37:41:f7:89:6f:11:af:98:64:d0:6a root@test
The key's randomart image is:
+--[ DSA 1024]----+
|          o.. .  |
|         . o.o + |
|          ..+ + .|
|         .E+ + o |
|        S.o o +  |
|     . B o . .   |
|      = o        |
|       .         |
|                 |
+-----------------+
Generating public/private ecdsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_ecdsa_key.
Your public key has been saved in /etc/ssh/ssh_host_ecdsa_key.pub.
The key fingerprint is:
76:02:d1:ee:7e:6a:f7:8e:e1:7f:fa:fc:44:ce:68:26 root@test
The key's randomart image is:
+--[ECDSA  256]---+
|      ..         |
|       ..        |
|      ..         |
|       ..        |
|       .S .     .|
|       ..o     = |
|       .  . E + +|
|        o.oo =.. |
|       ..+o+=+o..|
+-----------------+
Cloud-init v. 0.7.5 running 'modules:config' at Thu, 20 Mar 2014 00:43:52 +0000. Up 57.01 seconds.
Generating locales...
  en_US.UTF-8... up-to-date
Generation complete.
Ign http://mirror.ovh.net trusty InRelease
Ign http://mirror.ovh.net trusty-updates InRelease
Get:1 http://mirror.ovh.net trusty Release.gpg [933 B]
Hit http://mirror.ovh.net trusty-updates Release.gpg
Ign http://security.ubuntu.com trusty-security InRelease
Hit http://security.ubuntu.com trusty-security Release.gpg
Hit http://security.ubuntu.com trusty-security Release
Get:2 http://mirror.ovh.net trusty Release [58.5 kB]
Hit http://mirror.ovh.net trusty-updates Release
Get:3 http://security.ubuntu.com trusty-security/main Sources [14 B]
Get:4 http://security.ubuntu.com trusty-security/universe Sources [14 B]
Hit http://security.ubuntu.com trusty-security/main amd64 Packages
Get:5 http://mirror.ovh.net trusty/main Sources [1074 kB]
Hit http://security.ubuntu.com trusty-security/universe amd64 Packages
Hit http://security.ubuntu.com trusty-security/main Translation-en
Hit http://security.ubuntu.com trusty-security/universe Translation-en
Get:6 http://mirror.ovh.net trusty/universe Sources [6396 kB]
Get:7 http://mirror.ovh.net trusty/main amd64 Packages [1360 kB]
Get:8 http://mirror.ovh.net trusty/universe amd64 Packages [5859 kB]
Get:9 http://mirror.ovh.net trusty/main Translation-en [769 kB]
Get:10 http://mirror.ovh.net trusty/universe Translation-en [4046 kB]
Get:11 http://mirror.ovh.net trusty-updates/main Sources [14 B]
Get:12 http://mirror.ovh.net trusty-updates/universe Sources [14 B]
Hit http://mirror.ovh.net trusty-updates/main amd64 Packages
Hit http://mirror.ovh.net trusty-updates/universe amd64 Packages
Hit http://mirror.ovh.net trusty-updates/main Translation-en
Hit http://mirror.ovh.net trusty-updates/universe Translation-en
Fetched 19.6 MB in 5s (3848 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
The following packages were automatically installed and are no longer required:
  libfreetype6 os-prober
Use 'apt-get autoremove' to remove them.
The following packages will be upgraded:
  bc bsdutils byobu dosfstools language-selector-common libblkid1 libdb5.3
  libglib2.0-0 libglib2.0-data libldap-2.4-2 libmount1 libuuid1 mount
  python-apt python-apt-common python3-apt python3-distupgrade
  ubuntu-release-upgrader-core util-linux uuid-runtime
20 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
Need to get 3598 kB of archives.
After this operation, 32.8 kB of additional disk space will be used.
Get:1 http://mirror.ovh.net/ubuntu/ trusty/main mount amd64 2.20.1-5.1ubuntu17 [115 kB]
Get:2 http://mirror.ovh.net/ubuntu/ trusty/main util-linux amd64 2.20.1-5.1ubuntu17 [457 kB]
Get:3 http://mirror.ovh.net/ubuntu/ trusty/main bsdutils amd64 1:2.20.1-5.1ubuntu17 [33.9 kB]
Get:4 http://mirror.ovh.net/ubuntu/ trusty/main libuuid1 amd64 2.20.1-5.1ubuntu17 [11.0 kB]
Get:5 http://mirror.ovh.net/ubuntu/ trusty/main libblkid1 amd64 2.20.1-5.1ubuntu17 [62.5 kB]
Get:6 http://mirror.ovh.net/ubuntu/ trusty/main libdb5.3 amd64 5.3.28-3ubuntu2 [646 kB]
Get:7 http://mirror.ovh.net/ubuntu/ trusty/main libmount1 amd64 2.20.1-5.1ubuntu17 [60.2 kB]
Get:8 http://mirror.ovh.net/ubuntu/ trusty/main python-apt-common all 0.9.3.3ubuntu1 [16.8 kB]
Get:9 http://mirror.ovh.net/ubuntu/ trusty/main python3-apt amd64 0.9.3.3ubuntu1 [147 kB]
Get:10 http://mirror.ovh.net/ubuntu/ trusty/main language-selector-common all 0.124 [200 kB]
Get:11 http://mirror.ovh.net/ubuntu/ trusty/main libglib2.0-0 amd64 2.39.92-2 [1058 kB]
Get:12 http://mirror.ovh.net/ubuntu/ trusty/main libldap-2.4-2 amd64 2.4.31-1+nmu2ubuntu8 [154 kB]
Get:13 http://mirror.ovh.net/ubuntu/ trusty/main dosfstools amd64 3.0.26-1 [59.7 kB]
Get:14 http://mirror.ovh.net/ubuntu/ trusty/main libglib2.0-data all 2.39.92-2 [116 kB]
Get:15 http://mirror.ovh.net/ubuntu/ trusty/main ubuntu-release-upgrader-core all 1:0.218 [23.1 kB]
Get:16 http://mirror.ovh.net/ubuntu/ trusty/main python3-distupgrade all 1:0.218 [103 kB]
Get:17 http://mirror.ovh.net/ubuntu/ trusty/main uuid-runtime amd64 2.20.1-5.1ubuntu17 [12.3 kB]
Get:18 http://mirror.ovh.net/ubuntu/ trusty/main bc amd64 1.06.95-8ubuntu1 [82.2 kB]
Get:19 http://mirror.ovh.net/ubuntu/ trusty/main byobu all 5.76-0ubuntu1 [101 kB]
Get:20 http://mirror.ovh.net/ubuntu/ trusty/main python-apt amd64 0.9.3.3ubuntu1 [140 kB]
Preconfiguring packages ...
Fetched 3598 kB in 0s (4062 kB/s)
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../mount_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking mount (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Processing triggers for man-db (2.6.6-1) ...
Setting up mount (2.20.1-5.1ubuntu17) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../util-linux_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking util-linux (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Processing triggers for mime-support (3.54ubuntu1) ...
Processing triggers for man-db (2.6.6-1) ...
Processing triggers for install-info (5.2.0.dfsg.1-2) ...
Processing triggers for ureadahead (0.100.0-16) ...
Setting up util-linux (2.20.1-5.1ubuntu17) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../bsdutils_1%3a2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking bsdutils (1:2.20.1-5.1ubuntu17) over (1:2.20.1-5.1ubuntu16) ...
Processing triggers for man-db (2.6.6-1) ...
Setting up bsdutils (1:2.20.1-5.1ubuntu17) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../libuuid1_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking libuuid1:amd64 (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Setting up libuuid1:amd64 (2.20.1-5.1ubuntu17) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../libblkid1_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking libblkid1:amd64 (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Setting up libblkid1:amd64 (2.20.1-5.1ubuntu17) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../libdb5.3_5.3.28-3ubuntu2_amd64.deb ...
Unpacking libdb5.3:amd64 (5.3.28-3ubuntu2) over (5.3.28-3ubuntu1) ...
Setting up libdb5.3:amd64 (5.3.28-3ubuntu2) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../libmount1_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking libmount1:amd64 (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Setting up libmount1:amd64 (2.20.1-5.1ubuntu17) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../python-apt-common_0.9.3.3ubuntu1_all.deb ...
Unpacking python-apt-common (0.9.3.3ubuntu1) over (0.9.3.3) ...
Preparing to unpack .../python3-apt_0.9.3.3ubuntu1_amd64.deb ...
Unpacking python3-apt (0.9.3.3ubuntu1) over (0.9.3.3) ...
Preparing to unpack .../language-selector-common_0.124_all.deb ...
Unpacking language-selector-common (0.124) over (0.123) ...
Preparing to unpack .../libglib2.0-0_2.39.92-2_amd64.deb ...
Unpacking libglib2.0-0:amd64 (2.39.92-2) over (2.39.91-0ubuntu3) ...
Preparing to unpack .../libldap-2.4-2_2.4.31-1+nmu2ubuntu8_amd64.deb ...
Unpacking libldap-2.4-2:amd64 (2.4.31-1+nmu2ubuntu8) over (2.4.31-1+nmu2ubuntu5) ...
Preparing to unpack .../dosfstools_3.0.26-1_amd64.deb ...
Unpacking dosfstools (3.0.26-1) over (3.0.25-1) ...
Preparing to unpack .../libglib2.0-data_2.39.92-2_all.deb ...
Unpacking libglib2.0-data (2.39.92-2) over (2.39.91-0ubuntu3) ...
Preparing to unpack .../ubuntu-release-upgrader-core_1%3a0.218_all.deb ...
Unpacking ubuntu-release-upgrader-core (1:0.218) over (1:0.216.1) ...
Preparing to unpack .../python3-distupgrade_1%3a0.218_all.deb ...
Unpacking python3-distupgrade (1:0.218) over (1:0.216.1) ...
Preparing to unpack .../uuid-runtime_2.20.1-5.1ubuntu17_amd64.deb ...
Unpacking uuid-runtime (2.20.1-5.1ubuntu17) over (2.20.1-5.1ubuntu16) ...
Preparing to unpack .../bc_1.06.95-8ubuntu1_amd64.deb ...
Unpacking bc (1.06.95-8ubuntu1) over (1.06.95-8) ...
Preparing to unpack .../byobu_5.76-0ubuntu1_all.deb ...
Unpacking byobu (5.76-0ubuntu1) over (5.75-0ubuntu1) ...
Preparing to unpack .../python-apt_0.9.3.3ubuntu1_amd64.deb ...
Unpacking python-apt (0.9.3.3ubuntu1) over (0.9.3.3) ...
Processing triggers for man-db (2.6.6-1) ...
Processing triggers for install-info (5.2.0.dfsg.1-2) ...
Processing triggers for mime-support (3.54ubuntu1) ...
Setting up python-apt-common (0.9.3.3ubuntu1) ...
Setting up python3-apt (0.9.3.3ubuntu1) ...
Setting up language-selector-common (0.124) ...
Setting up libglib2.0-0:amd64 (2.39.92-2) ...
No schema files found: doing nothing.
Setting up libldap-2.4-2:amd64 (2.4.31-1+nmu2ubuntu8) ...
Setting up dosfstools (3.0.26-1) ...
Setting up libglib2.0-data (2.39.92-2) ...
Setting up python3-distupgrade (1:0.218) ...
Setting up ubuntu-release-upgrader-core (1:0.218) ...
Installing new version of config file /etc/update-motd.d/91-release-upgrade ...
Setting up uuid-runtime (2.20.1-5.1ubuntu17) ...
Setting up bc (1.06.95-8ubuntu1) ...
Setting up byobu (5.76-0ubuntu1) ...
Setting up python-apt (0.9.3.3ubuntu1) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
Cloud-init v. 0.7.5 running 'modules:final' at Thu, 20 Mar 2014 00:44:03 +0000. Up 68.04 seconds.
Ign http://mirror.ovh.net trusty InRelease
Ign http://mirror.ovh.net trusty-updates InRelease
Hit http://mirror.ovh.net trusty Release.gpg
Hit http://mirror.ovh.net trusty-updates Release.gpg
Hit http://mirror.ovh.net trusty Release
Hit http://mirror.ovh.net trusty-updates Release
Ign http://security.ubuntu.com trusty-security InRelease
Hit http://mirror.ovh.net trusty/main Sources
Hit http://mirror.ovh.net trusty/universe Sources
Hit http://mirror.ovh.net trusty/main amd64 Packages
Hit http://mirror.ovh.net trusty/universe amd64 Packages
Hit http://mirror.ovh.net trusty/main Translation-en
Hit http://mirror.ovh.net trusty/universe Translation-en
Hit http://mirror.ovh.net trusty-updates/main Sources
Hit http://mirror.ovh.net trusty-updates/universe Sources
Hit http://security.ubuntu.com trusty-security Release.gpg
Hit http://mirror.ovh.net trusty-updates/main amd64 Packages
Hit http://mirror.ovh.net trusty-updates/universe amd64 Packages
Hit http://mirror.ovh.net trusty-updates/main Translation-en
Hit http://mirror.ovh.net trusty-updates/universe Translation-en
Hit http://security.ubuntu.com trusty-security Release
Hit http://security.ubuntu.com trusty-security/main Sources
Hit http://security.ubuntu.com trusty-security/universe Sources
Hit http://security.ubuntu.com trusty-security/main amd64 Packages
Hit http://security.ubuntu.com trusty-security/universe amd64 Packages
Hit http://security.ubuntu.com trusty-security/main Translation-en
Hit http://security.ubuntu.com trusty-security/universe Translation-en
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
python-yaml is already the newest version.
software-properties-common is already the newest version.
The following packages were automatically installed and are no longer required:
  libfreetype6 os-prober
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  git git-man liberror-perl libgmp10 libjs-jquery python-crypto
  python-markupsafe
Suggested packages:
  git-daemon-run git-daemon-sysvinit git-doc git-el git-email git-gui gitk
  gitweb git-arch git-bzr git-cvs git-mediawiki git-svn javascript-common
  python-crypto-dbg python-crypto-doc python-jinja2-doc
The following NEW packages will be installed:
  git git-core git-man liberror-perl libgmp10 libjs-jquery python-crypto
  python-jinja2 python-markupsafe python-paramiko python-simplejson
  python-software-properties
0 upgraded, 12 newly installed, 0 to remove and 0 not upgraded.
Need to get 4168 kB of archives.
After this operation, 25.9 MB of additional disk space will be used.
Get:1 http://mirror.ovh.net/ubuntu/ trusty/main libgmp10 amd64 2:5.1.3+dfsg-1ubuntu1 [218 kB]
Get:2 http://mirror.ovh.net/ubuntu/ trusty/main liberror-perl all 0.17-1.1 [21.1 kB]
Get:3 http://mirror.ovh.net/ubuntu/ trusty/main git-man all 1:1.9.1-1 [698 kB]
Get:4 http://mirror.ovh.net/ubuntu/ trusty/main git amd64 1:1.9.1-1 [2555 kB]
Get:5 http://mirror.ovh.net/ubuntu/ trusty/main git-core all 1:1.9.1-1 [1452 B]
Get:6 http://mirror.ovh.net/ubuntu/ trusty/main libjs-jquery all 1.7.2+dfsg-2ubuntu1 [78.8 kB]
Get:7 http://mirror.ovh.net/ubuntu/ trusty/main python-crypto amd64 2.6.1-4 [240 kB]
Get:8 http://mirror.ovh.net/ubuntu/ trusty/main python-markupsafe amd64 0.18-1build1 [14.2 kB]
Get:9 http://mirror.ovh.net/ubuntu/ trusty/main python-jinja2 all 2.7.2-2 [161 kB]
Get:10 http://mirror.ovh.net/ubuntu/ trusty/main python-paramiko all 1.10.1-1git1build1 [106 kB]
Get:11 http://mirror.ovh.net/ubuntu/ trusty/main python-simplejson amd64 3.3.1-1ubuntu5 [54.7 kB]
Get:12 http://mirror.ovh.net/ubuntu/ trusty/universe python-software-properties all 0.92.34 [19.9 kB]
dpkg-preconfigure: unable to re-open stdin: No such file or directory
Fetched 4168 kB in 0s (7962 kB/s)
Selecting previously unselected package libgmp10:amd64.
(Reading database ... 24776 files and directories currently installed.)
Preparing to unpack .../libgmp10_2%3a5.1.3+dfsg-1ubuntu1_amd64.deb ...
Unpacking libgmp10:amd64 (2:5.1.3+dfsg-1ubuntu1) ...
Selecting previously unselected package liberror-perl.
Preparing to unpack .../liberror-perl_0.17-1.1_all.deb ...
Unpacking liberror-perl (0.17-1.1) ...
Selecting previously unselected package git-man.
Preparing to unpack .../git-man_1%3a1.9.1-1_all.deb ...
Unpacking git-man (1:1.9.1-1) ...
Selecting previously unselected package git.
Preparing to unpack .../git_1%3a1.9.1-1_amd64.deb ...
Unpacking git (1:1.9.1-1) ...
Selecting previously unselected package git-core.
Preparing to unpack .../git-core_1%3a1.9.1-1_all.deb ...
Unpacking git-core (1:1.9.1-1) ...
Selecting previously unselected package libjs-jquery.
Preparing to unpack .../libjs-jquery_1.7.2+dfsg-2ubuntu1_all.deb ...
Unpacking libjs-jquery (1.7.2+dfsg-2ubuntu1) ...
Selecting previously unselected package python-crypto.
Preparing to unpack .../python-crypto_2.6.1-4_amd64.deb ...
Unpacking python-crypto (2.6.1-4) ...
Selecting previously unselected package python-markupsafe.
Preparing to unpack .../python-markupsafe_0.18-1build1_amd64.deb ...
Unpacking python-markupsafe (0.18-1build1) ...
Selecting previously unselected package python-jinja2.
Preparing to unpack .../python-jinja2_2.7.2-2_all.deb ...
Unpacking python-jinja2 (2.7.2-2) ...
Selecting previously unselected package python-paramiko.
Preparing to unpack .../python-paramiko_1.10.1-1git1build1_all.deb ...
Unpacking python-paramiko (1.10.1-1git1build1) ...
Selecting previously unselected package python-simplejson.
Preparing to unpack .../python-simplejson_3.3.1-1ubuntu5_amd64.deb ...
Unpacking python-simplejson (3.3.1-1ubuntu5) ...
Selecting previously unselected package python-software-properties.
Preparing to unpack .../python-software-properties_0.92.34_all.deb ...
Unpacking python-software-properties (0.92.34) ...
Processing triggers for man-db (2.6.6-1) ...
Setting up libgmp10:amd64 (2:5.1.3+dfsg-1ubuntu1) ...
Setting up liberror-perl (0.17-1.1) ...
Setting up git-man (1:1.9.1-1) ...
Setting up git (1:1.9.1-1) ...
Setting up git-core (1:1.9.1-1) ...
Setting up libjs-jquery (1.7.2+dfsg-2ubuntu1) ...
Setting up python-crypto (2.6.1-4) ...
Setting up python-markupsafe (0.18-1build1) ...
Setting up python-jinja2 (2.7.2-2) ...
Setting up python-paramiko (1.10.1-1git1build1) ...
Setting up python-simplejson (3.3.1-1ubuntu5) ...
Setting up python-software-properties (0.92.34) ...
Processing triggers for libc-bin (2.19-0ubuntu2) ...
gpg: keyring `/tmp/tmp1sf44gat/secring.gpg' created
gpg: keyring `/tmp/tmp1sf44gat/pubring.gpg' created
gpg: requesting key 5504681D from hkp server keyserver.ubuntu.com
gpg: /tmp/tmp1sf44gat/trustdb.gpg: trustdb created
gpg: key 5504681D: public key "Launchpad PPA for Rodney Quillo" imported
gpg: Total number processed: 1
gpg:               imported: 1  (RSA: 1)
OK
Ign http://mirror.ovh.net trusty InRelease
Ign http://mirror.ovh.net trusty-updates InRelease
Hit http://mirror.ovh.net trusty Release.gpg
Hit http://mirror.ovh.net trusty-updates Release.gpg
Hit http://mirror.ovh.net trusty Release
Hit http://mirror.ovh.net trusty-updates Release
Ign http://ppa.launchpad.net trusty InRelease
Hit http://mirror.ovh.net trusty/main Sources
Hit http://mirror.ovh.net trusty/universe Sources
Hit http://mirror.ovh.net trusty/main amd64 Packages
Hit http://mirror.ovh.net trusty/universe amd64 Packages
Hit http://mirror.ovh.net trusty/main Translation-en
Hit http://mirror.ovh.net trusty/universe Translation-en
Hit http://mirror.ovh.net trusty-updates/main Sources
Hit http://mirror.ovh.net trusty-updates/universe Sources
Hit http://mirror.ovh.net trusty-updates/main amd64 Packages
Hit http://mirror.ovh.net trusty-updates/universe amd64 Packages
Hit http://mirror.ovh.net trusty-updates/main Translation-en
Hit http://mirror.ovh.net trusty-updates/universe Translation-en
Get:1 http://ppa.launchpad.net trusty Release.gpg [316 B]
Get:2 http://ppa.launchpad.net trusty Release [14.0 kB]
Get:3 http://ppa.launchpad.net trusty/main amd64 Packages [587 B]
Ign http://ppa.launchpad.net trusty/main Translation-en
Ign http://security.ubuntu.com trusty-security InRelease
Hit http://security.ubuntu.com trusty-security Release.gpg
Hit http://security.ubuntu.com trusty-security Release
Hit http://security.ubuntu.com trusty-security/main Sources
Hit http://security.ubuntu.com trusty-security/universe Sources
Hit http://security.ubuntu.com trusty-security/main amd64 Packages
Hit http://security.ubuntu.com trusty-security/universe amd64 Packages
Hit http://security.ubuntu.com trusty-security/main Translation-en
Hit http://security.ubuntu.com trusty-security/universe Translation-en
Fetched 14.9 kB in 5s (2946 B/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
The following packages were automatically installed and are no longer required:
  libfreetype6 os-prober
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  python-httplib2 python-support sshpass
The following NEW packages will be installed:
  ansible python-httplib2 python-support sshpass
0 upgraded, 4 newly installed, 0 to remove and 0 not upgraded.
Need to get 479 kB of archives.
After this operation, 3101 kB of additional disk space will be used.
Get:1 http://mirror.ovh.net/ubuntu/ trusty/universe python-support all 1.0.15 [26.7 kB]
Get:2 http://mirror.ovh.net/ubuntu/ trusty/main python-httplib2 all 0.8-2build1 [35.4 kB]
Get:3 http://ppa.launchpad.net/rquillo/ansible/ubuntu/ trusty/main ansible all 1.5.3-trusty-unstable-ppa2 [407 kB]
Get:4 http://mirror.ovh.net/ubuntu/ trusty/universe sshpass amd64 1.05-1 [10.5 kB]
dpkg-preconfigure: unable to re-open stdin: No such file or directory
Fetched 479 kB in 0s (4023 kB/s)
Selecting previously unselected package python-support.
(Reading database ... 25904 files and directories currently installed.)
Preparing to unpack .../python-support_1.0.15_all.deb ...
Unpacking python-support (1.0.15) ...
Selecting previously unselected package python-httplib2.
Preparing to unpack .../python-httplib2_0.8-2build1_all.deb ...
Unpacking python-httplib2 (0.8-2build1) ...
Selecting previously unselected package sshpass.
Preparing to unpack .../sshpass_1.05-1_amd64.deb ...
Unpacking sshpass (1.05-1) ...
Selecting previously unselected package ansible.
Preparing to unpack .../ansible_1.5.3-trusty-unstable-ppa2_all.deb ...
Unpacking ansible (1.5.3-trusty-unstable-ppa2) ...
Processing triggers for man-db (2.6.6-1) ...
Setting up python-support (1.0.15) ...
Setting up python-httplib2 (0.8-2build1) ...
Setting up sshpass (1.05-1) ...
Setting up ansible (1.5.3-trusty-unstable-ppa2) ...
Processing triggers for python-support (1.0.15) ...
Starting ansible-pull at 2014-03-20 00:45:10
localhost | success >> {
    "after": "5c2dd63f0f3814df48c8f5cfcc44b358fd485c8c", 
    "before": null, 
    "changed": true
}


PLAY [all] ******************************************************************** 

GATHERING FACTS *************************************************************** 
ok: [localhost]

TASK: [Upgrade whole system] ************************************************** 
ok: [localhost]

TASK: [Install admin essentials] ********************************************** 
changed: [localhost] => (item=mc,htop)

TASK: [Create otsmanager system user] ***************************************** 
ok: [localhost]

TASK: [Create upstart config directory for otsmanager] ************************ 
changed: [localhost]

TASK: [Install upstart session job for TFS for otsmanager] ******************** 
changed: [localhost]

TASK: [Disable upstart session job for TFS for otsmanager] ******************** 
changed: [localhost]

TASK: [Install upstart session runner 1] ************************************** 
changed: [localhost]

TASK: [Install upstart session runner 2] ************************************** 
changed: [localhost]

TASK: [Start upstart session] ************************************************* 
changed: [localhost]

TASK: [Install Mysql Server package] ****************************************** 
changed: [localhost] => (item=mysql-server,python-mysqldb)

TASK: [Start Mysql Service] *************************************************** 
ok: [localhost]

TASK: [Generate random MySQL root password] *********************************** 
changed: [localhost]

TASK: [Set MySQL root password (localhost)] *********************************** 
changed: [localhost]

TASK: [Save MySQL root password] ********************************************** 
changed: [localhost]

TASK: [Save MySQL root password (for otsmanager)] ***************************** 
changed: [localhost]

TASK: [Set MySQL root password (%)] ******************************************* 
changed: [localhost]

TASK: [Delete MySQL root accounts we don't want] ****************************** 
changed: [localhost] => (item=127.0.0.1)
changed: [localhost] => (item=::1)

TASK: [Ensure anonymous MySQL users are not in the database] ****************** 
ok: [localhost] => (item=localhost)
ok: [localhost] => (item=127.0.0.1)

TASK: [Delete MySQL test database] ******************************************** 
ok: [localhost]

TASK: [Install php5-fpm] ****************************************************** 
changed: [localhost] => (item=php5-fpm,php5-apcu,php5-mysqlnd,php5-json,php5-cli)

TASK: [Set php.ini display_errors] ******************************************** 
changed: [localhost]

TASK: [Set php.ini default_timezone] ****************************************** 
changed: [localhost]

TASK: [Set php.ini upload_max_filesize] *************************************** 
changed: [localhost]

TASK: [Set php.ini post_max_size] ********************************************* 
changed: [localhost]

TASK: [Copy php5-fpm configuration] ******************************************* 
changed: [localhost]

TASK: [Start php5-fpm Service] ************************************************ 
ok: [localhost]

TASK: [Install nginx] ********************************************************* 
changed: [localhost]

TASK: [Copy nginx configuration for default vhost] **************************** 
changed: [localhost]

TASK: [Start nginx Service] *************************************************** 
ok: [localhost]

TASK: [Install composer] ****************************************************** 
changed: [localhost]

TASK: [git repo=https://github.com/DevelopersPL/DevAAC.git dest=/home/otsmanager/www] *** 
changed: [localhost]

TASK: [Install requirements with composer] ************************************ 
changed: [localhost]

TASK: [Copy config.php] ******************************************************* 
changed: [localhost]

TASK: [Chown for otsmanager] ************************************************** 
changed: [localhost]

TASK: [Install packages needed to compile TFS] ******************************** 
changed: [localhost] => (item=git,cmake,build-essential,libgmp3-dev,libmysqlclient-dev,libboost-system-dev,libluajit-5.1-dev)

TASK: [Download latest TFS from git] ****************************************** 
changed: [localhost]

TASK: [Generate random MySQL password] **************************************** 
changed: [localhost]

TASK: [Create database user for TFS] ****************************************** 
changed: [localhost]

TASK: [Create database for TFS] *********************************************** 
changed: [localhost]

TASK: [Import database for TFS] *********************************************** 
changed: [localhost]

TASK: [Put password for database in config.lua] ******************************* 
changed: [localhost]

TASK: [Create build directory] ************************************************ 
changed: [localhost]

TASK: [Cmake forgottenserver source] ****************************************** 
changed: [localhost]

TASK: [Compile forgottenserver source] **************************************** 
changed: [localhost]

TASK: [Chown for otsmanager] ************************************************** 
changed: [localhost]

TASK: [Create public_html directory] ****************************************** 
ok: [localhost]

NOTIFIED: [restart nginx] ***************************************************** 
changed: [localhost]

NOTIFIED: [restart php5-fpm] ************************************************** 
changed: [localhost]

PLAY RECAP ******************************************************************** 
localhost                  : ok=49   changed=40   unreachable=0    failed=0   

ci-info: no authorized ssh keys fingerprints found for user otsmanager.
The system is finally up, after 831.62 seconds
```