Getting used to a new IDE can take time. These pages should speed up getting started and familiarized. They go through the installation and initial setup and then uses truss - an open-source SystemVerilog project - to show how to create configurations and the most common editing techniques.

The intent of this guide is for you to follow along as we go. Let's get started!

# Installation and initial setup

Edaphic.Studio/SV is currently available from the [JetBrains’](http://www.jetbrains.com) plugin store. To use it you need to download a JetBrains IDE then install Edaphic.Studio/SV from the plugin store. You can use any of their IDEs, but in these examples, we use the free [PyCharm Community](https://www.jetbrains.com/pycharm/) IDE.

1. Download and install [PyCharm *Community Edtion*](https://www.jetbrains.com/pycharm/download/) for your operating system. 
2. If needed there are [detailed install information](https://www.jetbrains.com/help/pycharm/requirements-installation-and-launching.html).
3. Launch PyCharm - Note! The first time you launch PyCharm, there is an initial setup to walk through. These allow you to configure the basic look and feel of the IDE. All settings are easy to change later so choosing the default options works.
   *) If you are new to IDEs, then a [Guided Tour Around PyCharm User Interface](https://www.jetbrains.com/help/pycharm/guided-tour-around-pycharm-user-interface.html) might help.
   *) There is also information about [Migrating from Text Editors](https://www.jetbrains.com/help/pycharm/migrating-from-text-editors.html) by JetBrains. They can be good to browse through and come back to as you get more experienced. 
4. Once PyCharm is running its time to install the SystemVerilog plugin:
	* **Note!** Instructions for closed beta users
	* Download the SystemVerilog zip file as per e-mail instructions.
	* Install the plugin either by "Configure -> Plugin" (seen in the picture below) or "Preferences -> Plugin."
![](images/getting_started/configure_plugin.png/)
	* Then click “Install plugin from disk…” and navigate to the downloaded file.
![](images/getting_started/install_plugin_from_disk.png)

4. Restart PyCharm by clicking "Restart PyCharm"
![](images/getting_started/restart_pycharm.png)



Next, let's download the example code!
