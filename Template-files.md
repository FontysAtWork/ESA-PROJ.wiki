# Launch file template engine
Though the launch file mechanism of ROS is powerful it lacks one feature. Creating a parameter file and using it in the launch files. In order to make this possible a simple templating engine has been created in bash. It’s usage is quite simple. 

The faw package contains two folders; launch and templates. The launch directory is ROS’ default launch file location and this is where the template engine will place the generated files. The templates directory contains the templates for launch files. Note that files have the `.template` extension, not the launch extension. This is important because the template engine searches for files with the template extension.

**Example of a .template file**
```xml
<?xml version="1.0"?>
<launch>
    <include file="${TMP}" />
</launch>
```    
As you can see it is just a plain launch file. The only difference is the `${TMP}` tag. When the template engine is executed it will replace this tag with the corresponding value in params.sh. This file has the following structure:

```bash
#Comment only files are allowed
TMP="Example variable" #Example comment
```
The file consists of key value pairs divided by an equal sign. It is possible to place comments by prepending with the `#` character. Note that when using ROS macros the dollar sign needs to be prepended with an backslash character. For Example:

```sh
#Comment only files are allowed
TMP="\$(find faw)" #Example comment
```
## Folder support
The template engine has support for folder structures. For this to work simply create a subfolder in the templates directory and place the desired template files in that folder. When executing the template engine it will create the same file and folder structure in the launch directory.

## Executing the template engine
Executing the template engine is quite simple. To execute run the build_launch shell script from the templates folder. 

`./build_launch.sh`

## Include extension
Note that some launch files get an “include” extension. These files will be placed in generated underlying folders. The reason for the “include” extension is so these packages won’t show up when using the roslaunch command. 
These launch files are supportive launch files, and are not meant to be launched manually. 
