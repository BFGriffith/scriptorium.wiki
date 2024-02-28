# [`AppleScript` 📒 Language Guide ℹ](https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/introduction/ASLR_intro.html)
> `AppleScript` is an official Apple scripting language that facilitates automated control over scriptable MacOS applications. First introduced in System 7, it is currently included in all versions of MacOS as part of a package of system automation tools. Moreover, the term “AppleScript” may refer to the language itself, to an individual `.scpt` scripts written in the language, or (informally) to the MacOS “Open Scripting Architecture” that underlies the language…
* AppleScript is primarily a scripting language developed by Apple to do inter‑application‑communication (“IAC”) using Apple events, though AppleScript is related to but distinct from Apple events. Apple “events” are designed to exchange data between as well as control other applications in order to automate repetitive tasks…
* AppleScript has some processing abilities of its own, in addition to sending＆receiving Apple events to applications. AppleScript can do basic calculations＋text‑processing, and is extensible꞉ allowing the use of scripting additions that add new functions to the language. Mainly, however, AppleScript relies on the functionality of applications and processes to handle complex tasks. As a structured command language, AppleScript can be compared to Unix shells, the Microsoft Windows Script Host, or IBM REXX, but it is distinct from all three… Essential to its functionality is the fact that Macintosh applications publish “dictionaries” of addressable objects＆operations.
* AppleScript has some elements of procedural‑programming, object‑oriented‑programming (particularly in the construction of script objects), and natural language programming tendencies in its syntax, but does not strictly conform to any of these programming paradigms…
## [`AppleScript` ⌘ₛ 🗂️](https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html)
* An application’s scriptable elements are visible in the application’s “Scripting Dictionary” (distributed as part of the application), which can be viewed in any script editor… Elements are generally grouped into suites, according to loose functional relationships between them. There are two basic kinds of elements present in any suite꞉ classes＆commands.
  - `Classes` are scriptable objects꞉ for example, a text editing application will almost certainly have classes for windows, documents, and texts－and these classes will have properties that can be changed (window size, document background color, text font‑size, etc.), and may contain other classes (e.g. a window will contain one or more documents, a document will contain text, a text object will contain paragraphs and words＆characters).
  - `Commands`, by contrast, are instructions that can be given to scriptable objects.
    - The general format for a block of AppleScript is to `tell` a scriptable object to run a command.
All scriptable applications share a few basic commands＆objects (usually called the “Standard Suite”)꞉ such as commands to open, close, or save a file; to print something, to quit, or to set data to variables－as well as a basic application object that gives the scriptable properties of the application itself. However, many applications have numerous suites capable of performing any task the application itself can perform. In exceptional cases, applications may support plugins which include their own scripting dictionaries.
  - AppleScript was also designed with the ability to build scripts intuitively by recording user actions. Such AppleScript recordability has to be engineered into an app꞉ i.e. the app must actively support Apple events＋AppleScript recording; thus, because Finder supports AppleScript recording, it can often be useful for developers as a reference. When AppleScript Editor (“Script Editor”) is open and the “Record” 🔴 button clicked, user actions for recordable apps are converted to their equivalent AppleScript commands and output into the Script Editor window… The resulting script can then be saved and re-run to duplicate the original actions, or modified to become more generally or contingently useful.
