

# Notes for Developers and the Intrigued

## Developer Setup

If you want to hack on the code, you will need to fork & clone the project. An easy way to work is to symlink JSSImporter.py into your autopkglib folder (i.e. `ln -sf /Library/AutoPkg/autopkglib/JSSImporter.py <this_repos_dir>`). If you are using a different python-jss release, replace the copy in /Library/Application Support/JSSImporter.

If you want to build JSSImporter packages, you will need the following dependencies:

- [The Luggage](https://github.com/unixorn/luggage)
- A copy of the python-jss you intend to package, placed in the JSSImporter repo folder 
	- e.g. put the python-jss repo's `jss` folder in this folder.

Then you can do `make pkg` from the repo directory to generate an installer package.

## How JSSImporter is Installed

JSSImporter is available primarily as an Apple installer package, which installs two things:

- JSSImporter.py is put into /Library/AutoPkg/autopkglib so AutoPkg can "find" it.
- python-jss, which does all of the actual API calls, is put into /Library/Application Support/JSSImporter. JSSImporter inserts this path into the first entry of its python system path so that it will use the python-jss bundled in the installer package over any other instance.

In the past, python-jss was installed from the Python Packaging Index like any other python package. This is a common practice for python developers, but can cause confusion when you're only interested in running AutoPkg. This made it easier to install python requests, which was a dependency prior to the 2.0 versions of python-jss.

Therefore, the decision was made to make a dedicated support folder for JSSImporter and use it for storing a copy of python-jss. Also, python-jss 2.0+ can use the system curl when python-requests is not available, so there is no need to pip install requests any longer.

This can complicate casually testing upcoming JSSImporter or python-jss releases, but fear not. Read below...

## I want to test a newer python-jss or JSSImporter

If you are interested in testing a newer version of either JSSImporter or python-jss, you can do so by cloning or downloading the testing branch desired from either project and copying them into the locations listed above in the "How JSSImporter is Installed" section.

JSSImporter will output its version, and that of python-jss, so verbose invocations of AutoPkg will include confirmation of the versions in use.

Python will look in the current working directory for imports before anything in the path, so if you're still seeing older versions listed, make sure you don't have a copy of python-jss in the /Library/AutoPkg/autopkglib folder.