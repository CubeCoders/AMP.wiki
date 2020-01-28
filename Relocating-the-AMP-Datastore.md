If you need to relocate the AMP datastore, the best way to do this on both platforms is using a symbolic link.

## Linux

1. As root or a sudoer, stop AMP:
```
sudo systemctl stop ampinstmgr
```
2. Make a new directory for the datastore in the new PATH (eg in `/mnt` or `/srv`, or wherever you want the datastore to be moved to) - substitute the full path for 'PATH' in the commands below:
```
sudo mkdir -p PATH/amp
sudo chown amp.amp PATH/amp
sudo chmod 755 PATH/amp
```
3. Switch to the `amp` user, move the datastore to the new location, and create a symlink in its place:
```
sudo su -l amp
mv /home/amp/.ampdata PATH/amp/
ln -s PATH/amp/.ampdata /home/amp/
```
4. Switch back to normal user and restart AMP:
```
exit
sudo systemctl start ampinstmgr
```

## Windows

Todo: Using `mklink`

Alternatively on Windows, you can edit the `InstanceStore` field in the `HKEY_LOCAL_MACHINE/SOFTWARE/CubeCoders/AMP/InstanceManager` registry entry. You'll also need to edit the Instances.json file (while all AMP instances are stopped!) to update the locations.