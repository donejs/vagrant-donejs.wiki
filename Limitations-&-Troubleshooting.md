## Limitations
**Symbolic Links**  
Support for symbolic links across synced folder implementations and host/guest combinations is not consistent. Vagrant does its best to make sure symbolic links work by configuring various hypervisors (such as VirtualBox), but some host/guest combinations still do not work properly. This can affect some development environments that rely on symbolic links.

**File-Path 255 character limit**  
The file path character limit on Windows. This happens quite often if you are using a node module with long name.


## Troubleshooting

1. Try to run `vagrant up`

 > An error occurred while downloading the remote file. The error
 > message, if any, is reproduced below. Please fix this error and try
 > again.

 > Couldn't open file /c:/wamp/donejs/vagrant/base

 This happened due to having a vagrant file without a defined box name. This happen when you running `vagrant init` with out a box name parameter.

 So you have to delete the Vagrantfile then

 `vagrant init Juke/DoneJS`

2. Try to run `vagrant up`

 > A VirtualBox machine with the name 'donejs' already exists.
 > Please use another name or delete the machine with the existing
 > name, and try again.

 Open the VirutalBox program and click on the `donejs` box. Press the shortcut `Cmd+S`. Change the name of the virtual box.

3. Try to run npm install globally

 > npm ERR! Linux 3.19.0-25-generic
> npm ERR! argv "/usr/bin/nodejs" "/usr/bin/npm" "install" "-g" "local-npm"
> npm ERR! node v5.8.0
> npm ERR! npm  v3.7.3
> npm ERR! path /usr/lib/node_modules
> npm ERR! code EACCES
> npm ERR! errno -13
> npm ERR! syscall access

 > npm ERR! Error: EACCES: permission denied, access '/usr/lib/node_modules'
> npm ERR!     at Error (native)
> npm ERR!  { [Error: EACCES: permission denied, access '/usr/lib/node_modules']
> npm ERR!   errno: -13,
> npm ERR!   code: 'EACCES',
> npm ERR!   syscall: 'access',
> npm ERR!   path: '/usr/lib/node_modules' }
> npm ERR!
> npm ERR! Please try running this command again as root/Administrator.

 > npm ERR! Please include the following file with any support request:
> npm ERR!     /home/vagrant/npm-debug.log

 If you want to install a global module, you have to use `sudo`
 e.g. `sudo npm install -g donejs`