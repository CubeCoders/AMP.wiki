If you need to relocate the AMP datastore, the best way to do this on both platforms is using a symbolic link.

## Linux

Todo: Using `ln -s`


## Windows

Todo: Using `mklink`

Alternatively on Windows, you can edit the `InstanceStore` field in the `HKEY_LOCAL_MACHINE/SOFTWARE/CubeCoders/AMP/InstanceManager` registry entry. You'll also need to edit the Instances.json file (while all AMP instances are stopped!) to update the locations.