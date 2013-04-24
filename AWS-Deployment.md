#AWS Deployment# 
1. set ‘disabled: true’ for config.vm.synced_folder in the Vagrantfile
2. run `vagrant up --provider=aws`
3. create EBS volume and mount it on the machine when ready
4. Run fabric command to copy over all necessary files to the right places
5. run vagrant provision