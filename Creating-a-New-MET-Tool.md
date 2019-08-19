The source code for individual tools resides in $MET_DIR/met/src/tools/\<category\>/\<tool name\>.
The <category> subdir can be either core, other, or tc_utils (tropical cyclone utils).

To add a new tool to the autoconf build system:

1. Create a new subdir \<category\>/new_tool

2. In the new_tool subdir, five files should be added.
* Makefile.am
* new_tool.cc
* new_tool.h
* new_tool_conf_info.cc
* new_tool_conf_info.h

3. Edit \<category\>/Makefile.am
```
SUBDIRS = \<existing tool\> \\
    ...
    \<existing_tool\> \\
    new_tool
```
