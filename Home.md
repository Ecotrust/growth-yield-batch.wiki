[Building FVS binaries on Linux](https://github.com/Ecotrust/growth-yield-batch/wiki/Building-FVS-binaries-on-Linux)

[[Prepping data for BLM project]]

# dev setup
```
cp Vagrantfile.template Vagrantfile
[edit Vagrantfile]
* point config.vm.synced_folder at where you cloned the repo
* comment out the "aws" provider stuff
* save
vagrant up
fab dev restart_services
```

# Data notes
The processed IDB plots, ready to be batch processed by variant:

```
\\terra\gis\projects\projects2011\LandOwnerTools\util\scripts\Dave Walters Deliverables\20130529\prepped_20130703
```