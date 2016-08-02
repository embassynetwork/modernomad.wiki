### Vagrant Setup

1.  Download and install the latest Virtual Box **currently 5.0.14**:  https://www.virtualbox.org

2. Download and install Vagrant client: http://www.vagrantup.com/


### Git Setup

```bash
cd /path/to/development/folder/of/your/choice
git clone git@github.com:embassynetwork/modernomad.git
cd modernomad
```

### Running Vagrant

To boot the VM, cd into the modernomad repo and type:
```sh 
$ vagrant up
```

The first time you run ```vagrant up```, Vagrant will setup the virtual environment and download all dependencies. This could take 30 minutes or more.

**Never create this vagrant instant from root with ```sudo```**

To ssh into the machine after it has been built:
```sh 
$ vagrant ssh
```
You'll need to SSH into the server to perform things like the python shell or running migrations. SSH into the VM and run the server:
```sh 
$ runserver
```
To connect to modernomad in your browser, use the address http://localhost:8989/

To halt the VM: 
```sh 
$ vagrant halt 
```

To destroy the VM (useful if something went wrong): 
_Destroying the VM will require a full rebuild_
```sh 
$ vagrant destroy
```

### Helpful aliases
Start Django server:
```sh
$ runserver
```

### Troubleshooting

Occasionally you may see a stuck SSH process that prevents you from connecting via SSH tunneling: 
```sh 
$ ps aux | grep ssh 
$ kill <process id running under vagrant and not pts/0 or pts/1>
```

Encountering strange errors trying to vagrant up? Try this:
```sh
$ sudo /Library/StartupItems/VirtualBox/VirtualBox restart
```

Sometimes the VM won't respond. Open the VirtualBox Manager and manually power off the VM.
Then `vagrant up` to bring it back online.
