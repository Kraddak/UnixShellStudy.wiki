I created this bash script when I was faced to a particular task at my previous job. The client needed to create and integrate new modules into their existing systems. In order to work with the client's system, these java projects needed to be binded with libraries and other third parties codes. These codes would then refer to the project class names, and the project name itself.

***

Unfortunately there wasn't an editor that would do this automatically, and therefore the fastest way to create a new module was to actually copy a previous existing one, delete unused stuff and changing names and all their references across the project... 
I therefore created [this script](https://github.com/Kraddak/UnixShellStudy/blob/master/renameClass.sh#L1) in order to do the renaming part of this process, which was needed any time a new module creation was needed.

