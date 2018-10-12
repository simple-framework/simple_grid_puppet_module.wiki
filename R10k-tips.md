After run your r10k script at first time:

```
/etc/puppetlabs/code/environments/module_XX

git submodule update --init --recursive

/etc/puppetlabs/code/environments/module_10/site/simple_grid

git remote -v

git remote set-url origin https://github.com/ejr004/simple_grid_puppet_module

git checkout -b issue_10

git pull origin issue_10

```