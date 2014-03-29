## Development Environment

There are several reference environment for development base.

1. Ubuntu Precise(12.04) 64bit + [vagrant ppa](http://launchpad.net/~miurahr/+archive/vagrant)

1. Ubuntu Trusty 64bit

1. Fedora 19

1. Fedora 20

We provides Vagrant boxes for development and test
You can use it through Vagrantfile provided in `spec` directory.
* [Ubuntu reference Vagrantfile](https://github.com/adrahon/vagrant-kvm/blob/master/spec/Vagrantfile)
* [Fedora reference Vagrantfile](https://github.com/adrahon/vagrant-kvm/blob/master/spec/fedora/Vagrantfile)

You are recommended to use these Vagrantfile to make development environment.

### requirements for development

* libvirt
* git
* nfs-utils
* bsdtar
* redir
* gcc
* make
* rubygem-rake
* ruby-devel
* ruby 2.0
* libxml2-devel
* libxslt-devel
* ruby-libvirt ruby gems


## Tests

We use Rspec and Travis-CI for continous integration and unit test.

Tests are located in `spec` directory.
Every PR should be tested and passes Travis-CI test before merging.

## Milestones and versions

### Milestones
We set milestones for future releases. Vagrant-KVM is under active development and still in development status. The next several milestones are targeted to implement new features such as support of new vagrant versions, multi-vm support, virtfs support, and so on.

### Versions

We use (major).(minor).(patchlevel) versioning.
In development status, major version is 0.
When Implementing major features, we increment minor version such as 0.2.0.

When it reaches beta status, it may be 0.9.x.

When it reaches production status, it become 1.0.0.

Before 0.9.x, APIs, configuration parameters and other behaviors will be changed without caution or migration pass.

## Related projects

Vagrant-KVM is a provider for KVM on Linux platform.
There are a similar project and related projects with vagrant-kvm.

1. vagrant-libvirt

vagrant-libvirt is a provider for libvirt and kvm, xen and other visualization platforms.
some developers are contributed to both project and  exchange ideas and codes each other. 

1.  vagrant-mutate

Vagrant-mutate is a command plugin to convert box images for another provider.
Vagrant-kvm has a feature to convert in 0.1.4 and before, but now, 0.1.5 and after, deprecated and users are recommended to use vagrant-mutate.

1. sahara

sahara is a command plugin to make snapshot.
It was proposed to support vagrant-kvm with sahara, and waiting confirmation of other developers, you.



## Contribution Guidelines