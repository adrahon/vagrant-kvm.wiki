## Preparation

You need to install several packages before install vagrant-kvm.
It is recommended to use 64bit OS for host.

On precise, you need to install backported libvirt/qemu and most recent kernel.

You can use Personal Package Archive(PPA) with running following as root.
```bash
apt-add-repository ppa:miurahr/vagrant
apt-get update
```

There is an issue which causes libvirt error with older kernel.
https://bugs.launchpad.net/apparmor/+bug/1236455
https://github.com/adrahon/vagrant-kvm/issues/130#issuecomment-33306527

For precise (12.04.02 LTS) and saucy, there is a tested kernel package `http://packages.ubuntu.com/precise/linux-image-3.11.0-15-generic`.

```bash
apt-get install linux-image-3.11.0-15-generic
```

Installation of dependency packages.

```bash
apt-get install -y ruby2.0-dev
 ## NOTE qemu-bin should be installed before libvirt-bin
apt-get install -y qemu qemu-kvm
apt-get install -y libvirt-dev libvirt-bin
apt-get install -y git gcc
apt-get install -y nfs-kernel-server
apt-get install -y bsdtar
apt-get install -y libxml2-dev libxslt-dev
apt-get install -y redir
```

You may need to reboot after installation of dependency packages.

## install vagrant

There is an ubuntu/debian package that can be downloaded from vagrantup.com.

## install vagrant-kvm

```bash
vagrant plugin install vagrant-kvm
```

or to test development version,

```bash
git clone https://github.com/adrahon/vagrant-kvm.git
cd vagrant-kvm
gem build vagrant-kvm.gemspec
vagrant plugin install vagrant-kvm-0.1.4.gem
```

