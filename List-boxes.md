### 64-bit KVM/QEMU Images

| Image Name   | Extras      | Synced Folders(*1) | URL (right-click and copy link address) | Size  | Maintainer |
|:-------------|:------------|:--------------|:----------------------------------------|:-----:|:-----------|
| **Ubuntu 14.04 "Trusty"** | Ruby 2.0.0, Python 2.7.6/3.4.0, gem, Puppet 3.5.1, Chef 11.12.2 | 9p, nfs, rsync | [trusty64-kvm-20140418.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/trusty64-kvm-20140418.box) | 533.1MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |
| **Ubuntu 12.04.2 "Precise"** | Ruby 1.8.7, Puppet 2.7.11 | 9p, nfs, rsync | [precise64-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/precise64-kvm.box) | 390.7MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm) |
| **CentOS 6.5** (9p ready) | Ruby 1.8.7, gem, Puppet 3.4.3, Chef 11.12.2 | 9p, nfs, rsync | [centos-6-amd64-kvm-20140415.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/centos-6-amd64-kvm-20140415.box) | 551.6MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |
| **CentOS 6.4**  | Ruby 1.8.7, gem, Puppet 3.1.1, Chef 11.4.4 | nfs,rsync | [centos6.4-amd64-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/centos6.4-amd64-kvm.box)  | 461.4MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm)|
| **Fedora 20**  | Ruby 2.0.0, gem, Puppet 3.4.2, Chef 11.12.2 | 9p, nfs, rsync | [fedora20-amd64-kvm-20140413.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/fedora20-amd64-kvm-20140413.box) | 453.3MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |
| **Fedora 20** (plain) | (none) | 9p, nfs, rsync | [fedora20-amd64-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/fedora20-amd64-kvm.box) | 370MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm) |
| **Fedora 19** | Ruby 2.0.0, gem, Puppet 3.2.3 | 9p, nfs (rsync will stall) | [fedora19-amd64-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/fedora19-amd64-kvm.box) | 478.1MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm) |
| **Fedora 18** | Ruby 1.9.3, gem, Puppet 3.1.1, Chef 11.4.0 | 9p, nfs, rsync | [fedora18-amd64-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/fedora18-amd64-kvm.box) | 800MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm) |
| **CoreOS 197.0.0** | Docker 0.7.5 | nfs(*2) | [core-197.0.0-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/core-197.0.0-kvm.box) | 152MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm) |
| **Arch Linux 2014-04** | (none) | 9p, nfs, rsync | [arch-linux-amd64-kvm-20140412.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/arch-linux-amd64-kvm-20140412.box) | 590.4MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |

**NOTES**:
- 1: Synced folder type **9p** is only available in development version of vagrant-kvm.
- 2: CoreOS box will require specific options to enable an nfs synced folder. See [coreos-vagrant#shared-folder-setup](https://github.com/coreos/coreos-vagrant#shared-folder-setup) for these options.


### Old Images (64-bit KVM/QEMU)

| Image Name   | Extras      | Synced Folders | URL (right-click and copy link address) | Size  | Maintainer |
|:-------------|:------------|:--------------|:----------------------------------------|:-----:|:-----------|
| **Ubuntu 14.04 "Trusty"** (Beta2) | Ruby 2.0.0, Python 2.7.6/3.4.0, gem, Puppet 3.4.3, Chef 11.12.2 | 9p, nfs, rsync | [trusty64-beta2-kvm-20140413.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/trusty64-beta2-kvm-20140413.box) | 592.8MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |
| **Ubuntu 14.04 "Trusty"** (Snapshot 2014.01.27) | Ruby 1.9.3, Python 2.7.6/3.3.3, gem, Puppet 3.4.2, Chef 11.8.2 | 9p, nfs, rsync | [trusty64_kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/trusty64_kvm.box) | 369MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm)
| **CentOS 6.5** (nfs, rsync only) | Ruby 1.8.7, gem, Puppet 3.4.3, Chef 11.12.2 | nfs, rsync | [centos-6-amd64-kvm-20140413.box](https://vagrant-kvm-boxes-si.s3.amazonaws.com/centos-6-amd64-kvm-20140413.box) | 506.1MB | [tatsuya6502](https://github.com/tatsuya6502/veewee-definitions) |
| **Arch Linux 2013-08** | (none) | 9p, nfs, rsync | [archlinux-kvm.box](https://vagrant-kvm-boxes.s3.amazonaws.com/archlinux-kvm.box) | 657.6MB | [vagrant-kvm project](https://github.com/adrahon/vagrant-kvm)
