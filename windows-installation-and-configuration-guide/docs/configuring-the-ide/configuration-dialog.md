# The Configuration Dialog Box

The **Configuration** dialog box is displayed from the Session by selecting **Configure** from the **Options** menu. The dialog box presents many of the interpreter's [configuration parameters](../../dyalog-configuration-guide/configuration-parameters/configuration-parameters.md), grouped into tabs; changing a setting and clicking **OK** updates the corresponding parameter. Each tab is described in its own section.

Some tabs are present only in the Unicode edition or only in the Classic edition, as noted in their headings.

## General Tab

![configuration dialog general tab](../img/configuration-dialog-general-tab.png)

Table: Configuration dialog box – General tab

|Label|Parameter|Description|
|---|---|---|
|Recently used file list size|[File_Stack_Size](../../dyalog-configuration-guide/configuration-parameters/file-stack-size.md)|Specifies the number of the most recently used workspaces displayed on the **File** menu|
|Underline URLs and links|[URLHighlight](../../dyalog-configuration-guide/configuration-parameters/urlhighlight.md)|Specifies whether URLs and links are highlighted in Session and Edit windows|
|Display Value Tips|[Enabled](../../dyalog-configuration-guide/configuration-parameters/valuetips/enabled.md)|Specifies whether Value Tips are enabled|
|Display Value Tips after|[Delay](../../dyalog-configuration-guide/configuration-parameters/valuetips/delay.md)|Specifies the delay before Dyalog displays a Value Tip|
|Colour Scheme|[ColourScheme](../../dyalog-configuration-guide/configuration-parameters/valuetips/colourscheme.md)|Specifies the colour scheme used to display Value Tips|
|Enable DPI Scaling of the interpreter and development environment|[AutoDPI](../../dyalog-configuration-guide/configuration-parameters/autodpi.md)|Specifies whether DPI scaling is enabled for the Session|
|Enable DPI scaling of GUI application|[Dyalog_Pixel_Type](../../dyalog-configuration-guide/configuration-parameters/dyalog-pixel-type.md)|Determines whether a Coord value of `'Pixel'` is treated as `'ScaledPixel'` or `'RealPixel'`|
|Configuration saved in|[IniFile](../../dyalog-configuration-guide/configuration-parameters/inifile.md)|Specifies the full pathname of the Registry folder used by Dyalog|

## Unicode Input Tab (Unicode)

The Unicode edition can select your APL keyboard each time you start Dyalog. To choose this option, select one of your installed APL keyboards, select the **Activate selected keyboard** checkbox, and then click **OK**.

![configuration dialog unicode input tab](../img/configuration-dialog-unicode-input-tab.png)

Table: Configuration dialog box – Unicode Input tab