---
* the `AppleScript` editor is typically located in `/Applications/utilities`
* If you want an `AppleScript` script to show up in the “Folder Actions” Setup utility, place the `.scpt` file in the `/Library/Scripts/Folder Action Scripts/` directory.
---
### COMMENTS
> `AppleScript` code comments can be made multiple ways… A one-line comment may begin with two hyphens `--` or (as of AppleScript 2.0 first released in MacOS X Leopard), it may also begin with a number sign `#` similarly to many shell scripting languages. This also permits a self‑contained AppleScript script to be stored as an executable text file beginning with the “[shebang](https://github.com/BFGriffith/scriptorium/wiki/%23!%EF%BC%8F%EF%BC%8A%E2%80%83shebang%E2%80%AF%E2%9D%95)” line `#!/usr/bin/osascript` For EXAMPLE꞉
```AppleScript
-- one‑line comment
# So is this! (in MacOS X Leopard or later)
```
* For comments that take up multiple lines, you may use parentheses with asterisks inside. For EXAMPLE꞉
```AppleScript
(* This is a
multiple
line
comment… *)
```
### “Hello, world!”
```AppleScript
display dialog "Hello, world!" -- a modal window with “OK”＆“Cancel” buttons
-- or
display alert "Hello, world!" -- a modal window with a single “OK” button＋icon representing the app displaying the alert…
-- or
say "Hello, world!" -- an audio message using a synthesized computer voice 💬
```
> AppleScript also has several user interface options꞉ including dialogs, alerts, or list of choices. (The character `¬`, produced by typing `⌥ Option＋return ⏎` in the Script Editor, denotes continuation of a single statement across multiple lines…)
#### Example dialog꞉
```AppleScript
-- 💬 dialog
set dialogReply to display dialog "Dialog Text" ¬
  default answer "Text Answer" ¬
  hidden answer false ¬
  buttons {"Skip", "Okay", "Cancel"} ¬
  default button "Okay" ¬
  cancel button "Skip" ¬
  with title "Dialog Window Title" ¬
  with icon note ¬
  giving up after 15
```
#### Example options list
```AppleScript
-- 📋 choose from list
set chosenListItem to choose from list {"A", "B", "3"} ¬
  with title "List Title" ¬
  with prompt "Prompt Text" ¬
  default items "B" ¬
  OK button name "Looks Good!" ¬
  cancel button name "Nope, try again" ¬
  multiple selections allowed false ¬
  with empty selection allowed
```
#### ⚠️ Example Alert
```AppleScript
-- Alert
set resultAlertReply to display alert "Alert Text" ¬
  as warning ¬
  buttons {"Skip", "Okay", "Cancel"} ¬
  default button 2 ¬
  cancel button 1 ¬
  giving up after 2
```
* Each user interaction method can return the values of buttons clicked, items chosen, or text entered for further processing… For EXAMPLE꞉
```AppleScript
display alert "Hello, world!" buttons {"Rudely decline", "Happily accept"}
set theAnswer to button returned of the result
if theAnswer is "Happily accept" then
  beep 4
else
  say "Your loss!"
end if
```
> Whereas Apple events are a way to send messages into applications, AppleScript is designed to send Apple events… Thus, in keeping with the objective of ease-of-use for beginners, the AppleScript language is designed on the “natural‑language” metaphor, much as the graphical‑user‑interface is designed around the “desktop” metaphor… Ergo, any well-written AppleScript should be clear enough to be read＆understood by anyone, as well as easily editable. The language is based largely on HyperCard’s “HyperTalk” language, albeit extended to refer not only to the HyperCard concepts of cards＆stacks, but also theoretically to any document. Toward this end, the AppleScript team introduced the “AppleEvent Object Model” (AEOM), which specifies the objects that any particular application “knows”…
* Thus, the heart of the AppleScript language consists of using terms that act as nouns＆verbs that can be combined. For example, rather than requiring a different verb to print a page, document, or range of pages (such as `printPage`, `printDocument`, `printRange`), AppleScript simply uses a single “print” verb which can be combined with an object, such as a page, a document or a range of pages…
```AppleScript
print page 1
print document 2
print pages 1 thru 5 of document 2
```
> Generally, AEOM defines a number of “objects” (such as “document” or “paragraph”) as well as corresponding actions (such as “cut” or “close”). The system also defines specific ways to refer to properties of objects, so that one can refer to the `"third paragraph of the document 'Good Day'"`, or the `"color of the last word of the front window"`… AEOM uses an application dictionary to associate the Apple events with human‑readable terms, allowing the translation back＆forth between human‑readable AppleScript 🆚 bytecode Apple events; to discover what elements of a program are scriptable, dictionaries for supported applications may be viewed… (in the Xcode or Script Editor applications, this is under File → Open Dictionary)
* To designate which application is meant to be the target of such a message, AppleScript uses a “tell” construct꞉
```AppleScript
tell application "Microsoft Word"
  quit
end tell
-- or expressed in a one‑liner infinitive꞉
tell application "Microsoft Word" to quit
```
* For events in the “Core Suite” (`activate`, `open`, `reopen`, `close`, `print`, and `quit`), the application may be supplied as the direct object to transitive commands꞉
```AppleScript
quit application "Microsoft Word"
```
* Object‑hierarchy can be expressed using nested blocks꞉
```AppleScript
tell application "QuarkXPress"
  tell document 1
    tell page 2
      tell text box 1
        set word 5 to "Apple"
      end tell
    end tell
  end tell
end tell
```
* OR using either nested prepositional phrases or a series of possessives꞉
```AppleScript
pixel 7 of row 3 of TIFF image "my bitmap"
TIFF image "my bitmap"'s 3rd row's 7th pixel
(* which
in another programming language…
might be expressed as sequential method calls
like in the following pseudocode… *)
-- getTIFF("my bitmap").getRow(3).getPixel(7);
```
> AppleScript includes syntax for ordinal counting, e.g. `the first paragraph`, as well as cardinal, e.g. `paragraph one`… Likewise, the numbers themselves can be referred to as text or numerically꞉ e.g. `five`／`fifth`／`5` are all supported; they are synonymous in AppleScript. Also, the word “`the`” can legally be used anywhere in the script in order to enhance readability꞉ it has no effect whatsoever on the functionality of the script!
## 🖲️ LAUNCHING 🚀 AppleScripts꞉
> AppleScripts can be run from a script editor, but it’s usually more convenient to run scripts directly without opening a script editor application; indeed, there’re a variety of options for doing this…
* ⌘ `Applets`꞉ AppleScripts can be saved from a script editor as applications (called “applets” or “droplets” when they accept input via drag＆drop). Applets can be run from the Dock, from the toolbar of a Finder windows, from Spotlight, from third‑party application launchers, or from any other place where applications can be run!
* 📂 `Folder Actions`꞉ Using AppleScript folder actions, scripts can be launched when specific changes occur in folders (such as adding or removing files). Folder actions can be assigned by clicking on a folder then choosing “Folder Actions Setup” from the contextual menu, though the location of this command differs slightly across MacOS versions. However, this same action can be achieved with third‑party utilities such as Hazel.
* 🚀 `Hotkey LAUNCHERS`꞉ Keyboard shortcuts can be assigned to AppleScripts in the script menu using the Keyboard & Mouse Settings Preference Pane in System Preferences. In addition, various third‑party utilities are available, e.g. `Alfred`, `FastScripts`, `Keyboard Maestro`, `QuicKeys`, `Quicksilver`, or `TextExpander` can all run AppleScripts on demand using key combinations!
* 📜 `Script MENU`꞉ This system‑wide menu provides access to AppleScripts from the MacOS menu‑bar, which can be visible no matter what application is running. (In addition, many Apple applications, some third‑party applications, and some add‑ons provide their own script menus… These may be activated in different ways, but all function in essentially the same manner…) Selecting a script from the script‑menu launches it. Since Mac OS X 10.6.x, the system‑wide script menu can be enabled from the preferences of Script Editor; in prior versions of MacOS X, it could be enabled from the AppleScript Utility application… When first enabled, the script menu displays a default library of fairly generic, functional AppleScripts, which can also be opened in Script Editor and used as examples for learning AppleScript. Scripts can be organized so that they only appear in the menu when particular applications are in the foreground.
* ⌨️ `Unix command‑line` or `launchd`꞉ AppleScripts can be run from the Unix command‑line, or from `launchd` for scheduled tasks, by using the `osascript` command‑line tool. The `osascript` tool can run compiled scripts (`.scpt` files) or plain text files (`.applescript` files which are compiled by the tool at runtime). Scripted CLI program applications can be run using the Unix `open` command.
---
## `Classes` (data‑types)
> While applications can define specialized classes (or data‑types) for AppleScript, AppleScript also has a number of built‑in classes; these basic data classes are directly supported by the AppleScript language, so they tend to be universally recognized by scriptable applications… The most common ones are as follows꞉
* 🔰 `BASIC objects`
  - `application`꞉ an application object, used mostly as a specifier for `tell` statements (e.g. `tell application "Finder" …`).
  - `script`꞉ a script object. Script objects are containers for scripts. Every AppleScript creates a script object when run, and script objects may be created within AppleScripts.
  - `class`꞉ a meta‑object that specifies the type of other objects.
  - `reference`꞉ an object that encapsulates an unevaluated object specifier that may or may not point to a valid object. Can be evaluated on‑demand by accessing its `contents` property.
* 🗄 `Standard data objects`
  - `constant`꞉ a constant value. There are a number of language‑defined constants, such as pi, tab, and linefeed.
  - `boolean`꞉ a Boolean true/false value. Actually a subclass of constant.
  - `number`꞉ a rarely used abstract superclass of integer and real.
  - `integer`꞉ an integer. Can be manipulated with built-in mathematical operators.
  - `real`꞉ a floating-point (real) number. Can be manipulated with built-in mathematical operators.
  - `date`꞉ a date and time.
  - `text`꞉ text. In versions of AppleScript before 2.0 (MacOS X 10.4 or below) the text class was distinct from string and Unicode text, and the three behaved somewhat differently; however, in 2.0 (10.5) and later, they’re all synonymous and all text is handled as being UTF‑16 Unicode‑encoded.
* 🗃 `Containers`
  - `list`꞉ an ordered list of objects. Can contain any class, including other lists and classes defined by applications.
  - `record`꞉ a keyed list of objects. Like a list, except structured as key‑value pairs. Runtime keyed access is unsupported; all keys must be compile‑time constant identifiers.
* 📂 `File system`
  - `alias`꞉ a reference to a file system object (file or folder). The alias will maintain its link to the object if the object is moved or renamed.
  - `file`꞉ a reference to a file system object (file or folder). This is a static reference, and can point to an object that does not currently exist.
  - `POSIX file`꞉ a reference to a file system object (file or folder), in plain text, using Unix (POSIX‑style) slash (`/`) notation, though this isn’t a true data‑type, as AppleScript automatically converts POSIX files to ordinary files whenever they’re used.
* 🍱 `Miscellaneous`
  - `RGB color`꞉ specifies an RGB triplet (in 16‑bit high color format), for use in commands and objects that work with colors.
  - `unit types`꞉ class that converts between standard units. For instance, a value can be defined as square yards, then converted to square feet by casting between unit types (using the as operator).
---
## Linguistic structures
> Many AppleScript processes are managed by blocks of code, wherein a block begins with a ⟦command⟧ and ends with an `end` ⟦command⟧ statement…
* `Conditionals`
```AppleScript
if x < 42 then set x to x + 1 -- simple conditional

-- or compound conditional
if x is greater than 3 then
  -- …commands
else
  -- other commands here…
end if
```
* `LOOPS`
> The repeat loop of AppleScript comes in several slightly different flavors, but they all execute the block between `repeat` and `end repeat` lines a number of times; however, the looping can be prematurely stopped with command `exit repeat`…
```AppleScript
repeat
  -- commands to be repeated here…
end repeat

repeat 10 times
  -- commands to be repeated the indicated number of times…
end repeat
```
* `Conditional LOOPS`꞉
> The block inside a `repeat while` loop executes as long as the condition evaluates to true. The condition is re‑evaluated after each execution of the block. The `repeat until` loop is otherwise identical, but the block is executed as long as the condition evaluates to false.
```AppleScript
set x to 42
repeat while x > 0
  set x to x - 1
end repeat

set x to 42
repeat until x ≤ 0
  set x to x - 1
end repeat
```
* `LOOP with a variable`
> When starting the loop, the variable is assigned to the start value. After each execution of the block, the optional step value is added to the variable, with the step value defaulting to `1`…
```AppleScript
-- repeat the block 42 times, i gets all values from 1 to 42
repeat with i from 1 to 42
  -- commands to be repeated
end repeat

-- repeat the block 4 times, with i getting values 100, 75, 50, 25
repeat with i from 100 to 25 by -25
  -- commands to be repeated 
end repeat
```
* `Enumerate a list`
> On each iteration, set the loopVariable to a new item in a given list꞉
```AppleScript
set total to 0
repeat with loopVariable in {1, 2, 3, 4, 5}
  set total to total + loopVariable
end repeat
```
* `Application` 🎯 Targeting
```AppleScript
tell application "Safari" to activate -- simple single ⌘

-- multiple／compound ⌘ₛ to Application
tell application "MyApp"
  -- multiple／compound commands for app here…
end tell
```
* `Error handling`
```AppleScript
try
  -- commands to be tested here…
on error
  -- on error commands here…
end try
```
* `ƒunctions`
> One important variation on AppleScript “block” structure comes in the form of `on` ➡ `end` blocks that are used to define handlers (function‑like subroutines). Handlers begin with `on functionName()` and end with `end functionName`, and are not executed as part of the normal script flow unless called from somewhere within the script…
```AppleScript
on myFunction(parameters here…)
  -- subroutine commands here 
end myFunction
```
* 📂 `Folder Actions` block
```AppleScript
on adding folder items to thisFolder after receiving theseItems
  -- commands to apply to the folder or items 	
end adding folder items to
```
* `Run handler`
```AppleScript
on run
  -- commands here…
end run
```
* 🏷️ `Labeled parameters` or `to` `check`
```AppleScript
on rock around the clock
  display dialog (clock as string)
end rock
-- called with꞉
rock around the current date

to check for yourNumber from bottom thru top
  if bottom ≤ yourNumber and yourNumber ≤ top then
    display dialog "Congratulations! You scored."
  end if
end check
-- called with꞉
check for 8 from 7 thru 10
```
* 📂 `Open handler`
```AppleScript
on open theItems
  repeat with thisItem in theItems
    tell application "Finder" to update thisItem
  end repeat 
end open
```
> When an AppleScript containing an “open handler” is saved as an `applet`, the “applet” becomes a `droplet`… A “droplet” can be identified in the Finder by its icon, which includes an arrow, indicating that items can be dropped onto the icon. More specifically, the droplet’s open handler is executed when files or folders are dropped onto the droplet’s icon. References to the items dropped onto the droplet’s icon are passed to the droplet’s script as the parameter of the open handler. A droplet can also be launched in the same way as an ordinary `applet` by executing its run handler…
* `Idle handler`＝a subroutine run periodically by the system when the application is idle…
```AppleScript
on idle
  -- code to execute when the script’s execution has completed
  return 60 -- number of seconds to pause before executing the idle handler again
end idle
```
> An “idle handler” can be used in `applets` or `droplets` saved as stay‑open applets, and is useful for scripts that watch for particular data or events. The length of the idle time is 30 seconds by default, but can be changed by including a `return ?` statement at the end of the subroutine as in the preceding example, whereing ? is the number of seconds the system should wait before running the handler again.
* `Quit handler`＝runs when the “applet” receives a “Quit” request; this can be used to save data or do other final tasks before quitting…
```AppleScript
on quit
  -- commands to execute before the script quits…
  continue quit -- required for the script to actually quit
end quit
```
* `Script objects`
> Script objects can use the same `tell` structures that’re used for application objects, and can be loaded from or saved to files; runtime execution time can be reduced in some cases by using script objects…
```AppleScript
script scriptName
  -- commands＆handlers specific to the script…
end script
```
## VARIABLES꞉
> AppleScript variables are not strictly typed, and do not need to be declared; they can take any data‑type (including scripts＆functions). For EXAMPLE꞉
```AppleScript
set variable1 to 1 -- create an integer variable called variable1
set variable42 to "Meaning of life" -- create a text variable called variable42
copy {17, "doubleday"} to variable3 -- create a list variable called variable3
set {variable4, variable5} to variable3 -- copy the list items of variable3 into separate variables variable4 and variable5
set variable6 to script myScript -- set a variable to an instance of a script
```
* AppleScript objects are full objects꞉ they can encapsulate methods＆data＋inherit data＆behavior from a “parent” script.
* However, subroutines cannot be called directly from application `tell` blocks; use the `my` or `of me` keywords to do so. For EXAMPLE꞉
```AppleScript
tell application "Finder"
  set x to my myHandler()
  -- or, alternatively…
  set x to myHandler() of me
end tell

on myHandler()
  -- commands here…
end myHandler
-- Scripting additional commands can reduce errors plus sometimes improve performance!
tell application "Finder"
  set anyNumber to my (random number from 5 to 50)
end tell
```
---
### Scriptable core system applications꞉
> These background-only applications, packaged with MacOS, are used to allow AppleScript to access features that wouldn’t normally be scriptable; as of Mac OS X 10.6.3 they include scriptable applications for…
* `VoiceOver` (scriptable auditory and braille screen reader package)
* `System Events` (control of non-scriptable applications and access to certain system functions and basic file operations)
* `Printer Setup Utility` (scriptable utility for handling print jobs)
* `Image Events` (core image manipulation)
* `HelpViewer` (scriptable utility for showing help displays)
* `Database Events` (minimal SQLite3 database interface)
* `AppleScript Utility` (for scripting a few AppleScript related preferences)
### 🤖 Automator 📋
> 🦾 It’s relevant to note here that this graphical, modular editing environment in which “workflows” are built up from “actions” is intended to duplicate many of the functions of AppleScript without the necessity for programming knowledge; `Automator` even has an action specifically designed to contain＆run AppleScripts, which is particularly useful for tasks that’re too complex for Automator’s simplified framework…
---
* This article uses some material from the “[AppleScript](https://en.wikipedia.org/wiki/AppleScript)” Wikipedia article, which is released under a Creative Commons Attribution＋Share‑Alike License and／or the GNU Free Documentation License, and this repository’s other contents (including most other articles included in its “Wiki”) are released under an even more permissive public‑domain license…