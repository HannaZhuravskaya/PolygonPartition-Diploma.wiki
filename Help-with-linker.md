As we all know, before compiling a project, the compiler needs to know where the headers are located. It is also true that the linker needs to know where the .lib files are located, and the lib file names before linking. These need to be specified in the Project Properties
1. Go to Configuration Properties-CC++-General and set the path for the header (.h) files in Additional Include Directories (Note PATH, not file name or extension.).
2. Go to Configuration Properties-Linker-Input and set the .lib file in Additional Dependencies.
3. Go to Configuration Properties-Linker-General and set the path for the .lib files in  Additional Library Directories.
4. Header files don't get added automatically. Remember to add codes like #include .h in the project at proper place.

#### **!!!** Check Additional Dependencies for each configuration.