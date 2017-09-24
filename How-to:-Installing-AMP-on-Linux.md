# Installing AMP on Linux
### Create a user for AMP to run as:  
**This is not an optional step.**  
You will need to create a new user for AMP to run as, which can be done by entering the following as root:  
`useradd -d /home/AMP -m AMP`  
`passwd AMP`  
You will need to re-login as this user for future steps. **Do not 'su' to it while logged in as root.**
### Installing AMP Instance Manager
`mkdir ~/AMP`
`cd ~/AMP`
`wget http://cubecoders.com/Downloads/ampinstmgr.zip`
`unzip ampinstmgr.zip`
`rm -i ampinstmgr.zip`
### Creating your first Instance

***
You can get a full list of commands for the Instance Manager by using