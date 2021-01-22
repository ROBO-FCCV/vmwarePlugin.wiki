# 1 Before You Start

## 1.1 Installation Scheme

FusionCube Center Vision 6.0 supports plugin installation. You can download the source code of the VMware plugin, and install the plugin to use VMware functions on FusionCube Center Vision (FCV).

## 1.2 Version Requirements

The current FCV version supports plugin installation, for example, FusionCube Center Vision 6.0 or later versions.

## 1.3 Precautions

- The minimum memory occupied by a VMware plug-in is 512 MB.

- One VMware plug-in supports a maximum of 20 vCenter instances.

- A maximum of 100 VMware plug-ins can be installed on an FCV background. Select the number of plug-ins to be installed based on the number of vCenter instances to be managed. If multiple plug-ins need to be installed, expand the memory of the FCV host.

# Installing Software

## 2.1 Preparing for Installation

### Preparing Software Packages

The following table lists the software packages required for installing the VMware plugin.

**Table 1-1** Required software packages

| Product Type  | Package       | How to Obtain                                                |
| :------------ | ------------- | ------------------------------------------------------------ |
| VMware plugin | VMware-Plugin | [GitHub   website](https://github.com/ROBO-FCCV/vmwarePlugin) |

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

You can obtain the VMware plugin installation package from [release](https://github.com/ROBO-FCCV/vmwarePlugin/releases) or by referring to [README](https://github.com/ROBO-FCCV/vmwarePlugin).

### Preparing Tools

Obtain connection and upload tools that are used to log in to servers and upload files.

- Connection tool: SSH Secure Shell Client or PuTTY

- File upload tool: FileZilla FTP Client


<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

 When the script is executed, SSH sessions may disconnect due to timeout, thereby interrupting the deployment. Before the deployment, set parameters to keep alive SSH sessions. Take PuTTY as an example. Start PuTTY, choose **Connection**, and set the value of **Seconds between keepalives (0 to turn off)** to **60**.

## 2.2 Compilation and Packaging

For details about how to obtain or compile software packages, see [README](https://github.com/ROBO-FCCV/vmwarePlugin).

## 2.3 Copying Files

**Step 1**  Log in to FCV as a common user (for example, guest), upload the compressed package (for example, **VmwarePlugin.tar.gz**) generated in **2.2 Compilation and Packaging** to the */home/guest/* directory, and decompress the package.

**Step 2**   Switch to user **root**.

```
su - root
```

**Step 3**   Run the following commands to copy the files:

```
cp /FCV installation path/tomcat_1/lib/commons-codec*.jar /home/guest/tomcat_vmware/install_script
```

```
cp /FCV installation path/tomcat_1/lib/Http11Protocol*.jar */home/guest/*tomcat_vmware/install_script
```

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

In the preceding commands, */home/guest/* is the example upload path of the **tomcat_vmware** folder. The actual path prevails.

## 2.4 Installing the Plugin

**Step 1**   Write the FCV installation path to the configuration file. The following is an example:

1.  Run the following command to open the configuration file: 

```
vim /home/guest/tomcat_vmware/conf/install.conf
```

2.  Write FCV installation path **XX/XX** to the configuration file. The following is an example:

```
install_path=XX/XX
```

**<span id ="port">Step 2</span>**   (Optional) Run the following command to query the name of the installed plugin and the used port number:

```
sh /opt/plugin/vmware_information_tool.sh port
```

**Step 3**   Install the plugin.

   Method 1:

   a.  Run the following command to install the plugin:

```
sh /home/guest/tomcat_vmware/install.sh
```

​    b.  Press **Enter** to use the default port number to install the plugin. Alternatively, from the available port range (18501 to 18600) that is displayed, enter an unused port number (for example, 18501) to install the plugin. For details about how to query the used port numbers, see [Step 2](#port).

   Method 2:

​     Run the following command and enter an unused port number (18501 to 18600) to install the plugin. For details about how to query the used port numbers, see [Step 2](#port). The following uses port 18501 that is not in use as an example:

```
sh /home/guest/tomcat_vmware/install.sh --port 18501
```

**Step 4**   Wait until message "Installing the plugin succeeded" is displayed, indicating that the plugin is installed successfully.。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

- In the preceding commands, */home/guest/* is the example upload path of the **tomcat_vmware** folder. The actual path prevails.
- After the VMware plugin is installed, a VMware user is added to the operating system for running the VMware plugin. The user belongs to the **plugin** and **robogrp** user groups and does not allow login.

## 2.5 Verifying the Installation

**Step 1**   Open the browser and log in to FCV.

**Step 2**   Click ![img](https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/FCV_set.png) in the upper right corner of FCV.

**Step 3**  Choose **System Management > Plugin Management** from the main menu.

**Step 4**   Click **Create**. The **Create Plugin** page is displayed. Enter the information.

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/verify_fig1_en.png " align='left' style="zoom:75%;" />

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

-  **127.0.0.1** in the URL is a fixed address. **18501** is an example of the port number, and can be replaced with the actual value.
- If you want to add multiple VMware plugins, create them for multiple times and set their actual port numbers.

**Step 5**   Click **OK**. The **Plugin Management** page is displayed. Check whether the plugin information exists in the **Plugin Name** list.

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/verify_fig2_en.png" align='left' alt="img" style="zoom: 67%;" />

-  If the plugin information exists and the status is **Normal**, the plugin is installed successfully.

- If the plugin information does not exist, the plugin fails to be installed. Perform 2 Installing Software to reinstall the plugin.



# 3 Configuring a Plug-in

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

**vmware_plugin_001** in this chapter is an example of the plugin name. Replace it with the actual plugin name.

## 3.1 Configuring vCenter

The following describes the operations on vCenter to which the plugin connects, such as adding, viewing, modifying, and deleting vCenter.

### Adding vCenter

The following describes how to add one or more vCenter instances to which the plugin connects.

<span id = "step1">**Step 1** </span>   Run the following command to add vCenter:

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py add
```

**Step 2**   Enter the user name and password of the plug-in. The default user name is **admin**, and the default password is **Plugin12#$**.

**<span id ="step3">Step 3</span>**   Press **Enter**. Enter the IP address, user name, and password of vCenter.

**Step 4**  (Optional) To add multiple vCenter Server instances, repeat [Step 1](#step1) and [Step 3](#step3).

### Viewing vCenter

- Run the following command to view vCenter that has been added to the plugin:

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py display
```

- Run the following command to view vCenter that has been added to the FCV background:

```
sh /opt/plugin/vmware_information_tool.sh account
```

### Modifying vCenter

The following describes how to change the IP address, user name, and password of vCenter to be connected.

**Step 1**  Run the following command to modify vCenter:

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py update
```

**Step 2**   Enter the user name and password of the plug-in. The default user name is **admin**, and the default password is **Plugin12#$**.

**Step 3**  Press **Enter**. Enter the vCenter IP address.

**Step 4**   Check whether you want to change the vCenter IP address.

-  If yes, enter the IP address of the new vCenter, and then enter the user name and password.
-  If no, press **Enter** and enter the new user name and password of vCenter.

### Deleting vCenter

The following describes how to delete vCenter.

**Step 1**   Run the following command to delete vCenter:

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py delete
```

**Step 2**   Enter the user name and password of the plug-in. The default user name is **admin**, and the default password is **Plugin12#$**.

**Step 3**   Press **Enter**. Enter the vCenter IP address.

**Step 4**   Enter **y**. vCenter is deleted successfully.

## 3.2 Changing the Plugin Password

 **Step 1**   Run the following command to change the login password of the plugin:

```
python /opt/plugin/vmware_plugin_001/tool/vmware_pass_update.py
```

**Step 2**  Enter the user name and password of the plug-in. The default user name is **admin**, and the default password is **Plugin12#$**.

**Step 3**  Enter and confirm the new plugin password.

## 3.3 Updating Certificates

**Step 1**   Run the following command to update the plugin certificates:

- To update the certificate of a single plugin, run the following command:

```
sh /opt/plugin/vmware_plugin_001/tool/replace_vmware_plugin_certs.sh 
```

- (Recommended) To update certificates of all plugins, run the following command:

```
bash /opt/plugin/sbin/replace_certs.sh
```

# 4 Uninstalling the Plugin and Verifying the Uninstallation

## 4.1 Uninstalling Plugins

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

**vmware_plugin_001** is an example of the plugin name. Replace it with the actual plugin name.

To uninstall the VMware plugin, perform the following steps:

 **Step 1**   Log in to the FCV background as a common user (for example, **guest**) created in FCV.

 **Step 2**   Switch to user **root**.

```
su - root
```

**<span id ="po1">Step 2</span>**   (Optional) Run the following command to query the name of the installed plugin and the used port number:

```
sh /opt/plugin/vmware_information_tool.sh port
```

**Step 4**  Uninstall plugins.

- Uninstall a plugin.

  - (Recommended) Method 1:

    Run the following command to uninstall an installed plugin. For details about how to query installed plugins, see [Step 3](#po1). The following uses **vmware_plugin_001** as an example:

    ```
    sh /opt/plugin/vmware_plugin_001/sbin/uninstall.sh
    ```

  - Method 2:

  1. Run the following command to uninstall the plugin:

     ```
     sh /home/guest/tomcat_vmware/uninstall.sh
     ```

  2. From the installed plugins that are displayed on the command output, enter a plugin to be uninstalled, for example, **vmware_plugin_001**. For details about how to query installed plugins, see [Step 3](#po1).

  - Method 3:

    Run the following command and enter an installed plugin, for example, **vmware_plugin_001**. For details about how to query installed plugins, see [Step 3](#po1).

    ```
    sh /home/guest/tomcat_vmware/uninstall.sh --service vmware_plugin_001
    ```

- Uninstall plugins in batches.

  Run the following command to batch uninstall all installed plugins:

  ```
  sh /home/guest/tomcat_vmware/uninstall.sh --all
  ```

**Step 5**  Wait until message "Uninstall plugin success" is displayed, indicating that all plugins are uninstalled successfully.

## 4.2 Verifying the Uninstallation

 **Step 1**   Open the browser and log in to FCV.

 **Step 2**   Click ![img](https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/FCV_set.png)in the upper right corner of FCV.

 **Step 3**    Choose **System Management** > **Plugin Management** from the main menu. Check whether **Status** of the plugin is **Offline**.

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/verify_fig3_en.png" align='left' alt="img" style="zoom: 67%;" />

-  If yes, the plugin is uninstalled successfully.
- If no, the plugin fails to be uninstalled. Perform **4.1 Uninstalling Plugins** to uninstall the plugin again.

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

After the plugin is uninstalled, the plugin information can be deleted on the **Plugin Management** page. However, the plugin function is unavailable whether the plugin information is deleted or not.

# 5 Troubleshooting

The following deals with common problems during the installation.

## 5.1 What Can I Do When Plugin Functions Are Abnormal After FCV Is Reinstalled?

### Symptom

When a plugin has been installed in the FCV, its functions are abnormal after the FCV is uninstalled and then reinstalled.

### Possible Cause

After the FCV is reinstalled, its background plugin is not registered with the CPS-Monitor service.

### Procedure

**Step 1**   Run the following command to register the plugin with the CPS-Monitor service:

```
sh /opt/plugin/sbin/registry_cps.sh
```

**Step 2**   If message "Registration is complete" is displayed, the registration is successful.

**Step 3**   (Optional) Run the following command to check whether the CPS-Monitor service registration is successful:

```
cps-monitor show
```

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/6.0.2.SPC300_dev/image/note_en.png" align='left'  alt="img" style="zoom: 33%;" />

If the plugin instance is displayed in the command output, the registration is successful.