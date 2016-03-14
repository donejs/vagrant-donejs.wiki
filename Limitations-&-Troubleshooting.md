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
 