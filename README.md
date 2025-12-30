# 无线接入网入侵与防御

---

## 实验目标
- scapy 基础
- Scapy ⽰例代码阅读理解
- [x] 完成 ex-1.py ⾄ ex-9.py 的运⾏
- [x] 选择 ex-7.py 至 ex-9.py 中的任意一个代码的运行
完成你选择代码功能描述及关键功能逐行注释说明

--- 

## 实验环境
- 操作系统: Kali Linux
- 虚拟机软件: VirtualBox7.1.6

---

## 实验内容

### `exp-1.py`
```python
import sys
from scapy.all import *

def PacketHandler(pkt):
    print(pkt.summary()) #生成到数据包的zhaiyao
    return

sniff(iface = sys.argv[1], count = int(sys.argv[2]), prn = PacketHandler) #传入两个输入的参数，一个代表网卡，一个代表数据包的数量，由于没有过滤条件，所以对每一个包都执行PacketHandler函数
```
- 代码解释：
    通过Scapy库实现基础网络嗅探，输入网卡名称和抓包数量两个参数捕获指定网卡/数量的原始网络流量，并实时输出数据包摘要信息。
- 运行截图：
    ![alt text](img/ex1运行.png)

### `exp-2.py`
```python
import sys
from scapy.all import *
def PacketHandler(pkt):
    if pkt.haslayer(Dot11): #进行判断，如果含有Dot11层，即802.11协议，就打印输出其数据包摘要
        print(pkt.summary())
    else: #否则输出没有802.11的数据包
        print("Not an 802.11 pkt")
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler) 
```
- 代码解释：
    这是一个基于Scapy的无线网络（Wi-Fi）抓包脚本，专门捕获并过滤**802.11协议（Dot11层）**的数据包，非802.11协议的数据包会被标记忽略。
- 运行截图：
    ![alt text](img/ex2运行.png)

### `exp-3.py`
```python
import sys
from scapy.all import *

devices = set()  # 定义一个集合，用于存储已发现的设备MAC地址

def PacketHandler(pkt):
    if pkt.haslayer(Dot11):
        dot11_layer = pkt.getlayer(Dot11)  # 获取802.11层信息
        if dot11_layer.addr2 and (dot11_layer.addr2 not in devices):
            devices.add(dot11_layer.addr2)  # 如果addr2（发送者地址）未出现过，则添加到集合中
            print(len(devices), dot11_layer.addr2, dot11_layer.payload.name)

# 抓取指定数量的数据包，并对每个数据包调用 PacketHandler 函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
- 代码解释：
    这是一个基于Scapy的Wi-Fi设备探测脚本，用于扫描并统计周围无线设备的MAC地址，实时输出新发现的设备信息（按发现顺序编号）
- 运行截图：
    ![alt text](img/ex3运行.png)

### `exp-4.py`
```python
#!/usr/bin/env python
import sys
from scapy.all import *

ssids = set()  # 用于存储已发现的SSID

def PacketHandler(pkt):
    if pkt.haslayer(Dot11Beacon):
        temp = pkt
        # 遍历Dot11Elt层，查找ID为0（SSID信息）的元素
        while temp:
            temp = temp.getlayer(Dot11Elt)
            if temp and temp.ID == 0 and (temp.info not in ssids):
                ssids.add(temp.info)
                print(len(ssids), pkt.addr3, temp.info)  # 输出SSID数量、BSSID（addr3）和SSID信息
                break
            temp = temp.payload

# 抓取指定数量的数据包，并对每个数据包调用 PacketHandler 函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
- 代码解释：
    这是一个基于Scapy的Wi-Fi热点扫描脚本，通过抓取`Beacon帧`，遍历其Dot11Elt元素提取SSID信息，对未出现过的SSID进行记录和打印（显示SSID数量、BSSID及SSID内容）。
- 运行截图：
    ![alt text](img/ex4运行.png)

### `exp-5.py`
```python
#!/usr/bin/env python
import sys
from scapy.all import *

ssids = set()  # 存储SSID
clientprobes = set()  # 存储客户端探测请求

def PacketHandler(pkt):
    if pkt.haslayer(Dot11ProbeReq): # 检查捕获的数据包是否包含 Dot11ProbeReq 层
        if len(pkt.info) > 0: # 忽略空的探测请求
            testcase = str(pkt.addr2) + '---' + str(pkt.info) # 构造唯一的客户端探测标识：MAC地址与探测SSID组合
            if testcase not in clientprobes: # 判断该唯一标识是否已存在于 clientprobes 集合中，如果不存在说明是一个新发现的探测请求，并将新的探测请求加进去
                clientprobes.add(testcase)
                print("New Probe Found: " + str(pkt.addr2) + ' ' + str(pkt.info))# 打印新探测请求的来源 MAC 地址和探测的 SSID。
                print("\n--------Client Probes Table------\n")
                counter = 1
                for probe in clientprobes:
                    [client, ssid] = probe.split('---')
                    print(counter, client, ssid)
                    counter = counter + 1
                print("\n---------------------------------\n") # 遍历 clientprobes 集合中所有记录，分别得到客户端的 MAC 地址和对应的 SSID，并打印出序号、MAC 地址及 SSID

# 抓取指定数量的数据包，并对每个数据包调用 PacketHandler 函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
- 代码解释：
    这是一个 Wi-Fi 客户端探测请求嗅探脚本，用于捕获和分析设备主动搜索无线网络时发送的 `Probe Request` 帧，实时统计客户端MAC地址及其探测的SSID列表
- 运行截图：
    ![alt text](img/ex5运行.png)

### `exp-6.py`
```python
from scapy.all import *

hidden_ssid_aps = set()  # 存储隐藏SSID的AP（BSSID）

def PacketHandler(pkt):
    if pkt.haslayer(Dot11Beacon):# 如果Beacon帧中SSID信息为空，则认为是隐藏SSID网络
        if not pkt.info:
            if pkt.addr3 not in hidden_ssid_aps:
                hidden_ssid_aps.add(pkt.addr3)
                print("HIDDEN SSID Network Found! BSSID: ", str(pkt.addr3))
    elif pkt.haslayer(Dot11ProbeResp) and (pkt.addr3 in hidden_ssid_aps):# 如果Probe Response来自之前发现的隐藏SSID AP，则尝试解密隐藏的SSID 
        print("HIDDEN SSID Uncovered!", str(pkt.info), str(pkt.addr3))
# 抓取指定数量的数据包，并对每个数据包调用 PacketHandler 函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
- 代码解释：
    这是一个 隐藏Wi-Fi网络检测脚本，专门用于发现并尝试揭露周围隐藏SSID的无线网络（即不广播SSID名称的热点）。脚本通过分析`Beacon帧`和`Probe Response`帧来识别和破解隐藏SSID
- 运行截图：
    ![alt text](img/ex6运行.png)

### `exp-7.py`
```python
import sys
from scapy.all import *

mymac = "aa:aa:aa:aa:aa:aa"  # 自定义MAC地址（伪造的地址）
brdmac = "ff:ff:ff:ff:ff:ff"  # 广播地址

# 从文件中读取每一行SSID，构造Probe Request帧并发送
for ssid in open(sys.argv[1], 'r').readlines():
    pkt = RadioTap() / Dot11(type=0, subtype=4, addr1=brdmac, addr2=mymac, addr3=brdmac) / \
          Dot11ProbeReq() / \
          Dot11Elt(ID=0, info=ssid.strip()) / \
          Dot11Elt(ID=1, info="\x02\x04\x0b\x16") / \
          Dot11Elt(ID=3, info="\x08")
    print ("Trying SSID:", ssid)
    sendp(pkt, iface="wlan0mon", count=3, inter=0.3)  # 发送3次，间隔0.3秒
```
- 代码解释：
    这是一个 主动式Wi-Fi探针攻击脚本，通过伪造Probe Request帧（探测请求）批量测试指定SSID列表，模拟客户端搜索行为，可用于检测隐藏网络或测试无线AP的响应策略
- 运行截图：
    ![alt text](img/ex7运行.png)

---

## 遇到的问题及解决方案
- exp-4.py和exp-6.py，可能会出现运行之后没有捕捉到隐藏SSID的情况，只要增加捕获的包的数量，多次探测即可解决。
