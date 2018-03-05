This page will serve as a starting point for a troubleshooting guide for the Cloud 8 Installer UI.  After the information has become more complete it can be published into a more persistent location if desired.

## Configuration files
The `installer service` and `ardana-service` are configured by files that are specified on the command line to these services as they
are run.  The `installer service` normally will started with an config file argument of `/etc/ardana/ardana-installer-server/installer-server.conf`, while the `ardana service` normally uses `/etc/ardana/ardana-service.conf`.  The command lines for starting these programs can be verified by using displaying their systemctl service startup scripts:

```bash
$ sudo systemctl show --property=ExecStart installer-server    # or ardana-service
  ExecStart={ path=/usr/bin/ardana-installer-server ; argv[]=/usr/bin/ardana-installer-server --config-file /etc/ardana/ardana-installer-server/installer-server.conf ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }
```
These services use OpenStack [oslo.config] to process these config files, so the files use that [format], which is basically the usual INI format, with section headers in brackes (e.g. `[DEFAULT]`) and `KEY=VALUE` pairs.  References to config variables in this guide will be in the format `SECTION.KEY`, e.g. `DEFAULT.log_file`.

[oslo.config]: https://docs.openstack.org/oslo.config
[format]: https://docs.openstack.org/oslo.config/latest/configuration/format.html

## Location of log files
### installer ui 
The installer-ui is written in JavaScript and is executed in the browser, so any log messages that it generates can be displayed in the browser's JavaScript console.

### Installer service
Normally the installer-ui-service is configured to write its logs into `/var/log/ardana_installer/installer-server.log`.  This location is controlled by the `DEFAULT.log_file` config setting.

As a fallback, any output that is not logged into the logfile will be written to stdout or stderr, which is viewable with `journalctl` as root, e.g. `journalctl -b 0 -u installer-server` as root.  This would include things like exception stack traces, which do not use the logging mechanism.

### Ardana service
Normally the ardana service is configured to write its logs into `/var/log/ardana-service/ardana-service.log`.  This location is controlled by the `DEFAULT.log_file` config setting.

As a fallback, any output that is not logged into the logfile will be written to stdout or stderr, which is viewable with `journalctl` as root, e.g. `journalctl -b 0 -u ardana-server` as root.  This would include things like exception stack traces, which do not use the logging mechanism.

### Playbook logs

## Common error messages and resolutions
```Get Templates Failure
Failed to get templates. Won't be able to show details of each model.

Error: INTERNAL SERVER ERROR
```
This error typically indicates that the UI is unable to communicate with the ardana service on the deployer via the installer service. Check that the ardana service and the installer-service are both running:
```
systemctl status ardana-service installer-service
```

## Starting, stopping, and restarting installUI services

## High level architecture
[[/images/UI_Arch.png|Architecture]]
### Files

Several files are created and updated by the installer UI as it runs.  Here are some of the important ones.
* progress file

  This json-formatted file primarily tracks the progress of the user through the user interface, but it also stores a  
  small number of other preferences and status values.  It normally resides in `/var/cache/ardana_installer/progress.json`, and its  
  location is controlled by the `general.progress_file` configuration setting for the installer service.

* discovery file

  This json-formatted file primarily captures the servers that were obtained via auto discovery.  It normally resides in  
  `/var/cache/ardana_installer/db.json`, and its location is controlled by the `general.db_file` configuration setting for the  
  installer service.

* input model

  The input model is a collection of mostly YAML files that controls what the deployed cloud will look like.  Most of the installer  
  UI is devoted to manipulation of various values within the input model.  The customer's input model normally resides in  
  `~ardana/openstack/my_cloud/definition`, and its location is controlled by the `paths.model_dir` configuration setting for that  
  ardana service.

## Resetting the install UI

Normally there should be no need to reset the UI, but if there is a need, the easiest way is to append `?reset=true` to the installer UI URL.  This will trigger the installer service to clear out the progress file and the discovery file, but the input model remains untouched.  The result is that the user will be shown the first page in the installer, but any changes to the model or the openstack service config files will remain intact.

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
