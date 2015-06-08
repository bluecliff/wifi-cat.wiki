## wifi-cat 编译

wifi cat 的编译过程比较复杂，分为两种编译方法，一是发布版本的编译，另一种是调试时期的编译。无论是哪种编译方法，都首先要编译工具链。工具链依赖不同的目标平台会有所不同，所以，编译的第一步需要搭建对应的平台环境，下面以目标平台为wr8305目标板为例说明。我们的路由器ZBT-WR8305RT-1即使用了wr8305开发板。

### openWRT编译
openWRT的编译需要首先下载对应的openWRT源码。openWRT目前最新的release版为14.07，该版本之后都支持wr8305目标板。因此在openWRT官网下载该版本的源代码之后即可开始编译目标平台的固件及对应目标平台的构建工具。

编译之前需要安装一些工具和库：
```
sudo apt-get update
    sudo apt-get install gcc g++ binutils patch bzip2 flex bison make autoconf gettext texinfo unzip sharutils subversion libncurses5-dev ncurses-term zlib1g-dev

```
首先需要更新feed，运行:
```
./scripts/feeds update -a
```
可下载所有的feeds的索引信息。更新源定义在feeds.conf/feeds.conf.defautl文件中。

然后安装feeds。执行:
```
./scripts/feeds install -a
```
实际上是在package/feeds/中创建对应feeds的软链接。该步会下载对应feeds的源代码。可以在该步中指定安装部分feeds。

然后执行：
```
make defconfig
```

接着，需要指定编译参数，执行
```
make menuconfig
```
在这一步中需要指定对应的编译参数，重要的时taget和subtarget。wr8305的target是Ralink RT288x/RT3xxx平台。ZBT-WR8305RT-1使用的时mtk的mt7620n cpu，所以subtaget指定为mt7620。

最后执行
```
make V=99 -j 4
```
开始编译，V=99参数指定输出所有编译信息，-j 4指定4个线程编译，根据编译机器的cpu情况指定线程数比较合理。

编译完成后在bin/目录下是目标平台的openWRT固件。刷入路由器即可。

### release版wifi cat的编译

wificat是运行在openWRT平台的，因此必须在目标平台对应的环境下编译。

首先，下载我们的wificat源码，可以用git 直接clone下来。复制代码中的wificat/openwrt/wificat目录到 openwrt源代码
的package目录下。拷贝的这个目录即wificat的feed。

然后执行
```
make defconfig
```

完成自动加载feed。再运行
```
make menuconfig
```

在选项Network-->Captive Portals下可以找到wificat，勾选为*表示和固件一起打包，勾选为M表示只编译，不和固件一起打包。

接着，把wificat代码库中的所有文件拷贝到
```
/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/wificat-0.1/
```
目录下。

执行
```
make -V 99
```
开始编译。若单独编译固件，只需运行
```
make package/wificat/compile V=s
```

完成后在bin/package/base目录下可以找到wificat软件包，传入路由器的openwrt系统中，即可安装。

### developer wifi cat

上面的release版本安装法每次都要把代码更新到软件库才可以安装，开发过程中太复杂。实际开发中可以使用简单的办法。

在本地wificat源文件中建立一个软链接
```
ln -s /my/own/project/folder/wificat/.git openwrt/package/wificat/git-src
```

然后在make menuconfig中勾选
```
"Advanced configuration options" => "Enable package source tree override"
```
再编译即可。

上面的方法在第一次更改代码时可行，以后每次更改代码必须每次把build\_dir清除才可以。实际上后面的更改代码后只需把最新改过的文件替换build\_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/wificat-0.1/目录下对应的文件即可。

完成后直执行make即可编译。

实际开发中无需每次都编译固件，这样会非常浪费时间。可以通过一下命令指定只编译wificat（前提是配置好make menuconfig）

```
make package/wificat/compile
```

对应的命令有:

```
make package/wificat/clean
make package/wificat/install
```