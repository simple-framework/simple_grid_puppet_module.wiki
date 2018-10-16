After run your r10k script at first time:

```
cd /etc/puppetlabs/code/environments/module_XX

git submodule update --init --recursive

cd /etc/puppetlabs/code/environments/module_10/site/simple_grid

git remote -v

git remote set-url origin https://github.com/ejr004/simple_grid_puppet_module

git checkout -b issue_10

git pull origin issue_10

```

Now we create External node Classifier (ENC)

```
[root@puppet-server simple_grid]# touch /enc.sh
[root@puppet-server simple_grid]# chmod +x /enc.sh
[root@puppet-server simple_grid]# chown puppet /enc.sh
[root@puppet-server simple_grid]# vim /enc.sh
[root@puppet-server simple_grid]# /./enc.sh

```
Edit ./enc.sh
```
#!/bin/bash
echo "---"
echo "classes:"
if [ "$1" = "$(hostname -f)" ]
then
        echo "   - role::puppet_master"
else
        echo "   - role::cream_ce"
fi
exit 0
```

And add this line to /etc/puppetlabs/puppet/puppet.conf

```
node_terminus = exec
external_nodes = /enc.sh

[agent]
server =  puppet-server.cern.ch
```

Restart puppet server

```
systemctl restart puppetserver
```

ENC and ENV
```
 vim r10k/r10k.yaml
  429  r10k deploy environment -p
  430  ls
  431  cd code/
  432  ls
  433  cd environments/
  434  ls
  435  cd master/
  436  ls
  437  cd site/simple_grid/
  438  ls
  439  cd -
  440  git submodule --help
  441  git submodule status
  442  ls
  443  vim .gitmodules
  444  git submodule sync
  445  vim .gitmodules
  446  git submodule update --init --recursive
  447  cd site/simple_grid/
  448  ls
  449  git status
  450  git remote -v
  451  git checkout master
  452  git branch -v
  453  git fetch origin
  454  git fetch
  455  git checkout -b issue_10
  456  git pull origin issue_10
  457  git log --oneline
```


Reference:
https://puppet.com/docs/pe/2017.2/r_n_p_full_example.html