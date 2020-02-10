ADS has 4 different deployment modes depending on how it's going to be used. Standalone, Controller, Target and Hybrid.

When setting up ADS, the default is Standalone. If you are using a single computer/VPS for AMP - this is the option you should select.

# Standalone

# Controller

When configured as a Controller, ADS provides authentication and centralized management services for other systems that are running ADS in Target mode. Unlike the other modes, it cannot create local application instances (except Template instances) and other instances rely on it for authentication. Part of its role is to delegate instance creation to remote targets.

When another instance is dependent on a controller it can continue to function in its absence, this includes activities running its application and executing scheduled tasks. However without the controller users will not be able to log into its API/Panel and manage it.

# Target

# Hybrid