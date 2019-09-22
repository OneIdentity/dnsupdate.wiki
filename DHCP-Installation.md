# Dnsupdate DHCP installation notes
This describes how the dnsupdate utility installs itself into the DHCP client on the various supported platforms.

## DHCP hook installation
When the quest-dnsupdate package is installed it automatically runs the **dnsupdate-install-hooks** script found in `/opt/quest/libexec`. This script detects the system DHCP client in use and attempts to configure it to call dnsupdate whenever the DHCP IP address lease is created or renewed.

The following notes describe how various DHCP clients are configured by **dnsupdate-install-hooks**. The script assumes your server is single-homed (i.e. it only has one network interface).

### Solaris
On Solaris 10 and later, we use [DHCP client event scripts](https://docs.oracle.com/cd/E19120-01/open.solaris/819-3000/extkj/index.html) to trigger **dnsupdate**.

We create the executable script `/etc/dhcp/eventhook`, containing:
```
#!/bin/sh
# usage: eventhook <interface> <event>
case "$2" in
    BOUND|EXTEND)
        /opt/quest/bin/dnsupdate `/sbin/dhcpinfo -i "$1" Yiaddr`;;
esac
```
This script will be invoked the next time the interface address is renewed by the DHCP client.

On systems prior to Solaris 10, there is no reliable way to hook DHCP client events, and dnsupdate must be run manually.

### AIX
On AIX 4.3.3 systems and later, we edit the file `/etc/dhcpcd.ini`, and replace the updateDNS line with the following:

`updateDNS "/opt/quest/sbin/dnsupdate '%.0s%.0s%s%.0s'"`

The next time a DHCP lease is renewed, dnsupdate is run.