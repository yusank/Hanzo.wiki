# CoreOS 体验

## 安装

由于这次项目以体验为主，所以 coreos 的镜像只是安装在虚拟机（virtualBox）上，安装过程是按照 [官网](https://coreos.com/os/docs/latest/booting-on-virtualbox.html) 给的教程来安装的。由于官网的教程需要通过命令行来进行的，所以在 Windows 上的安装以失败为告终。推荐使用在 Linux/Mac 机器上安装进行体验。

安装过程分四部分：

### 下载镜像

``` shell
wget https://raw.githubusercontent.com/coreos/scripts/master/contrib/create-coreos-vdi
chmod +x create-coreos-vdi
./create-coreos-vdi -d /data/VirtualBox/Templates
```

三号代码分别是，获取下载脚本、给脚本赋予权限并执行脚本到特定的目录下。

经过这三行代码之后我们能拿到类似 `coreos_production_1409.6.0.vdi`  的文件。

这就是我们需要的 coreos 的镜像。需要指出的是，coreos 有稳定、阿尔法和贝塔三个版本，我们想要哪个版本就可以把上面的第三行命令后面加上 -V `stable/alpha/beta` ,来获取所需要的版本。

会得到类似`coreos_production_stable.vdi` 文件

### 创建配置驱动

```shell
wget https://raw.github.com/coreos/scripts/master/contrib/create-basic-configdrive
chmod +x create-basic-configdrive
./create-basic-configdrive -H my_vm01 -S ~/.ssh/id_rsa.pub
```

因为登录我们的 coreos 的时候通过 ssh 命令登录，所以需要配置 ssh key。官网已经给出了创建基本配置驱动的脚本

这里只需说明一下第三行命令。第三行是执行脚本生成驱动文件并且把公钥添加到主机系统里。

执行完毕执行我们会得到一个 my_vm01.iso 文件。这个文件我们下边会用到。

### 配置虚拟机

```
VBoxManage clonehd coreos_production_stable.vdi my_vm01.vdi
# Resize virtual disk to 10 GB
VBoxManage modifyhd my_vm01.vdi --resize 10240
```

 这两行分别是复制下好的镜像，并重置镜像的大小为 10 G 。

开始配置 virtualBox。

打开 virtualBox 并点击新建，命名这个虚拟机，并选择 ‘Linux’ 和 ‘Linux 2.6 / 3.x (64 bit’ 类型。

然后，选择内存大小，推荐选择 1G 。

然后，选择 'Use an existing virtual hard drive file' 选项，并选择刚刚复制的镜像。

然后，点击创建，创建完毕。

然后，进入该虚拟机的设置页面，选择Storage，并加载以生成的诶之驱动到CD/DVD 驱动。

点击 ok 虚拟机以准备完毕。



### 登录

启动虚拟机之后，进入虚拟机设置页面，选择 Network ，点击 Port Forwarding ，输入HostPort：2222， GuestPort：22，点击 ok。现在你可以在你本机终端输入

```shell
ssh core@localhost -p2222
```

就能进入 coreos 了。



*注意事项：如果配置驱动（公钥）的时候出错，那么先生成私钥在重新配置驱动，私钥一定要记清楚，因为远程登录的时候需要输入私钥才能登录*



## 体验

### 系统

登录系统之后首先感受是开机非常的快, 通过以下命令可以查看开机时间

```shell
core@coreos ~ $ systemd-analyze time
Startup finished in 1.099s (kernel) + 2.884s (initrd) + 6.927s (userspace) = 10.911s
```

可以看出内核空间、启动区、用户空间分别消耗的时间，以及系统启动总时间。其中用户空间耗的时间占很大的比例。

最耗时间的 systemd 任务，可以通过以下命令来查看 

```shell
core@coreos ~ $ systemd-analyze blame | head
          3.926s user-configdrive.service
          1.338s sshd-keygen.service
          1.294s update-engine.service
          1.036s initrd-switch-root.service
           968ms extend-filesystems.service
           904ms systemd-resolved.service
           787ms dev-sda9.device
           684ms systemd-udev-settle.service
           461ms systemd-networkd.service
           342ms systemd-tmpfiles-setup.service
```

通过上面的分析，可以看出 `user-configdrive.service` 这个 unit 耗时最长，因为这是用户（我）自定义的，有必要加以分析，以找打缩短开机时间。



### Docker

coreos 是在容器时代产生的系统，默认对 docker，rkt 等容器技术支持的，所以用户不需要自己安装。

需要知道的几个常用的命令：

```shell
$ docker search [image name] 	// 搜索镜像
```

```shell
$ docker pull [image name] 		// 下载镜像
```

```shell
$ docker run -d -p -v --name --rm	// 启动一个新的容器以及相关参数
```

`-d` 后台运行, `-p` 指定端口并与容器内端口映射，如 -p 1111:3333  表示容器内的端口为3333并映射到主机的1111端口， `-v` 指定数据卷且与容器内的文件/目录映射，`--name` 指定容器名字，`--rm` 表示容器停止时自动删除容器。

``` shell
$ docker start/restart/stop [container name or id]	// 启动、重启、停止容器
```

```shell
$ docker exec -it [container name or id] bash  // 进入正在运行的容器
```

`-it` 指定标准输入输出和终端 。

```shell
$ docker rm $(docker ps -a) 	// 删除所有已停止的容器
```

需要懂以上的命令的含义以及各个参数的用法。