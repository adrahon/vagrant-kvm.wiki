# Preparation

You need to install several packages before install vagrant-kvm.
It is recommended to use 64bit OS for host.

On precise, you need to install backported libvirt/qemu and most recent kernel.

```bash
apt-add-repository ppa:miurahr/vagrant
```

```bash
sudo apt-get install -y ruby2.0-dev
 ## NOTE qemu-bin should be installed before libvirt-bin
sudo apt-get install -y qemu qemu-kvm
sudo apt-get install -y libvirt-dev libvirt-bin
sudo apt-get install -y git gcc
sudo apt-get install -y nfs-kernel-server
sudo apt-get install -y bsdtar
sudo apt-get install -y libxml2-dev libxslt-dev
sudo apt-get install -qq redir
```