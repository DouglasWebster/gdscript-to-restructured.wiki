# Prerequisites for using gdscript2rest.


The program expects the following environment

* python 3.7+
* Godot 3.2+

To generate the Godot file system links the utility program 
* [godot-api-refs](https://pypi.org/project/godot-api-refs/) 

should be installed.

To create the docstrings used to make the API documentation the GDScript Doc Maker utility is required.

The utility can be taken from this repository or copied from 
* [gdscripts-docs-maker](https://github.com/GDQuest/gdscript-docs-maker). 

---
For creating the Sphinx document in the Godot style the following python modules are required:
* Pygments
* Sphinx
* sphinx-notfound-page
* sphinx-rtd-theme
* sphinx-tabs