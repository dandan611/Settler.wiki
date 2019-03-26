Welcome to the Settler wiki!
============================

## Table of Contents

* [provisioning time](#provisioning_time)
* [how_to_update_vbox](#how_to_update_vbox)
* [how_to_test](#how_to_test)

---

## provisioning_time

| env_prodev | env_devmng | env_deploy |
| :-----: | :-----: | :-----: |
| 20min   | 30 min  | 20min   |

* Machine Spec
  * OS:windows10 pro
  * Core:Intel Core i5
  * HDD:250GB
  * Memory:8GB

## how_to_update_vbox

1. Check [here](https://app.vagrantup.com/boxes/search).
2. Modify vbox name.

## how_to_test

* create instance
```
$ vagrant up --no-provision
```

* backup
```
$  vagrant snapshot take [vm-name] <SNAPSHOT_NAME>
```

* run provision
```
$ vagrant provision
```

* rollback
```
$ vagrant snapshot go [vm-name] <SNAPSHOT_NAME>
```

https://github.com/dergachev/vagrant-vbox-snapshot


# personal Setting 

## git

```
$ git config --global user.name dandan611
$ git config --global user.email kohonen_rnn@hotmail.co.jp
```

## github

```
$ ssh-keygen -t rsa -b 4096 -C "kohonen_rnn@hotmail.co.jp"
$ cat /home/vagrant/.ssh/id_rsa.pub
```

## mkvirtualenv

```
[vagrant@localhost ~]$ mkdir .pyenv
[vagrant@localhost ~]$ cd ~/.pyenv
[vagrant@localhost .pyenv]$ cat << EOS > ~/.bashrc
### Virtualenvwrapper
if [ -f /usr/bin/virtualenvwrapper.sh ]; then
    export WORKON_HOME=$HOME/.pyenv
    export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3.6
    source /usr/bin/virtualenvwrapper.sh
fi
EOS
[vagrant@localhost .pyenv]$ source ~/.bashrc
```