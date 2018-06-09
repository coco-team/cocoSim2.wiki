# Menu classes

## CocosimMenu
The main menu for CoCoSim which is displayed under `Tools` menu in Simulink. The menu has the following options:

+ verify
+ Create Property: 
+ Verify using ... 
+ Simplifier
+ Compiler Validation (Experimental)
+ Compile (Experimental)
+ Check unsupported blocks
+ Preferences

## VerificationMenu

## ValidationMenu

## UnsupportedBlocksMenu

## PropertyGenerationMenu

## PreprocessingMenu

## CocosimWindowMenu

## PreferencesMenu

## PreContextMenu

This menu is invoked when the user right clicks on an empty space in the model. 

The menu has the following options:

### `VerificationMenu.displayHtmlVerificationResults`

This menu item appears after verification is finished, and displays verification results as HTML page. Its call back does the following: 

+ Reads the verification results stored in the model workspace.
+ Reads the HTML template file `src/backEnd/verification/cocoSpecVerify/utils/htmlverificationResultsTemplate.html`
+ Replaces `[(verificationResults)]` in the template with the json encoding of the verification results, and `[(modelPath)]` with the path of the model, and saves the new HTML into a temporary file.
+ Adds the requierd css and js files to the temporary folder.
+ Opens the html file using MATLAB Web browser.

### `VerificationMenu.compositionalOptions`

## `MiscellaneousMenu.replaceInportsWithSignalBuilders`
