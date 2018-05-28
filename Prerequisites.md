## Shared Prerequisites

* [Packer](https://www.packer.io/downloads.html) 1.2.3 or newer.
* [Vagrant](https://www.vagrantup.com/downloads.html) 2.1.1 or newer.
* You need to have the `openssl` and `gpg` command line tools installed.
* For macOS, install the `cdrtools` package to get the `mkisofs` tool. 
* For Linux, install `genisoimage`.

> **NOTE:** If you're using the [Homebrew](https://brew.sh) (and [Homebrew Cask](https://caskroom.github.io)) package manager on macOS, you can install all of these with `brew` and `brew cask`.

## Virtualization Software

You only need to install the virtualization software (and its dependencies) for the boxes you want to build. If you only care about VirtualBox, then only install the VirtualBox dependencies.

### VirtualBox

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads), for building the VirtualBox Vagrant box.
* [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest) plug-in to keep VirtualBox tools up-to-date.

### VMware for Desktop (Fusion or Workstation)

* [VMware Fusion](http://www.vmware.com/products/fusion) (macOS) for building the VMware Vagrant box.
* [VMware Workstation](http://www.vmware.com/products/workstation) (Windows/Linux) for building the VMware Vagrant box.
* [Vagrant Provider for VMware](https://www.vagrantup.com/docs/vmware/installation.html) plug-in to enable Vagrant to use VMware as a provider.

### Parallels Desktop (macOS)

* [Parallels Desktop](http://www.parallels.com/products/desktop/download/), for building the Parallels Vagrant box.
* [Parallels Virtualization SDK for Mac](http://www.parallels.com/download/pvsdk/) so that your Mac can talk to Parallels through Vagrant.
* [vagrant-parallels](http://parallels.github.io/vagrant-parallels/) plug-in to enable Vagrant to use Parallels as a provider.

## Recommended Vagrant Plugins

* [vagrant-cachier](http://fgrehm.viewdocs.io/vagrant-cachier/) plug-in to enable caching of `yum` packages.
* [vagrant-hostsupdater](https://github.com/cogitatio/vagrant-hostsupdater) plug-in to automatically updated your hosts file.
