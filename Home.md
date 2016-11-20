Welcome to the SettingsMogul wiki!

This programs biggest purpose for ME is to catch windows and mac users and make possible a smooth transition to Linux or any other free and secure OS together with a program they already feel home and confortable with.
 
When opening the program you will be presented with a dialog that ask you for a database and a password. An option is to use a extra keyfile just like one can in KeepassX. Unlike KeepassX (wish i recomend warmly) the database can also be set to open without password

When the program open the database there is a group and file tree on the left just like in KeepassX. And also like in KeypassX this are sortable nestable groups with an ability to asign icons to. The upper toolbar has menues and an optional iconbar that can be populated with menue objects of choice.

==============================================
File > save

File > save as

File > import settings file

File > export settings file

File > import database for merge

File > import keyfile // windows keyfile without melting it to the registery

===============================================
Edit > undo

Edit > redo

Edit > search // by regexpress. can be limited to group/groups by selection in the tree

Edit > search in time // pops up dialog where you can put in time range. can be limmited to group/groups and regexp by selection in the tree and input in regexpress dialog.

Edit > setting // edit timestamp, history, notes etc of an setings item, group or whole sheet. This can also be accessed by doubleclicking on the item in the tree.

Edit > Keyfiles in regedit+

Edit > Mogul-settings/ Here you can set default sorting options, theme, font size, encryption. Here you also can choose items for the iconbased quick toolbar from the menu items. Also choose if the groups are called libraries or whatever in what level in the hierarki. Default is OS>Version>Host>user. This can be overridden in the tree by context menu > rename. > choose icon. Also keybindings can be asined for every menue item.

===============================================
Tools > settings collector // Lets you stepp around in your different settings sheets and collect "settings" in a "virtual" settings sheet. With every setting comes the settings true file and location. The collected settings are changed and the change time stamped in sync with changes in the "virtual" sheet. This sync goes both ways. every change has a history both front and backward in the undo and redo history if not explict erased.

Tools > create settings modes // here you can create one click settings modes that you can use to quickly change a lot of settings in one time.

Tools > Apply setting modes // here you can change many settings at ones and even install program suits in OS that suports it. Like Linux :) this commes with a optional fallback safe where changes are reverted after one reboot/logout-in/optional-time if not confirmed as acepted.

Tools > regedit+ // edit register keys and have option to import keys and timestamp them. All changes are saved in the database and sorted under OS, host and time of change

Tools > regfiles creater. // a tool to collect registry keys and values to create regfiles.

Tools > registry diff. // tool to record differenses in window registry.

Tools > registry cleaner with option to make backup regfiles for easy revert

Tools > External settings manager recorder.// where you can use external settings manager tru Mogul and record changes, This is plugin system based  

Tools > install of settings manager plugin. // option to uninstall one

Tools > import of commands. //siffting trough commandline history and allow to save and tag commands. Also can import Aliases from .bashrc and Ali's Aliases file. User with sudo rights or have other users password can import from root or user account 

Tools > build aliases // gives access to collected commands and lets you build and export aliases to .bashrc or ecvivalent and Ali's Aliases file for use in shell. User with sudo rights or with other users password can export to root or other user account.

================================================
About > About Mogul. Link to SettingsMogul at github and mention of all contributors. Also tells what language it is coded in.

About > System sumary.

=============================================
the settings edit pane can be split up to at most 4 panes where one can edit atributes of a settings sheet or copair and even do diffs between different settings modes and the tree can be hidden

Also there is of cource a command line interface for all thees functions