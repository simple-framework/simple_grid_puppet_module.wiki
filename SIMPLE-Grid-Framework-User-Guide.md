# SIMPLE Grid Framework User Guide

## Installation

### Preparation of Nodes
1. Pick a config master node in your infrastructure. We will refer it as CM in the rest of the document. All the other nodes in your infrastructure on which you want to run grid services configured through the SIMPLE Grid framework are lightweight_component nodes of LC nodes.

1. Install puppetserver, puppet-agent, puppet-bolt ( Puppet 5 packages) on your CM node. For CentOS7 distributions, the commands would be:
```
rpm -ivh https://yum.puppetlabs.com/puppet5/puppet5-release-el-7.noarch.rpm
yum -y install puppetserver puppet-agent puppet-bolt
```

1. Install puppet-agent (Puppet 5) on all of your LC nodes. For CC7, the commands are:
```
rpm -ivh https://yum.puppetlabs.com/puppet5/puppet5-release-el-7.noarch.rpm
yum install puppet-agent
```
1. Make sure the packages openssh-server and openssh-clients are installed on your CM and LC machines

## Installation of Central Configuration Manager i.e. Simple Grid Puppet Module

1. Download the [simple grid puppet module]()on all of your nodes inside /etc/puppetlabs/code/environments/production/modules/

```
wget -P /tmp/simple_grid https://github.com/WLCG-Lightweight-Sites/simple_grid_puppet_module/archive/master.zip
```

Note: Once the module has been released on Puppet Forge, you can use ```puppet module install maany/simple-grid``` to automatically download and install the puppet module for you.

## Preparing a site level configuration file.

1. On the CM node, 