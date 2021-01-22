# 1 安装前必读

## 1.1 安装方案

FusionCube Center Vision 8.0版本支持安装插件。用户可根据实际需求下载VMware插件的源代码，进行VMware插件的安装操作，当安装插件成功后，用户可在FusionCube Center Vision（以下简称FCV）平台使用VMware的相关功能。

## 1.2 安装前的版本要求

当前的FCV版本须支持插件的安装，如FusionCube Center Vision 8.0及后续版本。

## 1.3 安装注意事项

- 1个VMware插件需要占用的最小规格为：
  - 内存：512MB
  - CPU：1 vCPU
  - 硬盘：1GB

- 1个VMware插件最大支持管理20个vCenter。

- 1个FCV后台默认预留1个VMware插件的安装资源。用户可以根据实际需要管理的vCenter数量，计算需要安装的VMware插件个数。当需要安装的VMware插件个数大于1时，需要对FCV主机进行扩容。

# 2 软件安装

## 2.1 安装准备

### 软件包准备

为保证安装质量，确保安装过程有序进行，在安装VMware插件时，请提前准备好以下软件包：

表1-1 软件包准备

| 产品类型   | 安装包        | 获取路径                                                |
| :--------- | ------------- | ------------------------------------------------------- |
| VMware插件 | VMware-Plugin | [GitHub网址](https://github.com/ROBO-FCCV/vmwarePlugin) |

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

VMware插件安装包可在[release](https://github.com/ROBO-FCCV/vmwarePlugin/releases)下直接获取，也可以参考[README](https://github.com/ROBO-FCCV/vmwarePlugin)编译打包后获取。

### 工具准备

为保障安装质量，安装前请先获取连接及上传工具，用以登录服务器并上传文件。

- 连接工具：SSH Secure Shell Client或PuTTY

- 文件上传工具：FileZilla FTP Client

  <img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

  脚本执行过程中，为防止SSH连接断开而使部署过程中断，部署前请先设置SSH防超时。以PuTTY为例说明SSH防超时的设置方法：启用PuTTY工具，选择“Connection”，将“Seconds between keepalives ( 0 to turn off )”的值设置为60。

## 2.2 编译打包

相关的软件包获取或编译操作请参见[README](https://github.com/ROBO-FCCV/vmwarePlugin)。

## 2.3 拷贝文件

步骤 1   在文件上传工具中，使用“robosftp”用户登录FCV后台。 将**2.2 编译打包**中获取或编译生成的压缩包（例如*VmwarePlugin.tar.gz*）上传至“/upload/”目录下。

步骤 2   在连接工具中，使用普通用户（例如“guest”用户）登录FCV后台。

步骤 3   切换至“root”用户。

```
su - root
```

步骤 4   解压插件包。

```
cd /opt/sftp/robosftp/upload/ 
tar -zxf VmwarePlugin.tar.gz
```

步骤 5   执行如下命令，拷贝文件。

```shell
cp /FCV安装路径/tomcat_1/lib/commons-codec*.jar /opt/sftp/robosftp/upload/tomcat_vmware/install_script 
cp /FCV安装路径/tomcat_1/lib/Http11Protocol*.jar* /opt/sftp/robosftp/upload/tomcat_vmware/install_script
```

## 2.4 安装插件

步骤 1   将FCV的安装路径写入配置文件。示例如下：

1. 执行如下命令，打开配置文件。 

   ```
   vim /opt/sftp/robosftp/upload/tomcat_vmware/conf/install.conf
   ```

2. 将FCV安装路径“*XX*/*XX*”写入配置文件。示例如下：

   ```
   install_path=XX/XX
   ```

<span id = "port">步骤 2</span>   （可选）执行如下命令，查询已安装的插件名称和已使用的端口号。

```
sh /opt/plugin/vmware_information_tool.sh port
```

步骤 3   安装插件。

   方式一：

   a. 执行如下命令安装插件：

```
sh /opt/sftp/robosftp/upload/tomcat_vmware/install.sh
```

​    b. 按回车键使用默认端口号安装插件，或者根据界面提示的可选端口号范围（18501~18600），输入一个未使用的端口号用于安装插件，如*18501*。已使用的 端口号查询方式见[步骤2](#port)。

   方式二：

​     执行如下命令，直接输入一个未使用的端口号用于安装插件，可选端口号范围（18501~18600）。已使用的端口号查询方式见[步骤2](#port)。以未使用的端口号18501为例：

```
sh /opt/sftp/robosftp/upload/tomcat_vmware/install.sh --port 18501
```

步骤 4   等待插件安装，待界面显示“Installing the plugin succeeded.”时，表示插件安装成功。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

安装VMware插件后，操作系统会增加一个vmware用户，用于运行VMware插件。该用户属于plugin和robogrp用户组，并且禁止登录。

步骤 5   执行如下命令，初始化插件。

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py init
```

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

"*vmware_plugin_001*"为示例的插件名称，请根据实际情况替换。

<span id ="passwd">步骤 6 </span> 输入插件的用户名（默认用户名是“admin”），并设置初始密码。

## 2.5 安装成功验证

步骤 1   打开浏览器，登录FCV平台。

步骤 2   单击FCV平台首页右上角的![img](https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/FCV_set.png)。

步骤 3   选择“系统管理 > 插件管理”，进入“插件管理”页面。

步骤 4   单击“创建”，进入“创建插件”页面。填写相关信息。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/verify_fig1.png" align='left' style="zoom:75%;" />

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

- URL中的“127.0.0.1”为固定地址。*18501*是示例的端口号，请根据实际情况填写。

- 如果需要添加多个VMware插件，请多次创建插件，端口号按照实际的插件端口号填写。

步骤 5   单击“确定”，进入“插件管理”页面。查看“插件名称”列表中是否存在当前插件信息。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/verify_fig2.png" align='left' alt="img" style="zoom: 67%;" />

- 存在该插件的信息，且插件状态是“正常”，表示安装插件成功。

- 不存在该插件的信息，表示安装插件失败，请重新安装插件。



# 3 配置插件

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

此章节中的"*vmware_plugin_001*"为示例的插件名称，请根据实际情况替换。

## 3.1 设置对接的vCenter

设置插件对接的vCenter。支持添加、查看、修改和删除vCenter的操作。

### 添加vCenter

给插件添加一个或多个对接的vCenter。

步骤 1   执行如下命令，添加vCenter。

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py add
```

 步骤 2   输入插件的用户名和密码。默认用户名是“admin”，密码为[步骤6](#passwd)中设置的密码。

 <span id = "step3">步骤 3</span>   按“Enter”，输入vCenter的IP地址、用户名和密码。

 步骤 4（可选）如果需要添加多个vCenter，重复执行[步骤3](#step3)。

### 查看vCenter

- 查看一个插件已添加的vCenter。

  ```
  python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py display
  ```

- 查看一个FCV后台已添加的vCenter。

  ```
  sh /opt/plugin/vmware_information_tool.sh account
  ```

### 修改vCenter

修改对接的vCenter IP地址、用户名和密码。

步骤 1   执行如下命令，修改vCenter。

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py update
```

步骤 2   输入插件的用户名和密码。默认用户名是“admin”，密码为[步骤6](#passwd)中设置的密码。

步骤 3   按“Enter”，输入vCenter的IP地址。

步骤 4   是否要修改vCenter的IP地址？

- 是：输入新vCenter的IP地址后，再输入它的用户名和密码。

- 否：按“Enter”，输入vCenter新的用户名和密码。

### 删除vCenter

删除已添加的vCenter。

步骤 1   执行如下命令，删除vCenter。

```
python /opt/plugin/vmware_plugin_001/tool/vmware_tool.py delete
```

步骤 2   输入插件的用户名和密码。默认用户名是“admin”，密码为[步骤6](#passwd)中设置的密码。

步骤 3   按“Enter”，输入vCenter的IP地址。

步骤 4   输入“y”，vCenter删除成功。

## 3.2 修改插件密码

 步骤 1   执行如下命令，修改插件的登录密码。

```
python /opt/plugin/vmware_plugin_001/tool/vmware_pass_update.py
```

步骤 2   输入插件的用户名和密码。默认用户名是“admin”，密码为[步骤6](#passwd)中设置的密码。

步骤 3  输入插件的新密码，并确认。

## 3.3 更新证书

步骤 1   执行如下命令，更新插件证书。

- 更新一个插件的证书：

  ```
  sh /opt/plugin/vmware_plugin_001/tool/replace_vmware_plugin_certs.sh
  ```

- （推荐）更新所有插件的证书：

  ```
  bash /opt/plugin/sbin/replace_certs.sh
  ```

# 4 卸载插件及验证

## 4.1 卸载插件

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

"*vmware_plugin_001*"为示例的插件名称，请根据实际情况替换。

VMware插件可通过如下方式卸载：

 步骤 1   使用FCV中创建的普通用户（例如“guest”）登录FCV后台。

 步骤 2   切换至“root”用户。

```
su - root
```

<span id = "po1">步骤 3</span>   （可选）执行如下命令，查询已安装的插件名称和已使用的端口号。

```
sh /opt/plugin/vmware_information_tool.sh port
```

步骤 4  卸载插件。

- 单个卸载

  - （推荐）方式一：

    执行如下命令，直接卸载一个已安装的插件，已安装的插件查询方式见[步骤3](#po1)。以*vmware_plugin_001*为例：

    ```
    sh /opt/plugin/vmware_plugin_001/sbin/uninstall.sh
    ```

  - 方式二：

  1. 执行如下命令卸载插件：

     ```
     sh /opt/plugin/sbin/uninstall.sh
     ```

  2. 根据界面提示的已安装插件，输入一个需要卸载的插件，如*vmware_plugin_001*。已安装的插件查询方式见[步骤3](#po1)。

  - 方式三：

    执行如下命令，直接输入一个已安装的插件，以*vmware_plugin_001*为例。已安装的插件查询方式见[步骤3](#po1)。

    ```
    sh /opt/plugin/sbin/uninstall.sh --service vmware_plugin_001
    ```

- 批量卸载

  执行如下命令，批量卸载所有已安装的插件:

  ```
  sh /opt/plugin/sbin/uninstall.sh --all
  ```

步骤 5  等待卸载，待界面显示“Uninstall plugin success.”时，表示卸载成功。

## 4.2 卸载成功验证

 步骤 1   打开浏览器，登录FCV平台。

 步骤 2   单击FCV平台首页右上角的![img](https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/FCV_set.png)。

步骤 3    选择“系统管理 > 插件管理”，进入“插件管理”页面。查看“插件名称”列表中的插件状态是否是“离线”。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/verify_fig3.png" align='left' alt="img" style="zoom: 67%;" />

- 是，表示卸载插件成功。

- 否，表示卸载插件失败，请执行**4.1 卸载插件**，重新卸载插件。

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

卸载插件后，可在“插件管理”页面，删除该插件信息。删除或不删除插件信息，插件功能都不可用。

# 5 异常问题处理

本章主要介绍安装过程中遇到的常见问题处理方法。

## 5.1 FCV卸载后重装，插件功能异常

### 现象描述

装有插件的FCV环境，FCV卸载重装后，导致插件服务异常。

### 可能原因

装有插件的FCV环境，FCV卸载重装后，没有将FCV后台插件注册到CPS-Monitor服务中。

### 处理步骤

步骤 1   执行如下命令，注册CPS-Monitor服务：

```
sh /opt/plugin/sbin/registry_cps.sh
```

步骤 2   待界面显示“Registration is complete.”时，表示注册成功。

步骤 3   （可选）执行如下命令，查看CPS-Monitor服务是否成功：

```
cps-monitor show
```

<img src="https://github.com/ROBO-FCCV/vmwarePlugin/blob/8.0.RC2_dev/image/note.png" align='left'  alt="img"  />

如果显示列表中有插件实例，则注册成功。