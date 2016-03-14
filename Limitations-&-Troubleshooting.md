## Limitations
**Symbolic Links**  
Support for symbolic links across synced folder implementations and host/guest combinations is not consistent. Vagrant does its best to make sure symbolic links work by configuring various hypervisors (such as VirtualBox), but some host/guest combinations still do not work properly. This can affect some development environments that rely on symbolic links.

**File-Path 255 character limit**  
The file path character limit on Windows. This happens quite often if you are using a node module with long name.