|Label|Parameter|Description|
|---|---|---|
|Activate selected keyboard|[InitialKeyboardLayoutInUse](../../dyalog-configuration-guide/configuration-parameters/initialkeyboardlayoutinuse.md)|If checked, the specified APL keyboard is activated on start-up|
|Show keyboards for all Languages|[InitialKeyboardLayoutShowAll](../../dyalog-configuration-guide/configuration-parameters/initialkeyboardlayoutshowall.md)|If checked, all installed keyboards are displayed. Otherwise, only Dyalog keyboards are shown|
|Keyboard|[InitialKeyboardLayout](../../dyalog-configuration-guide/configuration-parameters/initialkeyboardlayout.md)|The APL keyboard to be selected|
|Configure Layout|&nbsp;|Displays the [Input Method Editor Properties dialog box](#input-method-editor-properties-dialog-box)|

### Input Method Editor Properties Dialog Box

![IME properties](../img/ime-properties.png)

Table: Configuration dialog box – Unicode Input tab (Input Method Editor Properties dialog box)

|Label|Parameter|Description|
|---|---|---|
|Use Ctrl+X,C,V for clipboard|[UseXCV](../../dyalog-configuration-guide/configuration-parameters/usexcv.md)|Specifies whether the commonly used keystrokes for copy, cut, and paste are recognised as such|
|Enable Backtick Keyboard introducer|&nbsp;|Enables the [backtick keyboard](../../windows-ui-guide/ime-configuration.md#backtick-keyboard), in which the backtick character introduces APL glyphs|
|Enable Overstrikes|[ResolveOverstrikes](../../dyalog-configuration-guide/configuration-parameters/resolveoverstrikes.md)|Specifies whether (`1`) or not (`0`) overstrikes are enabled|
|Overstrikes do not require the OS introducer key|&nbsp;|Specifies whether the IME identifies overstrikes automatically (`1`), or requires the **&lt;OS&gt;** key (by default <kbd>Ctrl</kbd>+<kbd>Bksp</kbd>) to signal an overstrike (`0`)|
|Use Overstrike popup|[OverstrikesPopup](../../dyalog-configuration-guide/configuration-parameters/overstrikespopup.md)|Specifies whether (`1`) or not (`0`) the overstrike popup is used|

## Input Tab (Classic)

![configuration dialog input tab](../img/configuration-dialog-input-tab.png)

Table: Configuration dialog box – Input tab

|Label                  |Parameter                                           |Description|
|-----------------------|----------------------------------------------------|------------------------------------------------------------------|
|Input table search path|[APLKeys](../../dyalog-configuration-guide/configuration-parameters/aplkeys.md)|A list of directories to be searched for the specified input table|
|Input table file       |[APLK](../../dyalog-configuration-guide/configuration-parameters/aplk.md)      |The name of the input table file (`.DIN`)|

## Output Tab (Classic)

![configuration dialog output tab](../img/configuration-dialog-output-tab.png)

Table: Configuration dialog box – Output tab

|Label                   |Parameter                                             |Description|
|------------------------|------------------------------------------------------|-------------------------------------------------------------------|
|Output table search path|[APLTrans](../../dyalog-configuration-guide/configuration-parameters/apltrans.md)|A list of directories to be searched for the specified output table|
|Output table file       |[APLT](../../dyalog-configuration-guide/configuration-parameters/aplt.md)        |The name of the output table file (`.DOT`)|

## Keyboard Shortcuts Tab

![configuration dialog keyboard shortcuts tab](../img/configuration-dialog-keyboard-shortcuts-tab.png)

To alter the keystroke associated with a particular action, select the action and press the keystroke. For example, to change the keystroke associated with the action **&lt;UA&gt;** (undo all changes) from (None) to <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>u</kbd>, select the corresponding row in the list and press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>u</kbd>. If **Confirm before Overwrite** is checked, you are prompted to confirm or cancel before each change is written back to the Registry.

Clicking a column heading sorts the list on that column, and <kbd>Shift</kbd>+click sorts it in reverse order.

## Saved Responses Tab

![configuration dialog saved responses tab](../img/configuration-dialog-saved-responses-tab.png)

The **Saved Responses** tab of the **Configuration** dialog box is used to remove preferences that you have established.

In this example, the user has chosen to save a text file with a `.h` extension as text in the workspace and, by checking the option **Save this response for all files with a ".h" extension**, saved this as a preference for all such text files. Similarly, the user has checked the option **Do not show this message again** when responding to the warning dialog box **Saving as text will ...**.

To reverse these decisions, even temporarily, select the corresponding option or preference names and click **Delete**. The names are self-explanatory and are not listed here.

![saved responses1](../img/saved-responses1.png)

![saved responses2](../img/saved-responses2.png)

## Workspace Tab

![configuration dialog workspace tab](../img/configuration-dialog-workspace-tab.png)

Table: Configuration dialog box – Workspace tab

|Label                 |Parameter                                         |Description|
|----------------------|--------------------------------------------------|-------------------------------------------------------------------------------------------------|
|Workspace search path |[WSPath](../../dyalog-configuration-guide/configuration-parameters/wspath.md)|A list of directories to be searched for the specified workspace when you use `)LOAD`|
|Maximum workspace size|[MaxWS](../../dyalog-configuration-guide/configuration-parameters/maxws.md)  |The maximum size of the workspace|

## Help/DMX Tab

![configuration dialog help dmx tab](../img/configuration-dialog-help-dmx-tab.png)

Table: Configuration dialog box – Help/DMX tab

|Label|Parameter|Description|
|---|---|---|
|DMX messages should go to|[DMXOutputOnError](../../dyalog-configuration-guide/configuration-parameters/dmxoutputonerror.md)|If checked, these boxes cause Dyalog to display [`⎕DMX`](../../language-reference-guide/system-functions/dmx.md) messages in the corresponding window(s)|
|Use Microsoft's documentation centre for non-Dyalog topics|[UseExternalHelpURL](../../dyalog-configuration-guide/configuration-parameters/useexternalhelpurl.md)|If checked, Dyalog looks for help on external objects at Microsoft's documentation centre, which is identified by the specified URL|
|URL|[ExternalHelpURL](../../dyalog-configuration-guide/configuration-parameters/externalhelpurl.md)|The URL for the documentation centre|

## Windows Tab

![configuration dialog windows tab](../img/configuration-dialog-windows-tab.png)

Table: Configuration dialog box – Windows tab (Edit Windows panel)

|Label   |Parameter                                                       |Description|
|--------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
|Width   |[Edit_Cols](../../dyalog-configuration-guide/configuration-parameters/edit-cols.md)        |The maximum number of columns displayed in a new Edit window|
|Height  |[Edit_Rows](../../dyalog-configuration-guide/configuration-parameters/edit-rows.md)        |The maximum number of rows displayed in a new Edit window|
|X Pos   |[Edit_First_X](../../dyalog-configuration-guide/configuration-parameters/edit-first-x.md)  |The initial horizontal position in characters of the first Edit window|
|Y Pos   |[Edit_First_Y](../../dyalog-configuration-guide/configuration-parameters/edit-first-y.md)  |The initial vertical position in characters of the first Edit window|
|X Offset|[Edit_Offset_X](../../dyalog-configuration-guide/configuration-parameters/edit-offset-x.md)|The initial horizontal position in characters of the second and subsequent Edit windows relative to the previous one|
|Y Offset|[Edit_Offset_Y](../../dyalog-configuration-guide/configuration-parameters/edit-offset-y.md)|The initial vertical position in characters of the second and subsequent Edit windows relative to the previous one|

Table: Configuration dialog box – Windows tab (Trace Windows panel)

|Label   |Parameter                                                         |Description|
|--------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
|X Pos   |[Trace_First_X](../../dyalog-configuration-guide/configuration-parameters/trace-first-x.md)  |The initial horizontal position in characters of the first Trace window|
|Y Pos   |[Trace_First_Y](../../dyalog-configuration-guide/configuration-parameters/trace-first-y.md)  |The initial vertical position in characters of the first Trace window|
|X Offset|[Trace_Offset_X](../../dyalog-configuration-guide/configuration-parameters/trace-offset-x.md)|The initial horizontal position in characters of the second and subsequent Trace windows relative to the previous one|
|Y Offset|[Trace_Offset_Y](../../dyalog-configuration-guide/configuration-parameters/trace-offset-y.md)|The initial vertical position in characters of the second and subsequent Trace windows relative to the previous one|

Table: Configuration dialog box – Windows tab (QuadSM Window panel)

|Label |Parameter                                           |Description|
|------|----------------------------------------------------|--------------------------------------------|
|Width |[SM_Cols](../../dyalog-configuration-guide/configuration-parameters/sm-cols.md)|The width of the [`⎕SM`](../../language-reference-guide/system-functions/sm.md) window|
|Height|[SM_Rows](../../dyalog-configuration-guide/configuration-parameters/sm-rows.md)|The height of the `⎕SM` window|

## Session Tab

![configuration dialog session tab](../img/configuration-dialog-session-tab.png)

Table: Configuration dialog box – Session tab

|Label|Parameter|Description|
|---|---|---|
|[`⎕IO`](../../language-reference-guide/system-functions/io.md)|[Default_IO](../../dyalog-configuration-guide/configuration-parameters/default-io.md)|The value of `⎕IO` in a clear workspace|
|[`⎕ML`](../../language-reference-guide/system-functions/ml.md)|[Default_ML](../../dyalog-configuration-guide/configuration-parameters/default-ml.md)|The value of `⎕ML` in a clear workspace|
|[`⎕PP`](../../language-reference-guide/system-functions/pp.md)|[Default_PP](../../dyalog-configuration-guide/configuration-parameters/default-pp.md)|The value of `⎕PP` in a clear workspace|
|[`⎕RTL`](../../language-reference-guide/system-functions/rtl.md)|[Default_RTL](../../dyalog-configuration-guide/configuration-parameters/default-rtl.md)|The value of `⎕RTL` in a clear workspace|
|[`⎕DIV`](../../language-reference-guide/system-functions/div.md)|[Default_DIV](../../dyalog-configuration-guide/configuration-parameters/default-div.md)|The value of `⎕DIV` in a clear workspace|
|[`⎕FR`](../../language-reference-guide/system-functions/fr.md)|[Default_FR](../../dyalog-configuration-guide/configuration-parameters/default-fr.md)|The value of `⎕FR` in a clear workspace|
|[`⎕WX`](../../language-reference-guide/system-functions/wx.md)|[Default_WX](../../dyalog-configuration-guide/configuration-parameters/default-wx.md)|The value of `⎕WX` in a clear workspace|
|Auto PW|[Auto_PW](../../dyalog-configuration-guide/configuration-parameters/auto-pw.md)|If checked, the value of [`⎕PW`](../../language-reference-guide/system-functions/pw.md) is dynamic and depends on the width of the Session window|
|Input buffer size|[Input_Size](../../dyalog-configuration-guide/configuration-parameters/input-size.md)|The size of the buffer used to store marked lines (lines awaiting execution) in the Session|
|History size|[History_Size](../../dyalog-configuration-guide/configuration-parameters/history-size.md)|The size of the buffer used to store previously entered (input) lines in the Session|
|PFKey buffer size|[PFKey_Size](../../dyalog-configuration-guide/configuration-parameters/pfkey-size.md)|The size of the buffer used to store PFKey definitions ([`⎕PFKEY`](../../language-reference-guide/system-functions/pfkey.md))|
|Confirm on Deletion from Session log|[Confirm_Session_Delete](../../dyalog-configuration-guide/configuration-parameters/confirm-session-delete.md)|Specifies whether you are prompted to confirm the deletion of a line from the Session (and Session log)|
|Session log size|[Log_Size](../../dyalog-configuration-guide/configuration-parameters/log-size.md)|The size of the Session log buffer|
|Session file|[Session_File](../../dyalog-configuration-guide/configuration-parameters/session-file.md)|The name of the session file in which the definition of the session object ([`⎕SE`](../../language-reference-guide/system-functions/se.md)) is stored|
|Use log file|[Log_File_InUse](../../dyalog-configuration-guide/configuration-parameters/log-file-inuse.md)|Specifies whether the Session log is saved in a session log file|
|Use log file|[Log_File](../../dyalog-configuration-guide/configuration-parameters/log-file.md)|The full pathname of the Session log file|
|Multiline Input|[Dyalog_LineEditor_Mode](../../dyalog-configuration-guide/configuration-parameters/dyalog-lineeditor-mode.md)|Specifies whether multi-line input is enabled in the Session|

The size-related values on the **Session** tab are specified as an integer followed by one of `K`, `M`, `G`, `T`, `P`, or `E`. If no suffix is given, the default is `K` (kilobytes).

## Trace/Edit Tab

![configuration dialog trace edit tab](../img/configuration-dialog-trace-edit-tab.png)

Table: Configuration dialog box – Trace/Edit tab

|Label|Parameter|Description|
|---|---|---|
|Allow floating edit windows|[DockableEditWindows](../../dyalog-configuration-guide/configuration-parameters/dockableeditwindows.md)|Allows individual Edit windows to be undocked from (and re-docked in) the main Edit window|
|Show status bars|[StatusOnEdit](../../dyalog-configuration-guide/configuration-parameters/statusonedit.md)|Specifies whether status bars are displayed along the bottom of individual Edit windows|
|Show tool bars|[ToolBarsOnEdit](../../dyalog-configuration-guide/configuration-parameters/toolbarsonedit.md)|Specifies whether tool bars are displayed along the top of individual Edit windows|
|Show trace stack on error|[Trace_On_Error](../../dyalog-configuration-guide/configuration-parameters/trace-on-error.md)|Specifies whether the Debugger is automatically invoked when an error or stop occurs in a defined function|
|Allow search to wrap|[WrapSearch](../../dyalog-configuration-guide/configuration-parameters/wrapsearch.md)|Specifies whether Search/Replace in the Editor stops at the top or bottom of the text, or continues from the start or end as appropriate|
|Show message box if text wraps|[WrapSearchMsgBox](../../dyalog-configuration-guide/configuration-parameters/wrapsearchmsgbox.md)|Specifies whether a message box is displayed to inform the user when the search wraps|
|Warn if trace stack bigger than|[Trace_Level_Warn](../../dyalog-configuration-guide/configuration-parameters/trace-level-warn.md)|Specifies the maximum stack size for automatic deployment of the Debugger|
|Confirm edit window close on Close|[Confirm_Close](../../dyalog-configuration-guide/configuration-parameters/confirm-close.md)|Specifies whether a confirmation dialog box is displayed if the user alters the contents of an Edit window and then closes it without saving|
|Confirm edit window close on Edit (and Fix)|[Confirm_Fix](../../dyalog-configuration-guide/configuration-parameters/confirm-fix.md)|Specifies whether a confirmation dialog box is displayed if the user alters the contents of an Edit window and then saves it using **Fix** or **Exit**|
|Confirm edit window close on Abort|[Confirm_Abort](../../dyalog-configuration-guide/configuration-parameters/confirm-abort.md)|Specifies whether a confirmation dialog box is displayed if the user alters the contents of an Edit window and then aborts the edit session|
|Autoformat functions|[AutoFormat](../../dyalog-configuration-guide/configuration-parameters/autoformat.md)|Selects automatic indentation for control structures when a function is opened for editing|
|Autoindent|[AutoIndent](../../dyalog-configuration-guide/configuration-parameters/autoindent.md)|Selects semi-automatic indentation for control structures while editing|
|Double-click to Edit|[DoubleClickEdit](../../dyalog-configuration-guide/configuration-parameters/doubleclickedit.md)|Specifies whether double-clicking a name invokes the Editor|
|Skip blank lines when tracing|[SkipLines](../../dyalog-configuration-guide/configuration-parameters/skiplines.md)|Specifies whether the Debugger skips blank lines|
|Skip comment lines when tracing|[SkipLines](../../dyalog-configuration-guide/configuration-parameters/skiplines.md)|Specifies whether the Debugger skips comment lines|
|Skip locals lines when tracing|[SkipLines](../../dyalog-configuration-guide/configuration-parameters/skiplines.md)|Specifies whether the Debugger skips locals lines|
|Limit tracer display to current function in script|[AddClassHeaders](../../dyalog-configuration-guide/configuration-parameters/addclassheaders.md)|When tracing a function in a script, the Debugger displays either only the first line of the script and the function (option enabled), or the entire script (option disabled)|
|Paste text as Unicode (Classic Edition only)|[UnicodeToClipboard](../../dyalog-configuration-guide/configuration-parameters/unicodetoclipboard.md)|Specifies whether text transferred to and from the Microsoft Windows clipboard is treated as Unicode|
|Tab stops every|[TabStops](../../dyalog-configuration-guide/configuration-parameters/tabstops.md)|The number of spaces inserted by pressing <kbd>Tab</kbd> in an Edit window|
|Exit and fix ...|[InitFullScriptSusp](../../dyalog-configuration-guide/configuration-parameters/initfullscriptsusp.md)|Specifies what fixing a suspended script re-fixes, as described in [Fixing Scripts](#fixing-scripts)|
|If not ...|[InitFullScriptNormal](../../dyalog-configuration-guide/configuration-parameters/initfullscriptnormal.md)|Specifies what fixing a script that is not suspended re-fixes, as described in [Fixing Scripts](#fixing-scripts)|

### Fixing Scripts

When you use the Editor to edit a script, such as a class or namespace, you can specify whether fixing the script and exiting the Editor re-fixes only the functions in the script, or re-executes the whole script, which re-initialises any fields or variables defined in it.

Both actions always appear on the Editor's **File** menu. You can specify which action is associated with the **&lt;EP&gt;** (<kbd>Esc</kbd>) key by selecting an option in the drop-down lists labelled:

- Exit and save changes **&lt;EP&gt;** in a suspended class or namespace should fix:
- If not suspended fix:

In both cases, you can select either **Only Functions** or **Everything**.

The labels of the corresponding items on the Editor's [**File** menu](../../windows-ui-guide/editor.md#the-file-menu-editing-a-script) change according to which behaviour applies. If you specify a keystroke for **&lt;S1&gt;** on the **Keyboard Shortcuts** tab, that keystroke is associated with the unselected action.

## Auto Complete Tab

![configuration dialog auto complete tab](../img/configuration-dialog-auto-complete-tab.png)

To enter values in the **OK Key** and **Cancel Key** fields, click the field and then press the keystroke.

Table: Configuration dialog box – Auto Complete tab

|Label|Parameter|Description|
|---|---|---|
|Use Auto Complete|[Enabled](../../dyalog-configuration-guide/configuration-parameters/autocomplete/enabled.md)|Specifies whether autocompletion is enabled|
|Make suggestions after|[PrefixSize](../../dyalog-configuration-guide/configuration-parameters/autocomplete/prefixsize.md)|Specifies the number of characters you must enter before autocompletion begins to make suggestions|
|Delay completion for|[KeyboardInputDelay](../../dyalog-configuration-guide/configuration-parameters/keyboardinputdelay.md)|Specifies the delay in milliseconds before autocompletion begins to make suggestions|
|Suggest up to|[Rows](../../dyalog-configuration-guide/configuration-parameters/autocomplete/rows.md)|Specifies the maximum number of rows (height) in the autocompletion suggestion box|
|Show up to|[Cols](../../dyalog-configuration-guide/configuration-parameters/autocomplete/cols.md)|Specifies the maximum number of columns (width) in the autocompletion suggestion box|
|Keep History|[History](../../dyalog-configuration-guide/configuration-parameters/autocomplete/history.md)|Specifies whether a list of previous autocompletions is kept|
|History Length|[HistorySize](../../dyalog-configuration-guide/configuration-parameters/autocomplete/historysize.md)|Specifies the number of previous autocompletions that are kept|
|Include filenames|[ShowFiles](../../dyalog-configuration-guide/configuration-parameters/autocomplete/showfiles.md)|Specifies whether autocompletion suggests directory and file names for the `)LOAD`, `)COPY`, and `)DROP` system commands|
|OK Key|[CompleteKey1](../../dyalog-configuration-guide/configuration-parameters/autocomplete/completekey1.md) [CompleteKey2](../../dyalog-configuration-guide/configuration-parameters/autocomplete/completekey2.md)|Specifies two possible keys that can be used to select the current option from the autocompletion suggestion box|
|Cancel Key|[CancelKey1](../../dyalog-configuration-guide/configuration-parameters/autocomplete/cancelkey1.md) [CancelKey2](../../dyalog-configuration-guide/configuration-parameters/autocomplete/cancelkey2.md)|Specifies two possible keys that can be used to cancel (hide) the autocompletion suggestion box|
|Common Key|[CommonKey1](../../dyalog-configuration-guide/configuration-parameters/autocomplete/commonkey1.md)|Specifies the key that completes the *common prefix*|

## SALT Tab

The Simple APL Library Toolkit (SALT) is a source code management system for classes and script-based namespaces. SPICE uses SALT to manage development tools that plug in to the Session.

![configuration dialog salt tab](../img/configuration-dialog-salt-tab.png)

Table: Configuration dialog box – SALT tab

|Label|Parameter|Description|
|---|---|---|
|Enable Salt|AddSALT|Specifies whether SALT is enabled|
|Compare command line:|CompareCMD|The command line for a third-party file comparison tool to be used to compare two versions of a file|
|Editor command line:|Editor|The name of the program used to edit script files (default `Notepad`)|
|Source folders:|SourceFolder|A list of folders to be searched for source code, which sets the SALT working directory. To include source files from the current working directory, include `.` on a separate line|

## User Commands Tab

![configuration dialog user commands tab](../img/configuration-dialog-user-commands-tab.png)

This tab specifies and organises a list of folders that contain user command files. When you issue a user command, these folders are searched for the source of the command in the order in which they appear in the list.

Table: Configuration dialog box – User Commands tab

|Label         |Parameter         |Description|
|--------------|------------------|---------------------------------------------------------------------------------------------|
|Source Folders|SALT\CommandFolder|The folders that are searched for user commands|

## Object Syntax Tab

![configuration dialog object syntax tab](../img/configuration-dialog-object-syntax-tab.png)

The **Object Syntax** tab of the **Configuration** dialog box is used to set your *default preferences* for object syntax. Use **Options > Object Syntax** to change the settings for the current workspace.

Table: Configuration dialog box – Object Syntax tab

|Label|Parameter|Description|
|---|---|---|
|Expose properties of GUI Namespaces|[Default_WX](../../dyalog-configuration-guide/configuration-parameters/default-wx.md)|Specifies the value of `⎕WX` in a clear workspace|
|Expose properties of Root|[PropertyExposeRoot](../../dyalog-configuration-guide/configuration-parameters/propertyexposeroot.md)|Specifies whether the names of properties, methods, and events of the Root object are exposed|
|Expose properties of Session Namespace|[PropertyExposeSE](../../dyalog-configuration-guide/configuration-parameters/propertyexposese.md)|Specifies whether the names of properties, methods, and events of the Session object are exposed|
