**Note!** This is step three in getting started posts so make sure you have downloaded the code as described in [step 2: Example project overview](Example%20Project%20overview).

# IDE Project files

All IDEs (like XCode or VisualStudio) work with project definition files. The term project can be a bit misleading. 
It's better to think about it as configuration files. A real hardware design project will most have multiple project files for block, sub-system and system level configurations. 
It's easy to change, add, remove or modify project files as needed. At the moment Edaphic.Studio uses IntelliJ's default project file. This will change in the future.

The goal of a project file is to define all files used in this particular design and exclude any duplicate files and code definitions used in other configurations.
If multiple files or definitions are found in a project it will make some powerful features like code browsing and auto-complete work less well. It will also stop some features like cross project rename from working automatically.

In our [example](Example%20Project%20overview) there are three "obvious" configurations: `alu`, `block_uart` and `quad_uart` configuration project files. We will focus on the `quad_uart` configuration.

# Creating an initial project configuration

1. Start Intellij
2. If greeted with the following screen then click **Import Project** ![](images/project_overview/IntelliJ_Import_Project.png)
3. Otherwise if IntelliJ is already open click **File->New Project...**
4. On the Import Project screen click "Create project from existing sources" ![](images/project_overview/Intellij_create_project_from_existing_sources.png)
5. On the project location screen choose the directory you cloned in [step 2: Example project overview](Example%20Project%20overview). You can use the '...' button to browse the hierarchy. ![](images/project_overview/Intellij_project_location.png)
6. On the next screen click "Next" to accept the found source files ![](images/project_overview/Intellij_accept_project_location.png)
7. On the final screen click "Finish" ![](images/project_overview/IntelliJ_no_framework_detected.png)
6. This open the new project and you should be greeted with an image looking something like the following image. To bring up the left hand project view hit 'CTRL-1':
![](images/project_overview/PyCharm_Initial_Project_View.png)

## Further project configurations

For many projects the steps above creates a working configuration. For other projects, like in this example, some more project configurations are needed.
The issue in this project is that many file names are replicated across the different examples. See the following picture for an example.
![](images/project_overview/PyCharm_Conflicting_Files.png). Since Edaphic.Studio will parse include files it will not have enough information to know what `include "testbench.svh"` should resolve to. 

To fix these conflicting files issues we need to configure the project further so that it only deals with `quad_uart/top` files. You can exclude any file or directory that you don't want to use in the project by right clicking on it and picking 'Mark Directory as' and then 'Excluded'

1. First pick the 'alu' directory under the 'examples' area. Right click and choose 'Mark Directory as' and then 'Excluded'.![](images/project_overview/IntelliJ_exclude_alu_directory.png)
2. As in step 1 pick the 'block_uart' directory and exclude it
3. Finally open the 'quad_uart.verification.testbench' directory on the left side and right click on the 'block_uart' directory to exclude it as in step 1.
4. Your directory structure should have three excluded directories like this: ![](images/project_overview/IntelliJ_excluded_directories.png)

You have now removed any duplicated files from the example project. You can work the same way with your own project as needed.

