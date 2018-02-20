This page will serve as a starting point for a troubleshooting guide for the Cloud 8 Installer UI.  After the information has become more complete it can be published into a more persistent location if desired.

## Location of log files

## Common error messages and resolutions

## Starting, stopping, and restarting installUI services

## High level architecture

## Resetting the install UI
In the worst-case scenario, the entire install UI process can be reset by doing....

## Manual workaround for importing a configuration from an existing cloud deployment

The following manual workaround has been proposed but not fully tested.

On Source system as the `stack` user:

```bash
tar -C ~/openstack/my_cloud -czhf export.tgz definition config
```

Copy that file to the target system, and run the following there as the `stack` user:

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