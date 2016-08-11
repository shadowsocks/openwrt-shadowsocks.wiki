**注意:** 此功能在 [709f931][1] 之后可用，且需要安装 [LuCI][2] 。

关于 LuCI 中的 **访问控制**:

 - WAN 区域

  - 被忽略IP列表  
     >默认为空, 此时SS会作为全局代理, 当安装ChinaDNS后可以使用它的CHNRoute, 此列表中的 IP 是不走 SS 的  

  - 额外被忽略IP  
     >当你希望某些国外的IP可以直连时, 可以将其填写在这里  

  - 强制走代理IP  
     >当你希望某些国内的IP可以走 SS 时, 可以将其填写在这里  

    访问控制优先级: 强制走代理IP > (额外被忽略IP = 被忽略IP列表)

 - LAN 区域

  - 接口  
     >指定要被代理的接口名称, 默认是 br-lan, 一般情况下, 不需要修改此设置, 可以选择多个接口  

  - 默认行为  
     >没有在「主机行为」中指定的主机的行为, 默认为: 常规(Normal)  

 - 主机行为  

  - 主机 IP  
     >内网主机的 IP 地址, IPv4 格式  

  - 主机行为  
    >设置指定 IP 的代理行为, 代理行为分为三种  
     常规(Normal): 根据 WAN 部分的访问控制设置确定是否走 SS  
     绕过(Bypassed): 忽略 WAN 部分的访问控制设置, 所有请求都不走 SS  
     全局(Global): 忽略 WAN 部分的访问控制设置, 所有请求都走 SS  

    访问控制优先级: 绕过(Bypassed) > 全局(Global) > 常规(Normal)  

  - 启用  
    >设置是否启用此条主机行为规则  


 [1]: https://github.com/aa65535/openwrt-shadowsocks/commit/709f931
 [2]: https://github.com/aa65535/openwrt-dist-luci
 [C]: http://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing
