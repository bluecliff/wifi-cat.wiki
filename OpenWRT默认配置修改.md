## 个性化修改方式

一般有两种方式可以实现这种个性化的修改：修改源代码或覆盖配置文件。(假设编译目录是/openwrt/trunk/)

修改源代码：openwrt的各种包的源代码基本上是在/openwrt/trunk/pachages下面，修改对应的源代码(配置文件)后，就会同步编译到固件里了。最直接，最酷，最显得自己"牛掰"的，就是修改源代码了。

##修改源代码
### 开启无线及修改SSID

编辑这个文件：/openwrt/trunk/package/mac80211/files/lib/wifi/mac80211.sh。跳到文本最下面，最下面那些代码，就基本上是无线的配置文件的样子了，作如下修改。

要默认开启无线，把disabled后的参数改成数字0，表示不禁用无线，如下:

option disabled 0

至于SSID，你爱怎么改就怎么改，比如:

option ssid     OpenWrt-zou

### 配置网络服务

在/openwrt/trunk/package/network/目录下，有很多与网络相关的配置，比如firewall,dhcp,dns,dnsmasq等，一部分在config目录下，一部分在service目录，改这些软件目录下的files下的conf文件，这些都是配置文件。

还有一部分是在/openwrt/trunk/package/base-files/files/etc下，比如/openwrt/trunk/package/base-files/files/etc/confit/network，这个就是网络的核心配置文件了，可以新增接口，配置接口ip等。

若有时间，这些代码就多研究研究，自会收益。

### 其他配置

很多的luci-app，其代码多放在/openwrt/trunk/package目录下，一些系统应用的配置文件在/openwrt/trunk/package/base-files/files/etc下，多翻看翻看，自有惊喜，譬如：

/openwrt/trunk/package/base-files/files/etc/config/system

这里配置路由主机名、时区、NTP及LED等

注意：trunk版本的源代码一直在变化，目录结构也有可能在变化，修改源码之后，更新官方源码就有可能出现问题，所以，我的建议是，能不动源码就不要动源码，要是这些源码“玩坏了”，再配置一次太费功夫。而下面的“覆盖配置文件”的方式不仅安全，而且简单。