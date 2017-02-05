# Usage walk-through

User first selects language of English, German, French, Spanish, or Portuguese. The French translation was contributed by Xavier Mehaut and Tugduall Grall, the Spanish translation by Andres Almiray, and the Portuguese by Marcos Silva Pereira. Thanks!

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/1-language.png)

Then accepts the relevant licenses.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/3-license.png)

Then decides whether to install additional packages.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/4-components.png)

Then choose the installation directory.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/5-install-location.png)

Then chooses the start menu directory (if creation of start menu shortcuts was enabled).

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/6-start-menu-folder.png)

The installer detects whether the Java on the path is 32 bit or 64 bit and installs the appropriate executable and advises the user the detected endianness. If JAVA_HOME doesn't exist, a message box points out the potential problem. Then user can decide whether or not to install the native launcher.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/7-architecture.png)

Then asks for permission to create a variable GROOVY_HOME and to add the respective bin directory (%GROOVY_HOME%/bin) to the path, if no reference to groovy already exists in it.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/9-environment.png)

Finally users decides whether to associate _.groovy_ files with the native launcher, and whether to add the extension _.groovy_ and _.gy_ to `PATHEXT`. This allows to start Groovy files from the command line directly, without having to call the _groovy.exe_ executable explicitly.

![](https://github.com/groovy/groovy-windows-installer/raw/master/Wiki/10-file-associations.png)

# Silent installation

The installer supports silent installation with the command line option /S. When using this option you can influence which parts are installed using additional options:

| Option  | Function                               |
| ------- | -------------------------------------- |
| /A      | Install Additional Packages            |
| /ALL    | Install All                            |
| /D      | Set Installation Directory (mandatory) |
| /F      | Create File Associations               |
| /N      | Install Native Launcher                |
| /S      | Silent Install                         |
| /V      | Set Variables                          |

The option `/D` is mandatory and points to the installation directory. It is important to note that the `/D` option must be the last parameter on the command line and must not contain any quotes, even if the path contains spaces. Only absolute paths are supported. Use an equal sign to separate the option and the path.
Example: `groovy-1.5.6-installer-2.exe /S /A /N /D=d:\program files\groovy`

Note: as of [01e155b970a013a06c3a56ab06815061b2f6ac6c](https://github.com/groovy/groovy-windows-installer/commit/01e155b970a013a06c3a56ab06815061b2f6ac6c), these options are no longer available.  [Issue 4](https://github.com/groovy/groovy-windows-installer/issues/4) will add silent customization back.