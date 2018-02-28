This page will serve as a starting point for a troubleshooting guide for the Cloud 8 Installer UI.  After the information has become more complete it can be published into a more persistent location if desired.

## Location of log files
### installer-ui 
The installer-ui is written in JavaScript and is executed in the browser, so any log messages that it generates can be displayed in the browser's JavaScript console.
### Installer-ui-server
Normally the installer-ui-service is configured to write its logs into `/var/log/ardana_installer/installer-server.log`. 

This location is actually obtained at run-time by reading `log_file` entry in the `[DEFAULT]` section of the config file, and the config filename is passed a command-line argument when the program is launched, which can be seen by executing the command `systemctl show --property=ExecStart installer-server` as root.  For example, 
```bash
$ sudo systemctl show --property=ExecStart installer-server 
  ExecStart={ path=/usr/bin/ardana-installer-server ; argv[]=/usr/bin/ardana-installer-server --config-file /etc/ardana/ardana-installer-server/installer-server.conf ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }
$ grep log_file /etc/ardana/ardana-installer-server/installer-server.conf
  log_file = /var/log/ardana_installer/installer-server.log
```

As a fallback, any output that is not logged into the logfile will be written to stdout or stderr, which is viewable with `journalctl` as root, e.g. `journalctl -b 0 -u installer-server` as root.  This would include things like exception stack traces, which do not use the logging mechanism.

### Ardana-service
Normally the ardana-service is configured to write its logs into `/var/log/ardana-service/ardana-service.log`. 

This location is actually obtained at run-time by reading `log_file` entry in the `[DEFAULT]` section of the config file, and the config filename is passed a command-line argument when the program is launched, which can be seen by executing the command `systemctl show --property=ExecStart ardana-service` as root.  For example, 
```bash
$ sudo systemctl show --property=ExecStart ardana-service
  ExecStart={ path=/usr/bin/ardana-service ; argv[]=/usr/bin/ardana-service --config-file /etc/ardana/ardana-service.conf ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }
$ grep log_file /etc/ardana/ardana-service.conf
  log_file = /var/log/ardana-service/ardana-service.log
```
As a fallback, any output that is not logged into the logfile will be written to stdout or stderr, which is viewable with `journalctl` as root, e.g. `journalctl -b 0 -u ardana-server` as root.  This would include things like exception stack traces, which do not use the logging mechanism.

### Playbook logs

## Common error messages and resolutions
```Get Templates Failure
Failed to get templates. Won't be able to show details of each model.

Error: INTERNAL SERVER ERROR
```
This error typically indicates that the UI is unable to communicate with the ardana-service on the deployer via the installer service. Check that the ardana-service and the installer-service are both running:
```
systemctl status ardana-service installer-service
```

## Starting, stopping, and restarting installUI services

## High level architecture

## Resetting the install UI
In the worst-case scenario, the entire install UI process can be reset by doing....

## Manual workaround for importing a configuration from an existing cloud deployment

The following manual workaround has been proposed but not fully tested.

On Source system as the `ardana` user:

```bash
tar -C ~/openstack/my_cloud -czhf export.tgz definition config
```

Copy that file to the target system, and run the following there as the `ardana` user:

```bash
mkdir temp
tar -C temp -xzf export.tgz
cd temp
mv definition custom
echo "Custom model" > custom/README.html 
sed -i 's/^( *name:).*/\1 custom/' custom/cloudConfig.yml

cp -R config ~/openstack/my_cloud
cp -R custom ~/openstack/examples/custom
```
