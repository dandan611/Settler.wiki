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
| 16min   | 30 min  | 16min   |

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