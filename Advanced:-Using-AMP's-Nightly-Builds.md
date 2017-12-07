# OUT OF DATE
***




# __The Nightly builds of AMP are **only** available on Linux.__


## This guide assumes that you've already followed the [[Installing AMP on Linux|How to: Installing AMP on Linux]] instructions and that you are already logged in under your AMP user.

# WARNING! Nightly builds are not production ready and are meant to be used in a purely testing environment. Use these builds at your own risk.

### Installing AMP Instance Manager:
  
To download the nightly version of the AMP instance manager, simply run the following string:  

    mkdir ~/AMPNightly && cd ~/AMPNightly && wget http://cubecoders.com/Downloads/ampinstmgr_Nightly.zip && unzip ampinstmgr_Nightly.zip && rm -i ampinstmgr_Nightly.zip

 
### Creating your Instance:
The command to create a nightly instance is rather simple.  It's format is as follows:

`AMP_NO_CACHE=1 AMP_NIGHTLY=1 ./ampinstmgr -c <ModuleName> <InstanceName> <IP> <Port> <LicenseKey> <Password> +Core.Login.Username <Username> <ProvisioningArguments>`

An example of this command can be seen below. 

`AMP_NO_CACHE=1 AMP_NIGHTLY=1 ./ampinstmgr -c ADS ADS-Instance 0.0.0.0 8080 12345678-1234-1234-1234-123456789000 strongpassword123 +Core.Login.Username myusername`  

This command creates a 'ADS' instance called 'ADS-Instance', we bind the IP to '0.0.0.0' to listen on every interface, **only change this if you know what you are doing**, set the instance port to '8080', supply our license key in place of the values currently in `<LicenseKey>` and the `<Password>` and `<Username>` of the default login to use for the web panel.  Keep in mind that instances can't share IP/Port combos or have the same instance name.  To create a different instance, simply run `./ampinstmgr ShowModuleList` and substitute <ModuleName> with any of the modules that command presents.  

Let's now start the instance with  `./ampinstmgr -s <InstanceName>`

Following our example, this would be the command:  `./ampinstmgr -s ADS-Instance`  

### Updating an existing Instance:
You can update existing instances by running:  `AMP_NO_CACHE=1 AMP_NIGHTLY=1 ./ampinstmgr -u <InstanceName>`