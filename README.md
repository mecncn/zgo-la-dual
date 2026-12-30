# ZgoCloud 洛杉矶双ISP家宽VPS评测：9929+CMIN2回程，年付$58起

ZgoCloud 最近在洛杉矶上线了新的优化线路机型，主打双 ISP 家宽属性，回程分别走联通 9929 与移动 CMIN2。下面用实测数据把这台机器的性能、路由和解锁情况完整拆一遍。

## 套餐与价格

| 内存 | CPU | NVMe | 流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 1G | 1核 | 10G | 500G/月@百兆带宽 | $58/年 | [购买链接](https://lihi2.me/4oFe4) |
| 2G | 2核 | 20G | 1T/月@百兆带宽 | $108/年 | [购买链接](https://lihi2.me/4oFe4) |

---

### GB5 / 综合跑分

处理器为 AMD EPYC 7002 系列（实测识别为 EPYC 7452），磁盘 IO 表现不错，整体成绩属于同价位正常水准：

```
Sun May 31 02:38:15 AM PDT 2026
Basic System Information:
---------------------------------
Uptime      : 0 days, 0 hours, 48 minutes
Processor   : AMD EPYC 7452 32-Core Processor
CPU cores   : 1 @ 2345.592 MHz
AES-NI      : ✔ Enabled
VM-x/AMD-V  : ❌ Disabled
RAM         : 926.1 MiB
Swap        : 1024.0 MiB
Disk        : 9.9 GiB
Distro      : Debian GNU/Linux 12 (bookworm)
Kernel      : 6.1.0-9-amd64
VM Type     : KVM
IPv4/IPv6   : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP     : NTT America, Inc.
ASN     : AS2914 NTT America, Inc.
Host    : NTT America, Inc
Location: Redmond, Washington (WA)
Country : United States

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda3):
---------------------------------
Block Size | 4k (IOPS)        | 64k (IOPS)
---------- | ---------------- | ----------------
Read       | 230.93 MB/s (57.7k) | 886.29 MB/s (13.8k)
Write      | 231.54 MB/s (57.8k) | 890.95 MB/s (13.9k)
Total      | 462.48 MB/s (115.6k)| 1.77 GB/s (27.7k)
           |                  |
Block Size | 512k (IOPS)     | 1m (IOPS)
---------- | ---------------- | ----------------
Read       | 1.02 GB/s (1.9k) | 1.06 GB/s (1.0k)
Write      | 1.07 GB/s (2.0k) | 1.13 GB/s (1.1k)
Total      | 2.09 GB/s (4.0k) | 2.19 GB/s (2.1k)

Geekbench 5 Benchmark Test:
---------------------------------
Test        | Value
----------- | -----
Single Core | 1076
Multi Core  | 1059
Full Test   | https://browser.geekbench.com/v5/cpu/24341288

YABS completed in 2 min 41 sec
```

---

### 三网测速

本次只成功跑出电信方向的结果，单线程即可跑满百兆口，成绩符合预期：

![](./assets/img-74c577ec20.png)

---

### 三网路由

**去程**

- 电信：北京/上海 4134 直连洛杉矶
- 联通：北京 4837 → 欧洲 NTT → 洛杉矶
- 移动：广东 9808 → 香港 9808 → 洛杉矶

**回程**

- 电信、联通：9929
- 移动：CMIN2

从路由质量看，电信优于移动，移动又优于联通，整体只能算中规中矩。以下是各地实测的完整回程数据：

```
北京电信 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  *
2  *
3  *
4  *
5  162.219.85.145  AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 141.41 ms / 141.16 ms / 141.33 ms
6  162.219.85.1    AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 142.74 ms / 142.66 ms / 142.85 ms
7  210.14.165.33   *       [CNC-BACKBONE] 中国 上海 联通 141.85 ms / 141.90 ms / 141.91 ms
8  218.105.131.125 AS9929  [CNC-BACKBONE] 中国 北京 chinaunicom.cn 联通 CUII 170.40 ms / 170.41 ms / 170.54 ms [MPLS: Lbl 5447, TC 0, S 1, TTL 1]
9  210.78.30.166   *       [CNC-BACKBONE] 中国 北京 CU-CNC-Peer chinaunicom.cn 联通 CUII 163.71 ms / 164.16 ms / 163.98 ms
14 106.120.254.2   AS4847  [CHINANET-GD] 中国 北京 bj.189.cn 161.23 ms / 161.08 ms / 161.42 ms
15 219.141.147.210 AS4847  [CHINATELECOM-BJ] 中国 北京 bj.189.cn 161.38 ms / 161.28 ms / 161.24 ms
----------------------------------------------------------------------
上海电信 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
3  10.52.5.1       *       RFC1918 0.54 ms / 0.43 ms / * ms
5  162.219.85.145  AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 141.19 ms / 140.92 ms / 140.76 ms
6  162.219.85.173  AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 135.34 ms / 135.32 ms / 135.23 ms
7  210.14.165.9    *       [CNC-BACKBONE] 中国 上海 联通 136.24 ms / 136.25 ms / 136.34 ms
8  218.105.2.150   AS9929  [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 136.25 ms / 136.79 ms / 136.20 ms
11 61.152.25.225   AS4812  [CHINANET-SH] 中国 上海 chinatelecom.cn 电信 156.62 ms / * ms / * ms
12 61.172.92.26    AS4812  中国 上海市 chinatelecom.cn 电信 140.37 ms / 140.32 ms / 140.40 ms
13 202.96.209.133  AS4812  [CHINANET-SH] 中国 上海 chinatelecom.cn 电信 ns-pd.online.sh.cn 140.50 ms / 140.49 ms / 140.45 ms
----------------------------------------------------------------------
深圳电信 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
5  162.219.85.145  AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 141.10 ms / 141.25 ms / 141.11 ms
6  203.160.75.218  AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 135.42 ms / 135.35 ms / 135.30 ms
7  218.105.2.205   AS9929  [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 137.33 ms / 137.35 ms / 137.43 ms
8  218.105.131.197 AS9929  [CNC-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 CUII 150.06 ms / 150.39 ms / 150.04 ms [MPLS: Lbl 4753, TC 0, S 1, TTL 1]
12 14.147.127.6    AS134774 [CHINANET-GD] 中国 广东 深圳 chinatelecom.cn 电信 168.74 ms / 168.70 ms / * ms
----------------------------------------------------------------------
北京联通 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
5  162.219.85.145  AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 140.87 ms / 140.84 ms / 141.22 ms
6  162.219.85.5    AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 141.20 ms / 141.35 ms / 141.21 ms
7  210.14.165.9    *       [CNC-BACKBONE] 中国 上海 联通 142.17 ms / 142.24 ms / 142.28 ms
8  218.105.131.101 AS9929  [CNC-BACKBONE] 中国 北京 chinaunicom.cn 联通 CUII 168.05 ms / 167.94 ms / 167.93 ms [MPLS: Lbl 4317, TC 0, S 1, TTL 1]
9  210.78.30.158   *       [CNC-BACKBONE] 中国 北京 chinaunicom.cn 联通 CUII 164.09 ms / 164.14 ms / 164.05 ms
10 219.158.32.45   AS4837  [CU169-BACKBONE] 中国 北京 chinaunicom.cn 联通 212.17 ms / * ms / * ms
13 202.106.50.1    AS4808  [UNICOM-BJ] 中国 北京 丰台区 www.bbn.com.cn 联通 211.80 ms / 211.81 ms / 211.85 ms
----------------------------------------------------------------------
上海联通 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  AS2914 美国 加利福尼亚州 洛杉矶 gin.ntt.net 12.84 ms / 16.91 ms / 12.93 ms
3  10.52.2.1        *       RFC1918 0.50 ms / 5.73 ms / 3.49 ms
5  162.219.85.145   AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 140.94 ms / 140.83 ms / 141.13 ms
6  162.219.85.173   AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 135.35 ms / 135.31 ms / 135.30 ms
7  210.14.165.33    *       [CNC-BACKBONE] 中国 上海 联通 135.92 ms / 135.95 ms / 136.09 ms
8  218.105.2.174    AS9929  [CNC-BACKBONE] 中国 上海 chinaunicom.cn 联通 CUII 137.58 ms / 137.46 ms / 137.49 ms
9  219.158.32.1     AS4837  [CU169-BACKBONE] 中国 上海 chinaunicom.cn 联通 255.66 ms / * ms / * ms
13 210.22.97.1      AS17621 [CNCNET-SH] 中国 上海 闵行区 chinaunicom.cn 联通 207.01 ms / 207.04 ms / 207.05 ms
----------------------------------------------------------------------
深圳联通 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  AS2914 美国 加利福尼亚州 洛杉矶 gin.ntt.net 13.45 ms / 17.09 ms / 17.71 ms
3  10.52.2.1        *       RFC1918 0.46 ms / 0.54 ms / 0.55 ms
5  162.219.85.145   AS10099 [CUG-BACKBONE] 美国 加利福尼亚 洛杉矶 chinaunicomglobal.com 联通 140.90 ms / 140.85 ms / 141.05 ms
6  162.219.85.5     AS10099 [CUG-BACKBONE] 中国 上海 chinaunicomglobal.com 联通 141.23 ms / 141.22 ms / 141.20 ms
7  210.14.165.33    *       [CNC-BACKBONE] 中国 上海 联通 141.95 ms / 141.76 ms / 141.85 ms
8  218.105.131.197  AS9929  [CNC-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 CUII 156.05 ms / 156.02 ms / 155.96 ms [MPLS: Lbl 5567, TC 0, S 1, TTL 1]
11 219.158.16.201   AS4837  [CU169-BACKBONE] 中国 广东 广州 chinaunicom.cn 联通 228.66 ms / 228.78 ms / 228.96 ms
12 221.4.0.126      AS17816 [UNICOM-GD] 中国 广东 深圳 中国联通 联通 287.45 ms / * ms / * ms
13 120.80.147.254   AS17623 [APNIC-AP] 中国 广东 深圳 chinaunicom.cn 联通 240.68 ms / 241.41 ms / 240.71 ms
14 210.21.196.6     AS17623 中国 广东 深圳 宝安区 chinaunicom.cn 联通 dns2-ftcg.gdsz.cncnet.net 244.84 ms / 244.72 ms / 244.70 ms
----------------------------------------------------------------------
北京移动 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  AS2914 美国 加利福尼亚州 洛杉矶 gin.ntt.net 13.68 ms / 9.72 ms / 17.21 ms
3  10.52.8.1        *       RFC1918 0.45 ms / 0.60 ms / * ms
5  100.58.80.7      *       美国 12.03 ms / * ms / * ms
11 223.120.197.1    AS58807 [CMIN2-NET] 美国 加利福尼亚 洛杉矶 cmi.chinamobile.com 移动 128.48 ms / 128.32 ms / 132.13 ms [MPLS: Lbl 148272, TC 3, S 1, TTL 1]
12 223.120.161.5    AS58807 [CMIN2-NET] 中国 上海 洛杉矶-上海 cmi.chinamobile.com 移动 126.81 ms / 126.47 ms / 126.53 ms
13 221.183.92.117   AS9808  [CMNET] 中国 上海 X-I chinamobileltd.com 移动 127.92 ms / 127.91 ms / 127.91 ms
14 221.183.87.217   AS9808  [CMNET] 中国 上海 I-C chinamobileltd.com 移动 128.59 ms / 128.60 ms / 128.58 ms
15 221.183.87.194   AS9808  [CMNET] 中国 上海 chinamobileltd.com 移动 128.32 ms / 128.49 ms / 128.46 ms
16 111.24.2.1       AS9808  [CMNET] 中国 北京 chinamobileltd.com 移动 152.43 ms / 156.30 ms / 152.39 ms
17 221.183.125.42   AS9808  [CMNET] 中国 北京 chinamobileltd.com 移动 183.12 ms / 183.11 ms / 183.06 ms
19 221.179.155.161  AS56048 [CMNET] 中国 北京 bj.10086.cn 移动 183.81 ms / 183.79 ms / 183.76 ms
----------------------------------------------------------------------
上海移动 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  AS2914 美国 加利福尼亚州 洛杉矶 gin.ntt.net 10.41 ms / 14.87 ms / 8.64 ms
5  100.58.80.7      *       美国 ec2-100-58-80-7.compute-1.amazonaws.com 0.77 ms / 0.64 ms / 0.78 ms
11 223.120.197.1    AS58807 [CMIN2-NET] 美国 加利福尼亚 洛杉矶 cmi.chinamobile.com 移动 131.03 ms / 127.54 ms / 127.40 ms [MPLS: Lbl 148272, TC 3, S 1, TTL 1]
12 223.120.161.5    AS58807 [CMIN2-NET] 中国 上海 洛杉矶-上海 cmi.chinamobile.com 移动 126.57 ms / 126.57 ms / 126.48 ms
13 221.183.92.117   AS9808  [CMNET] 中国 上海 X-I chinamobileltd.com 移动 127.99 ms / 127.91 ms / 128.00 ms
14 221.183.87.217   AS9808  [CMNET] 中国 上海 I-C chinamobileltd.com 移动 128.67 ms / 128.59 ms / 128.61 ms
15 221.183.179.17   AS9808  [CMNET] 中国 上海 chinamobileltd.com 移动 129.32 ms / 129.32 ms / 129.26 ms
18 211.136.112.252  AS24400 [CMNET] 中国 上海 sh.10086.cn 移动 158.12 ms / 158.36 ms / 158.26 ms
19 211.136.112.200  AS24400 [CMNET] 中国 上海 浦东新区 sh.10086.cn 移动 156.36 ms / 156.52 ms / 156.34 ms
----------------------------------------------------------------------
深圳移动 NextTrace v1.7.0 2026-05-29T14:00:13Z 4c4c07c
1  AS2914 美国 加利福尼亚州 洛杉矶 gin.ntt.net 16.93 ms / 20.39 ms / 16.30 ms
5  100.58.80.7      *       美国 0.87 ms / 37.30 ms / 0.86 ms
11 223.120.197.1    AS58807 [CMIN2-NET] 美国 加利福尼亚 洛杉矶 cmi.chinamobile.com 移动 127.00 ms / * ms / * ms [MPLS: Lbl 148272, TC 3, S 1, TTL 1]
12 223.120.161.5    AS58807 [CMIN2-NET] 中国 上海 洛杉矶-上海 cmi.chinamobile.com 移动 126.54 ms
13 223.120.161.5    AS58807 [CMIN2-NET] 中国 上海 洛杉矶-上海 cmi.chinamobile.com 移动 126.47 ms / 126.52 ms / 126.49 ms
14 221.183.92.117   AS9808  [CMNET] 中国 上海 X-I chinamobileltd.com 移动 128.00 ms / 127.97 ms
15 221.183.87.217   AS9808  [CMNET] 中国 上海 I-C chinamobileltd.com 移动 128.61 ms / 128.62 ms / 128.67 ms
16 221.183.179.17   AS9808  [CMNET] 中国 上海 chinamobileltd.com 移动 129.40 ms / 129.33 ms / 129.36 ms
17 111.24.2.1       AS9808  [CMNET] 中国 北京 chinamobileltd.com 移动 152.32 ms / 152.81 ms / 152.34 ms / 153.93 ms
18 221.183.125.42   AS9808  [CMNET] 中国 北京 chinamobileltd.com 移动 183.00 ms / 183.08 ms / * ms
19 120.196.165.24   AS56040 [APNIC-AP] 中国 广东 深圳 gd.10086.cn 移动 184.13 ms / * ms / * ms
```

---

### IP 解锁与 IP 质量

解锁表现相当亮眼。需要提前说明的是：这个 IP 只是在数据库里被标记为 ISP 家宽类型，本质上仍然属于 hosting 段，并非真正意义上的住宅宽带。

![](./assets/img-9321b6cfe0.png)

IP 本身也比较干净：

![](./assets/img-b42358a11f.png)

---

### 总结

这台机器的亮点集中在回程：9929 与 CMIN2 的组合在晚高峰表现可期。短板则在去程——联通方向绕行了 NTT 欧洲节点，属于上游层面的调度，商家本身无法调整。按运营商划分，电信体验最好，移动可用，联通相对一般。

解锁方面是它的加分项，IP 质量也保持得不错，跑 AI 服务、TikTok、Netflix 等场景都能胜任。如果你的主要流量走电信或移动，且看重流媒体解锁，这套年付 $58 起的方案值得考虑，可以直接通过[这个链接下单](https://lihi2.me/4oFe4)；如果对联通线路有硬性要求，建议先小规模测试再决定。

 
