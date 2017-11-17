**Note!** This is step three in getting started posts so make sure you have downloaded the code as described in [step 2: Example project overview](Example%20Project%20overview).

#IDE Project files

All IDEs (like XCode or VisualStudio) work with project definition files. The term project can be a bit misleading. 
It's better to think about it as configuration files. A real hardware design project will most have multiple project files for block, sub-system and system level configurations. 
It's easy to change, add, remove or modify project files as needed.

The goal of a project file is to define all files used in this particular design and exclude any duplicate files and code definitions used in other configurations.
If multiple files or definitions are found in a project it will make some powerful features like code browsing and auto-complete work less well. It will also stop some features like cross project rename from working automatically.

In our [example](Example%20Project%20overview) there are three "obvious" configurations: `alu`, `block_uart` and `quad_uart` configuration project files. We will focus on the `quad_uart` configuration.

# Creating an initial project configuration

1. Start PyCharm 
2. If greeted with the following screen then click "Create New Project" ![](images/project_overview/PyCharm_Create_New_Project.png)
3. Otherwise if PyCharm already has another project open click "File->New Project..."
3. In `Location` box select the directory where you checked-out the examples files ![](images/project_overview/PyCharm_New_Project_Location.png)
4. Click "Create"
5. Click "Yes" to use existing files ![](images/project_overview/PyCharm_Accept_Existing_Files.png)
6. This open the new project and you should be greeted with an image looking something like this:
![](images/project_overview/PyCharm_Initial_Project_View.png)

## Further project configurations

For many projects the steps above creates a working configuration. For others, like in this example, some more project configurations are needed.


