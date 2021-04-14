# Creating the references files from the Godot Project

The [gdscripts-docs-maker](https://github.com/GDQuest/gdscript-docs-maker) has full instructions on using the original tools to create the reference files, as well as generating markdown and Hugo files if that type of output is required.  Using that program will generate the same reference documentation as the version included in this repository.

There is one notable difference between my version and the original- the version in this repository ignores the script files that are temporarily loaded into the Godot project to generate the reference files.

All that means is that if you use the original (which is much more likely to be up to date with any changes in the Godot format than mine) you may want to delete the markup files generated for ```Collector.gd,  ReferenceCollector.gd and ReferenceCollectorCLI.gd```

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
┗  generate_reference
```

Where the godot-scripts folder and generate-reference are copied either from the original or from this repository.

The godot-scripts folder holds the scripts that will be temporarily imported into your Godot project to create the dump of the required project GDScript files.

The generate-reference is a script file that that will create the reference.json file that is the basis for creating the reStructuredText documentation.

Running generate_reference with the -h option will give a list of :
```
./generate_reference -h

    Generate a code reference from GDScript
    Usage:
    generate_reference $project_directory [options]

    Required arguments:

    $project_directory -- path to your Godot project directory.
    This directory or one of its subdirectories should contain a
    project.godot file.

    Options:

    -h/--help             -- Display this help message.
    -o/--output-directory -- directory path to output the documentation into.
    -d/--directory        -- Name of a directory to find files and generate the code reference in the Godot
                             project. You can use the option multiple times to generate a reference for
                             multiple directories.
    -f/--format           -- Either `markdown` or `hugo`. If `hugo`, the output document includes a TOML
                             front-matter at the top. Default: `markdown`.
    -a/--author           -- If --format is `hugo`, controls the author property in the TOML front-matter.


    Usage example:

    generate_reference ~/Repositories/other/nakama-godot/project/ -o export-nakama -d addons

    This command walks files in the res://addons directory of the Godot Nakama project, and converts it
    to markdown files output in ./export-nakama.
```

Please note that if the generate-script is taken from my repository then the options -f and -a have no effect as the end of the script which generates the documentation using gdscript_docs_maker is commented out.  

If you have taken it from my repository and want that functionality back then all you need to do is uncomment the last few lines of generate-reference.  All that will happen is you will finish up with .md files as well as .rst files.

The -o option and -d options I find useful for splitting up the code when used together.  For example, say in your game you have all the enemies in a folder called baddies and all main characters in a folder called goodies then running:
```
generate_reference $GodotGameProjectDirectory -o baddies -d baddies
```
followed by:
```
generate_reference $GodotGameProjectDirectory -o goodies -d goodies
```

Will give the following folder structure
```
sample-doc-project/
┣ baddies/
┃ ┗ reference.json
┣ docs/
┣ godot-scripts/
┃ ┣ Collector.gd
┃ ┣ README.md
┃ ┣ ReferenceCollector.gd
┃ ┗ ReferenceCollectorCLI.gd
┣ .gitignore
┣ goodies/
┃ ┗ reference.json
┣ LICENSE
┣ README.md
┗  generate_reference
```
With distinct references to your goodies and baddies scripts.

Running generate_reference without any options will create a reference.json in the current working directory of all the GDScript files in the project.

## Windows users
 I have tried to convert the generate_reference.bat file to create the reStructuredText files in one go.  If you run `generate_reference.bat -h` then you should see the help documentation detailing usage and options.

I find that this has to be run in a _cmd_ window; using a _Powershell_ window gives all sorts of error messages.  I'm not a big fan of windows so don't really know batch programming to any depth hence this is my best effort at creating a simple one step interface.  Anyone with the ability who want's to take it on and polish it up i.e get it working reliably, please feel free.