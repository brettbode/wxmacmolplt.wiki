# Introduction
The issues below have been raised in the past and have a known workaround. If you don't see an issue listed here please check the ["Issues" tab](https://github.com/brettbode/wxmacmolplt/issues) and create a new issue if you don't see a similar report.

# Details
Issue description  |	Workaround
------------------ | ---------------
On Mac OS X you can not paste graphics copied from MacMolPlt into applications such as Word or ChemDraw. | This appears to be due to a change in the wxWidgets library such that it copies out a pdf version of the image. A workaround is to open Preview.app and choose "New from Clipboard" from the file menu. You can then copy the image in preview and paste into Word, etc.
MacMolPlt compatibility with FireFly | The Firefly developers have decided to fork FireFly away from the GAMESS code base. As the GAMESS code is replaced with non-compatible code you can expect MacMolPlt and similar tools to be less and less compatible with FireFly. MacMolPlt should be fully compatible with WinGAMESS and other builds of the GAMESS code base.
The current wxMacMolPlt does not open the binary files produced by the original MacMolPlt up to version 5.5. | To read old binary files you can download MacMolPlt 5.6.2 For users with intel based Macs, get info on the downloaded MacMolPlt 5.6.2 and check the "Open in Rosetta" box. Otherwise you will get error messages about corrupt data when reading the old binary files. Once read in save the file to a new name which will automatically be in the new CML format.
Crash in build mode with Ubuntu 12.04 (possibly other versions) | I have verified that there is a strange crash when run under the original Ubuntu 12.04 release. However, updating the full installation with the latest bug fixes as of Dec. 2012 fixes the issue. Thus I conclude there was a problem in one of the libraries that has now been fixed.
Builds using wxWidgets 2.9.1 and later (windows and Mac) do not have the right default size for the preferences dialog. | You can manually resize the window as needed.
