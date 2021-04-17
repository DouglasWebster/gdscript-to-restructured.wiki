# Creating the _re_**Structured**_Text_ files from the Godot Project

The [gdscripts-docs-maker](https://github.com/GDQuest/gdscript-docs-maker) has full instructions on using the original tools to create reference files, as well as generating markdown and Hugo files if that type of output is required.  Using that program will generate the same reference documentation as the version included in this repository.

This version does not create stand alone reference.json files but carries out the whole process of generating the _re_**Structured**_Text_ files in one pass.

All that means is that if you use the original (which is much more likely to be up to date with any changes in the Godot format than mine) you may want to delete the markup files generated for ```Collector.gd,  ReferenceCollector.gd and ReferenceCollectorCLI.gd``` the see [Using the gdscript2rest tool](https://github.com/DouglasWebster/gdscript-to-restructured/wiki/using-gdscript2rest) for instructions on how to proceed.

Irrespective of which version used I recommend that you have the following layout in your documentation project folder

```
sample-doc-project/
┣ docs/
┣ godot-scripts/
┃ ┣ Collector.gd
┃ ┣ README.md
┃ ┣ ReferenceCollector.gd
┃ ┗ ReferenceCollectorCLI.gd
┣ .gitignore
┣ LICENSE
┣ README.md
┣ generate_reference
┗ generate_reference.bat
```

Where the godot-scripts folder and generate-reference are copied either from the original or from this repository.

The godot-scripts folder holds the scripts that will be temporarily imported into your Godot project to create the dump of the required project GDScript files.

The generate-reference is a script file that that will create the reference.json file that is the basis for creating the reStructuredText documentation.

See the [README](https://github.com/DouglasWebster/gdscript-to-restructured) file for instructions on using the script files

### For Linux/Mac users
The -o option and -d options I find useful for splitting up the code when used together.  For example, say in your game you have all the enemies in a folder called baddies and all main characters in a folder called goodies then running:
```
generate_reference $GodotGameProjectDirectory -o docs/source/api/baddies -d baddies
```
followed by:
```
generate_reference $GodotGameProjectDirectory -o docs/source/api/goodies -d goodies
```

Will give the following folder structure
```
sample-doc-project/
┣ docs/
┃ ┗source/
┃   ┗ api
┃     ┣ baddies
┃     ┃  ┣ reference.json
┃     ┃  ┗ (all your baddies .rst files)
┃     ┗  goodies
┃     ┃  ┣ reference.json
┃        ┗ (all your goodies .rst files) 
┣ godot-scripts/
┃ ┣ Collector.gd
┃ ┣ README.md
┃ ┣ ReferenceCollector.gd
┃ ┗ ReferenceCollectorCLI.gd
┣ .gitignore
┣ LICENSE
┣ README.md
┗  generate_reference
```
With distinct references to your goodies and baddies scripts.

Running generate_reference without any options will create a reference.json in the current working directory of all the GDScript files in the project.

## Windows users
 I have tried to convert the generate_reference.bat file to create the reStructuredText files in one go.  If you run `generate_reference.bat -h` then you should see the help documentation detailing usage and options.

Unfortunately, due to the limitations of batch files in Windows this version is unable to split the documentation as shown above.

I find that this has to be run in a _cmd_ window; using a _Powershell_ window gives all sorts of error messages.  I'm not a big fan of windows so don't really know batch programming to any depth hence this is my best effort at creating a simple one step interface.  Anyone with the ability who want's to take it on and polish it up i.e get it working reliably, please feel free.