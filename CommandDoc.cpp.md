Welcome to the FreeCAD-0.19_pre wiki!

To edit the gui commands from file you can go to src/gui/commanddoc.cpp
At the very bottom we have the command manager 
which holds all the classes created from the generic types
Example:
DEF_STD_CMD - TO define a new command, the only parameter is class name and activated
DEF_STD_CMD_A - Has extra protected function isActive(void)
DEF_STD_CMD_C - has extra protected function Gui::Action* createAction(void)
DEF_STD_CMD_AC - Has both activated and isActive
DEF_STD_CMD_AU - has public function updateAction(int mode)
DEF_STD_CMD_ACL - has public function languageChange(), and protected functions activated, isActive, and Gui::Action * createAction
DEF_STD_CMD_ACLU - Same as acl but has public function updateAction(int mode)

There are used to create commands which are the functions to be used for the mainmenu tool bar
Example of init a code 
`DEF_STD_CMD_A(StdCmdImport)`

`StdCmdImport::StdCmdImport()`
`  : Command("Std_Import")`
`{`
  `  // setting the`
`    sGroup        = QT_TR_NOOP("File");`
`    sMenuText     = QT_TR_NOOP("&Import...");`
`    sToolTipText  = QT_TR_NOOP("Import a file in the active document");`
`    sWhatsThis    = "Std_Import";`
`    sStatusTip    = QT_TR_NOOP("Import a file in the active document");`
`    //sPixmap       = "Open";`
`    sAccel        = "Ctrl+I";`
`}`

and then set it in the Command manager at the bottom 

To change the menutool bar and how it looks go to
Workbench.cpp in FreeCADGUI module and look for the ToolBarItem 
From there you will see how the commands are set and prioratized
