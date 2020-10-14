**This is a bullet-point outline draft only and requires further fleshing out.**

 * Submitted modules must run on all platforms that are supported by both AMP and the application server. So if it runs on both Windows and Linux, so must the module/feature.
 * Don't reinvent the wheel, so never try and download/use steamcmd directly for example - use AMPs plugin for handling this. Same applies to RCON implementations, use the built in versions wherever possible.
 * Code Quality - needs seriously fleshing out to give the expected standards for high quality code. CCL coding standards as a base?
 * Avoid too many 3rd party dependencies, try to stick to the libraries AMPs core already uses (NewtonsoftJson etc)
 * Must make use of [ProvisionSetting] attributes on network settings etc.
 * Code ownership - bounty terms require CubeCoders to take ownership of the submitted code since it's used commercially (hence the financial reimbursement)