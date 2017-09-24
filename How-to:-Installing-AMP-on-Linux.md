# Installing AMP on Linux
### Create a user for AMP to run as:  
**This is not an optional step.**  

You will need to create a new user for AMP to run as, which can be done by entering the following as root:  

`useradd -d /home/AMP -m AMP`  
`passwd AMP`  

You will need to re-login as this user for future steps. **Do not 'su' to it while logged in as root.**
### Installing AMP Instance Manager:
  
Now you are logged in as the AMP user, you can download the AMP instance manager. Simply run the following commands:  

`mkdir ~/AMP`  
`cd ~/AMP`  
`wget http://cubecoders.com/Downloads/ampinstmgr.zip`  
`unzip ampinstmgr.zip`  
`rm -i ampinstmgr.zip`  
### Creating your first Instance:
It is recommended that the first instance you create is the ADS module so that you can create other instances using the web panel.  

`./ampinstmgr CreateInstance ADS ADS-Instance 0.0.0.0 8080 <LicenseKey> <password> +Core.Login.Username <username>`  

This command creates a 'ADS' instance called 'ADS-Instance', we bind the IP to '0.0.0.0' to listen on every interface, **only change this if you know what you are doing**, set the instance port to '8080', supply our license key instead of 
`<LicenceKey>` and the `<password>` and `<username>` of the default login to use for the web panel.  

Let's now start the instance.  

`./ampinstmgr StartInstance ADS`  

You can now access the web panel at your `<ip>:8080`, supply the username and password you used to create the instance, **you may need to add a firewall or portforward `8080` TCP**.

***
If you are using instance manager later on, don't forget to `cd ~/AMP` after logging in as the AMP user.
You can get a full list of commands for the Instance Manager by using.
`./ampinstmgr`