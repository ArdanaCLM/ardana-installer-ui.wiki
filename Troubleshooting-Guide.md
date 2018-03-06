This page will serve as a starting point for a troubleshooting guide for the Cloud 8 Installer UI.  After the information has become more complete it can be published into a more persistent location if desired.

## Configuration files
The installer service and ardana-service are configured by files that are specified on the command line to these services as they are run.  The installer service normally will started with an config file argument of `/etc/ardana/ardana-installer-server/installer-server.conf`, while the `ardana service` normally uses `/etc/ardana/ardana-service.conf`.  The command lines for starting these programs can be verified by using displaying their systemctl service startup scripts:

```bash
sudo systemctl show --property=ExecStart installer-server    # or ardana-service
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

## High level architecture

[[/images/UI_Arch.png|Architecture]]

Note that this diagram was created using [Dia], and the source for this diagram is contained within this wiki (you have to clone [this wiki] locally in order to be able to edit it)

The components in this diagram are:
* Installer User Interface

  This user interface is written in JavaScript using the [ReactJS] library, and the code is executed in the user's browser.  The code, along with index.html, is served up by the Installer Server.

  The source code is in https://github.com/ArdanaCLM/ardana-installer-ui.

* Ardana Service

  The primary purpose of this service is to provide a [REST] API for manipulating the input model and launching [Ansible] playbooks and the configuration processor.  As playbooks are being executed, the Ardana Service captures logs and events and streams them in real-time to the User Interface using [SocketIO].  Although its main client is the installer UI, the Ardana Service is not part of the installer; it is registered as a service in Keystone and is also used by the Operations Console.  This service will therefore remain running throughout the lifetime of the cloud even when the installer UI has been stopped or uninstalled.

  This service is written in Python and runs under [Flask].  The source code is in [gerrit] and also mirrored to https://github.com/ArdanaCLM/ardana-service.

* Installer Server

  Beyond serving up the installer UI JavaScript, the purposes of this service is to service as a mediator between the UI and the Ardana Service and to provide additional services to the installer, such as interfacing with [HPE OneView] and [SUSE Manager] for automatic discovery.

  This small service is written in Python and runs under [Flask].  The source code is in https://github.com/ArdanaCLM/ardana-installer-server.



[this wiki]: https://github.com/ArdanaCLM/ardana-installer-ui.wiki.git
[Dia]: https://wiki.gnome.org/Apps/Dia
[ReactJS]: https://reactjs.org
[Flask]: http://flask.pocoo.org
[Ansible]: https://www.ansible.com
[REST]: https://en.wikipedia.org/wiki/Representational_state_transfer
[SocketIO]: https://socket.io
[gerrit]: https://gerrit.suse.provo.cloud/gitweb?p=ardana%2Fardana-service.git;a=summary
[SUSE Manager]: https://www.suse.com/products/suse-manager
[HPE OneView]: https://www.hpe.com/us/en/integrated-systems/software.html

### Files

Several files are created and updated by the installer UI as it runs.  Here are some of the important ones.
* progress file

  This json-formatted file primarily tracks the progress of the user through the user interface, but it also stores a small number of other preferences and status values.  It normally resides in `/var/cache/ardana_installer/progress.json`, and its location is controlled by the `general.progress_file` configuration setting for the installer service.

* discovery file

  This json-formatted file primarily captures the servers that were obtained via auto discovery.  It normally resides in `/var/cache/ardana_installer/db.json`, and its location is controlled by the `general.db_file` configuration setting for the installer service.

* input model

  The input model is a collection of mostly YAML files that controls what the deployed cloud will look like.  Most of the installer  UI is devoted to manipulation of various values within the input model.  The customer's input model normally resides in `~ardana/openstack/my_cloud/definition`, and its location is controlled by the `paths.model_dir` configuration setting for that ardana service.

* play files

  A "play" is a of a playbook, and the id of the play is basically the timestamp of when it was launched.  A play generates three
  files in (TODO: which dir?), each of which has the play id as its basename and a different filename extension.

  * Log file (`.log`)

    This contains the console output that is generated while the playbook is executed.  This information is also streamed back to the installer UI (via the installer server) in real-time.

  * Event file (`.event`)

    As ansible playbooks are running, a [custom ansible plugin] was created which watches for certain important events (the start and finish of several important playbooks) and makes REST calls into the ardana service.  These evens are streamed back to the installer UI (via the installer server) in real-time, which enables the installer UI to track the progress of important steps in the install progress.  
    
    These information that is captured in the `.event` and `.log` files can be replayed to any newly created browser window.  This is the mechanism that allows the customer to close the browser and re-open it (or say open a second browser window to the installer) and be able to show all of the log messages and events that may have occurred before the window was created.

  * Status file (`.json`)

    This short file contains metadata about the play, including things like the playbook command being run, its process id, exit status, and so on.
     
[custom ansible plugin]: https://github.com/ArdanaCLM/ardana-ansible/blob/master/callback_plugins/report_playbook_status.py

## Resetting the install UI

Normally there should be no need to reset the UI, but if there is a need, the easiest way is to append `?reset=true` to the installer UI URL.  This will trigger the installer service to clear out the progress file and the discovery file, but the input model remains untouched.  The result is that the user will be shown the first page in the installer, but any changes to the model or the openstack service config files will remain intact.

As described above, the Installer Service and Ardana Service processes are managed via `systemd`.  In the unusual event that they need to be restarted, this can be done with

```bash
sudo systemctl restart installer-server    # or ardana-service
```
## Manual workaround for importing a configuration from an existing cloud deployment

**IMPORTANT**

> Since this procedure blindly overwrites the configuration of one deployment on top of another, make sure that the source and target are from the same version of SUSE OpenStack Cloud.  If you import files from a different version, it is likely the you will have problems deploying your cloud.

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
sed -i 's/^\( *name: *\)/\1custom-/' custom/cloudConfig.yml

find config -type f -exec cp {} ~/openstack/my_cloud/{} \;
cp -R custom/* ~/openstack/my_cloud/definition
```
