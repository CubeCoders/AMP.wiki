# _This topic has been moved to the Discourse KB - [How do I Configure AMP to Use Docker?](https://discourse.cubecoders.com/t/how-do-i-configure-amp-to-use-docker/1957)_


AMP allows you to deploy individual instances inside containers in order to isolate them from the host.

Note that `ampinstmgr` and ADS based instances cannot be run inside containers, as they need the ability to create them.

 1. Install Docker by running `bash <(wget -qO- getamp.sh) installDocker` as root.
 2. In ADS, go to Configuration -> New Instance Defaults -> Create in Docker Containers
 3. Restart the AMP service by running `systemctl restart ampinstmgr`

Now instances created via ADS will be created inside containers automatically. No additional configuration is required.

You can also use the `--docker` flag when creating instances via ampinstmgr. E.g. `ampinstmgr --docker create rust`