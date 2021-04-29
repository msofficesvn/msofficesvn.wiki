# MSOfficeSVN user's documentation

MSOfficeSVN is a set of add-ins for Microsoft Office Excel, Word and PowerPoint that assists for document version control through Subversion (SVN).\
Thanks to the MSOfficeSVN package, you can now easily version-control your MS Office files right from the MS Office menu!

MSOfficeSVN is based on [TortoiseSVN](https://tortoisesvn.net/), an established Subversion client for Windows.


## Screenshots of the available packages

edition | screenshot
--- | ---
Excel 2016 (EN) | ![Excel 2016 ribbon menu, English](https://github.com/msofficesvn/msofficesvn/raw/master/doc/en/msofficesvn_excel2016.png)
PowerPoint 2016 (EN) | ![PowerPoint 2016 ribbon menu, English](https://github.com/msofficesvn/msofficesvn/raw/master/doc/en/msofficesvn_powerpoint2016.png)
Word 2016 (EN) | ![Word 2016 ribbon menu, English](https://github.com/msofficesvn/msofficesvn/raw/master/doc/en/msofficesvn_word2016.png)
Word 2007 (EN) | ![Word 2007 ribbon menu, English](https://github.com/msofficesvn/msofficesvn/raw/master/doc/en/wd2007menu.jpg)
Excel 2007 (EN) | ![Excel 2007 ribbon menu, English](https://github.com/msofficesvn/msofficesvn/raw/master/doc/en/xl2007menu.jpg)
Word 2007 (JA) | ![Word 2007 ribbon menu, Japanese](https://github.com/msofficesvn/msofficesvn/raw/master/doc/ja/wd2007menu.jpg)
Excel 2007 (JA) | ![Excel 2007 ribbon menu, Japanese](https://github.com/msofficesvn/msofficesvn/raw/master/doc/ja/xl2007menu.jpg)
Word 97 (JA) | ![Word 97 ribbon menu, Japanese](https://github.com/msofficesvn/msofficesvn/raw/master/doc/ja/wd97menu.jpg)
Excel 97 (JA) | ![Excel 97 ribbon menu, Japanese](https://github.com/msofficesvn/msofficesvn/raw/master/doc/ja/xl97menu.jpg)


## Operating environment

The latest version is expected to work with:

* Microsoft Windows OS (32bit, 64bit) where WSH is installed
* Microsoft Office 97 to Office 2019
* 64bit versions of MS Office
* TortoiseSVN 1.7 and onwards


## Installation and Uninstallation

Please refer to the [dedicated install/uninstall page](https://github.com/msofficesvn/msofficesvn/wiki/Install.md).


## Functional overview

### Commands

The add-ins can apply the following commands to the active workbook and document.

* SVN Update
* SVN Get lock
* SVN Commit
* SVN Diff
* SVN Show log
* SVN Repo-browser
* SVN Release lock
* SVN Add
* SVN Delete
* Open Explorer

In the case of `Update`, `Get lock`, `Commit` and `Release lock`, the active document or book is first closed then reopen after having applied the SVN command in order to refresh the document status.

`Open Explorer` opens the Windows Explorer and selects the active document or book.


### Needs-lock detection (a.k.a. Auto-lock feature)

Binary files stored inside a Subversion repository usually get the `svn:needs-lock` property. This forces the user to take an exclusive lock on a file before editing it, thus avoiding conflicts of two or more people working on the same file at the same time.\
http://svnbook.red-bean.com/en/1.8/svn.advanced.locking.html

As a consequence, TortoiseSVN applies a Read-only file-system flag on each file that has the `svn:needs-lock` property.\
https://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-locking.html

In MSOfficeSVN, we detect the `svn:needs-lock` and offer the possibility to take the lock on the file and make it writable. This is a way to avoid making modifications on a file you won't be able to save in the end.


### Ribbon interface and Tool bar support

This set of add-ins supports the ribbon interface of Office 2007 and newer.\
For versions where Office 2003 and older is supported (no ribbon), we provide a Tool bar instead.


### Shortcut keys

Shortcut keys are assigned by default for the Subversion commands.\
You may [edit the shortcuts mapping](https://github.com/msofficesvn/msofficesvn/wiki/CustomSetting.md) if you want.


### Option settings

The following option settings are available.

* Turn on/off displaying a message asking data file saving while performing a command.
* Turn on/off closing and reopening the data file in performing commit command.
* Turn on/off auto closing of the progress dialog box in the end of performing `Update`, `Commit`.

Instructions for those settings to be edited are given by the [customization documentation page](https://github.com/msofficesvn/msofficesvn/wiki/CustomSetting.md).


## Known limitations

The add-ins apply the commands to only the active document or book, so you can't use it when you wish to edit multiple files and commit them at the same time to make a "change set".
