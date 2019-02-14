## Setup
Ensure you've met all the dependencies in the Requirements page before you start with installation.

Before use, run 'setup.sh' which will ask you for the path to the IP-Travellers-Toolkit directory on your system.  Once done, the path to the Toolkit will be defined in all modules. 

## Using the Toolkit
The script can then be run with the command: `bash toolkit.sh`

It is advised to `cd` into the IP-Travellers-Toolkit directory before executing toolkit.sh, otherwise it will cause problems when running the VNC module.

Once run and a module has been selected, you'll be asked to enter an IP address or range to be scanned.

Example range input is `90.0.0.0/8` - this will scan every IP in that range

To scan the entire Internet enter `0.0.0.0/0` (This will take a LONG time on standard connections)

**TIP!** To stop the script midway through an IP range scan, quit the script in the usual manner (Ctrl+X on most systems, then re-run the script and enter the loopback IP 127.0.0.1 so the script looks for servers on the IP addresses it detected in the last scan. This is a way of running a quick scan without waiting days/weeks.

## Example successful match log entry
$ cat emby-positives.log POSITIVE MATCH: There is an accessible Emby server at 192.168.0.4