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

# Working with the installer source

The launch scripts are setting the following variables:

| Variable       | Function                                                           |
| -------------- | ------------------------------------------------------------------ |
| DIR_PREFIX     | is the full path to the directory containing the different modules |
| SOURCE_VERSION | defines the version of the release                                 |
| SOURCE_DIR     | is the relative path to the groovy install directory               |
| NATIVE_DIR     | is the relative path to the native launcher                        |
| SCRIPTOM_DIR   | is the relative path to the scriptom module                        |
| GANT_DIR       | is the relative path to the gant module                            |
| GPARS_DIR      | is the relative path to the optional libraries for gpars           |
| GRIFFON_B_DIR  | is the relative path to the griffon builders module                |
| GAELYK_DIR     | is the relative path to the Gaelyk module                          |
| SPOCK_DIR      | is the relative path to the Spock module                           |
| EASYB_DIR      | is the relative path to the easyb module                           |
| GMOCK_DIR      | is the relative path to the gmock module                           |
| GROOVYSERV_DIR | is the relative path to the groovyserv module                      |
| GRENGINE_DIR   | is the relative path to the grengine module                        |
| VERSION_TXT    | is the relative path to the installed_versions.txt                 |
| DOC_DIR        | is the relative path to the doc directory                          |
| JAVA_ARCH      | is the directory containing the architecture detection jar         |