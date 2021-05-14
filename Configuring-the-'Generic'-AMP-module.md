The Generic module in AMP allows you to run applications for which no specific AMP module already exists. It takes a lot of configuration to tell it how to update, start and monitor the application.

You can find existing configurations here: [Generic module templates](https://github.com/CubeCoders/AMPTemplates)

You'll need to edit `GenericModule.kvp` with a text editor such as Notepad++. The configuration is split into three sections: Application, Console and Meta

## Information about using SteamCMD to update

The SteamCMD plugin will place the actual downloaded server data in a directory whose name is the app ID. This means you'll need to include this in your working directory and executable filenames.

## Regular Expressions

AMP uses regular expressions to match incoming messages. All such expressions must capture the entire string to be valid, so they must always start with a `^` and end with a `$`. AMP uses the Javascript Regex flavour and so supports (and in cases requires) the use of named capture groups. For example `^(?<username>.+?) has joined\.$` creates a capture group called `username` that contains any text from the start of the line up until the first space.

[Regex101](https://regex101.com) is an excellent in-browser tool for writing and testing regular expressions.

## Application

|Field|Description|
|-----|-----|
|DisplayName|The name of the application as is displayed in AMP|
|RootDir|The root direction that the application is to be run from|
|WorkingDir|The working directory to be used by the executable.  It can either be a relative path from RootDir or an absolute path|
|ExecutableWin|The filename that is to be started if the OS is Windows. It can either be a relative path from RootDir or an absolute path|
|ExecutableLinux|The filename that is to be started if the OS is Linux. It can either be a relative path from RootDir or an absolute path|
|Compatibility|This setting applies special compatibility tweaks to allow AMP to work with certain misbehaving applications. Values can be combined by adding them together.<br/><br/>• 0 - None<br/>• 1 - Linux buffered console<br/>• 2 - Windows Buffered Console<br/>• 4 - Windows Unity Compatibility|
|CommandLineArgs|The command line arguments to be used. Extra values from CommandLineVars can be substituted in by enclosing their names in double-curly braces. E.g. `-Map {{Map}}` - Settings from this table may be included by prefixing their name with a $ E.g. `-MaxPlayers {{$MaxUsers}} -Port {{$ApplicationPort1}}`|
|CommandLineVars|A JSON formatted dictionary of variable names and their values. E.g. `{"MaxPlayers": 4, "Port": 27100}`
|EnvironmentVariables|A dictionary of environment variables and values, same syntax as CommandLineVars|
|ExitMethod|Determines how to stop the application. Must be one of the following:<br/><br/>• Kill - Kills the process outright<br/>• EndStream - Closes the standard input stream<br/>• CtrlC - Sends a CTRL+C to the standard input stream<br/>• CtrlD - Sends a CTRL+D to the standard input stream<br/>• Esc - Sends an escape character to the standard input stream<br/>• String - Sends the value of the ExitString setting to standard input/rcon.<br/>• SIGTERM - Sends a SIGTERM signal to the process (Linux Only)<br/>• SIGKILL - Sends a SIGKILL signal to the process (Linux Only)<br/>• WM_CLOSE - Attempts to send a close signal to the applications main window (Windows Only)<br/>• OS_CLOSE - Sends a SIGINT on Linux, and a WM_EXIT on Windows.|
|ExitString|The string to be sent the standard input or RCON to stop the application if the `ExitMethod` is set to `String`|
|HasWriteableConsole|Whether or not the application can have its console written to via standard input. True or False|
|HasReadableConsole|Whether or not the application can have its console read from via standard output. True or False|
|ApplicationIPBinding|The IP Address that the application will be bound to|
|ApplicationPort1|The first port that the application needs to use. AMP will reserve both TCP and UDP|
|ApplicationPort2|The second port that the application needs to use. AMP will reserve both TCP and UDP|
|ApplicationPort3|The third port that the application needs to use. AMP will reserve both TCP and UDP|
|RemoteAdminPort|When using RCON based Admin Methods, this is the port AMP will connect to the appplication on|
|RemoteAdminPassword|Password used for RCON connections|
|UseRandomAdminPassword|If set to true, a randomly generated admin password will be used each start, replacing the value in RandomAdminPassword - recommended for insecure protocols|
|MaxUsers|The maximum number of users supported by the application|
|AdminMethod|How AMP will interact with the application to provide a console. Must be one of the following:<br/><br/>• STDIO<br/>• SourceRCON<br/>• TelnetRCON<br/>• QuakeRCON<br/>• BattlEyeRCON<br/>• WebRCON<br/>• PinballWizard (Application is deaf, dumb and blind)|
|UpdateSources|An array of Update Source objects to allow for applications that require multiple stages to perform an update. The update object fields are the exact same as the 'UpdateSource' settings that follow.|
|UpdateSource|How AMP will update the application. Must be one of the following:<br/><br/>• None<br/>• FetchURL - Downloads from a fixed URL set by UpdateSourceData to the RootDir<br/>• CopyFilePath - Copies a file or a directory from UpdateSourceData to the RootDir.<br/>• SteamCMD - Downloads an application whose app ID is set in UpdateSourceData into the RootDir<br/>• Executable - Runs an executable/shell script (not bat files!) whose name is defined in UpdateSourceData and arguments from UpdateSourceArgs|
|UpdateSourceData|The data used by the UpdateSource method as described above|
|UpdateSourceArgs|Executable arguments used when UpdateSource is set to Executable|
|UpdateSourceVersion|Additional version information for update sources. Used as the 'beta' tag if the UpdateSource is SteamCMD|
|SteamUpdateAnonymousLogin|true/false - Whether or not the application can be downloaded anonymously when using SteamCMD|
|SteamForceWindowsVersion|true/false - If true, AMP will explicitly try and download a Windows version of the application, regardless of what platform it is running on|
|SteamForceLoginPrompt|true/false - If true, AMP will always try and prompt for a steam login without waiting to see if one is required.|
|UnzipUpdateSource|If the update source is FetchURL or CopyFilePath, AMP will unzip the target file after downloading/copying it|
|OverwriteExistingFiles|If the update source is FetchURL or CopyFilePath, existing files will be overwritten if this is set to true|
|RapidStartup|true/false - If true, AMP will not show a progress indicator for startups or shutdowns. For applications that complete their startup sequence within a few seconds.|

## Console

|Field|Description|
|-|-|
|FilterMatchRegex|A regex that replaces any matched string with the string specified in `FilterMatchReplacement`. Useful to clean up messy console output.|
|FilterMatchReplacement|The string to replace the matched string from `FilterMatchRegex` with. If left empty the text will only be removed.|
|AppReadyRegex|A regex that if matched, will change the server state from 'Starting' to 'Running'|
|UserJoinRegex|A regex that indicates when a user has joined. Must use named capture groups, supplying at a minimum a username. Also accepts a userid and a endpoint.|
|UserLeaveRegex||
|UserChatRegex|Regex needs 'username' and 'message' capture groups.|
|ThrowawayMessageRegex|If matched, lines matching this will simply be disposed of, and will not show up in the console or log.|

## Meta

These settings don't affect the modules behaviour and are used purely for informational purposes.

|Field|Description|
|-|-|
|DisplayName|The name of the configuration is it will appear in lists of modules.|
|OS|Which OSs are supported, 1 for Windows, 2 for Linux, 3 for both.|
|Author|The name of the author/organisation that produced the configuration|
|URL|A link to an address with further information about the configuration|
|DisplayImageSource|Information on what AMP should use as the image for this application. Acceptable values are:<br/><br/>• steam:12345 (where 12345 is the app ID for the client from the Steam store)<br/>• url:http://example.com/image.png<br/>• none:|
|EndpointURIFormat|If the client can be connected to via a URI (e.g. steam connect URIs), what format it should take. {0} is substituted with the endpoint. E.g. steam://connect/{0}|
|ConfigManifest|If the module has an available configuration manifest, what the default filename is within ADSs store|
|ConfigRoot|The name of the kvp file containing this data as it appears within ADSs store|

# Configuration Manifest

Configuration manifests allows AMP to automatically generate an appropriate user interface for an applications various settings.

This section needs a detailed explanation, but you can find an example file here: https://github.com/CubeCoders/AMPTemplates/blob/main/valheimconfig.json