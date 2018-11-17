[![](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch001.png)](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch001.png)
这是默认的交换机设置，每一行代表一个VLAN分组，这里表明有两个VLAN，分别对应机器的LAN,WAN。  
Port对应为机器上网线插口，CPU对应为系统内网卡（通常是eth0)    
端口或者CPU又可以设置为: 关(off) 不关联(untagged) 关联(tagged)  
off - 此分组中不使用这个接口  
untagged - 这个接口将被直接桥接到这个分组中  
tagged - 这个接口需要通过VLAN ID来访问这一分组  

[![](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch002.png)](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch002.png)
将Port4 划分为一个新的分组，对应VALN ID为3，即eth0.3  

[![](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch003.png)](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch003.png)
把这个新的VLAN和已经存在的网络接口桥接在一起  

[![](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch004.png)](https://raw.githubusercontent.com/xxooxxooxx/xxooxxooxx.github.io/master/images/Switch004.png)
原来只能由某个无线连接点接入的网络，现在也可以Port4接入网线来访问  

当然也可以不桥接到某个已经存在的网络，直接建立一个新的网络接口区域，选Custom Interface: (   )即可  