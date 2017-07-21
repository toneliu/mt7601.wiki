mt7601 Liunx驱动支持小度wifi,360wifi,Linux

使用lsusb命令可以获取USB设备ID。
小度wifi为2955:0001或2955:1001 　　360WIFI2为148F:760B
二者均使用Mediatek Ralink MT7601芯片，都是在Mediatek官网下载MT7601U USB驱动源码包.
修改common/rtusb_dev_id.c文件，在
{USB_DEVICE(0x148f,0×7601)}, /* MT 6370 */下面加上
{USB_DEVICE(0×2955,0×0001)}, /* XiaoDu Wifi */

{USB_DEVICE(0×2955,0×1001)}, /* XiaoDu Wifi */

{USB_DEVICE(0x148f,0x760b)}, /* 360 Wifi */

使用make 命令编译后，执行make install 。
根据iwpriv_usage.txt，执行初始化或重启系统，网卡就可以使用了