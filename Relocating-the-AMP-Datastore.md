If you need to relocate the AMP datastore, the best way to do this on both platforms is using a symbolic link.

## Linux

**Starting with AMP v1.9.6.2, you have the option on Linux of symlinking the entire datastore, or instead individual instances.**

**Before AMP v1.9.6.2, the only option was to symlink individual instances.**

1. As root or sudoer, make a new directory (call it whatever you want) for the datastore or instance(s) in the new /PATH (eg in `/mnt` or `/srv`, or wherever you want the datastore or instance(s) to be moved to) - substitute the full path for '/PATH' in the commands below:
```
sudo mkdir -p /PATH/amp
sudo chown amp. /PATH/amp
sudo chmod 775 /PATH/amp
```
2. Switch to the `amp` user and stop AMP:
```
sudo su -l amp
ampinstmgr -o
```
3. Then do *either* of the following:

*Option 1 - If you are using AMP v1.9.6.2 or later and want to move the entire datastore*
```
mv /home/amp/.ampdata /PATH/amp/
ln -s /PATH/amp/.ampdata /home/amp/
```
*Option 2 - If you are using AMP v1.9.6.0 or earlier, or just want to move individual instances*

For each instance that you want to relocate (referred to as 'INSTANCEXX' below):
```
mv /home/amp/.ampdata/instances/INSTANCEXX /PATH/amp/
ln -s /PATH/amp/INSTANCEXX /home/amp/.ampdata/instances/
```
4. Then restart AMP (if you want to start all instances, not just boot-time instances, then use `ampinstmgr -a`):
```
ampinstmgr -b
exit
```
Note that if an instance (rather than the entire datastore) is symlinked, and then later deleted through AMP, only the symlink is removed. The actual data directory to which it was symlinked will remain, and needs to be manually deleted.

## Windows

Todo: Using `mklink`

Alternatively on Windows, you can edit the `InstanceStore` field in the `HKEY_LOCAL_MACHINE/SOFTWARE/CubeCoders/AMP/InstanceManager` registry entry. You'll also need to edit the Instances.json file (while all AMP instances are stopped!) to update the locations. If you are running an instance as a Windows Service you will have to reinstall the service.