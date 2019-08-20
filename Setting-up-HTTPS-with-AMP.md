This is a work in progress page that requires expanding.

**General Instructions**
* LetsEncrypt specific issues, recommend reverse proxy
* AMP requires PFX format certificate (include steps on conversion), password mandatory.
* CertificatePath and CertificatePassword in AMPConfig.conf
* Default Auth Server URL in ADSModule configuration
* AuthServerURL in any existing instances via ReconfigureMultiple

**Instructions for Ubuntu (tested 18.04) and LetsEncrypt**<br/>
Login as root:<br/>
`sudo -s`

Go to (replace {YOUR DOMAIN} with the domain that has your SSL certificates):<br/>
`cd /etc/letsencrypt/live/{YOUR DOMAIN}`

Create the PFX file containing both public and private keys (replace {PASSWORD} with any password of your choosing):<br/>
`openssl pkcs12 -export -out certificate.pfx -inkey privkey.pem -in cert.pem -certfile chain.pem -password pass:{PASSWORD}`

Move the generated PFX file towards AMP ADS instance (replace ADS01 if your ADS instances has a different name):<br/>
`mv certificate.pfx /home/AMP/.ampdata/instances/ADS01`

Go to (replace ADS01 if your ADS instances has a different name):<br/>
`cd /home/AMP/.ampdata/instances/ADS01`

Change the owner of the generated certificate.pfx file to AMP:<br/>
`chown AMP:AMP certificate.pfx`

Set the correct permissions for the generated certificate.pfx file:<br/>
`chmod 0755 certificate.pfx`

Edit AMPConfig.conf:<br/>
`nano AMPConfig.conf`

Modify (change {PASSWORD} to the password you've choosen:
```
Webserver.CertificatePath=./certificate.pfx
Webserver.CertificatePassword={PASSWORD}
```

Edit ADSModule.kvp:<br/>
`nano ADSModule.kvp`

Modify (change http to https):<br/>
`Defaults.DefaultAuthServerURL=https://your_domain.com:8080`

Follow the last instruction in General Instructions (I didn't need this)

Switch back to the AMP user:<br/>
`su -l AMP`

Restart all instances:<br/>
`ampinstmgr restartall`

If all done correctly, the AMP Application Manager web interface should now work on https 