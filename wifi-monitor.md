1、代码修订：添加厂商自己wifi复位管脚

文件：package/network/utils/wifi-monitor/src/wifi_monitor.c

函数：static int pcie_reset

2、验证方法：运行以下命令，等待30s，保证wifi可以自动恢复，可以ping通连接wifi上的终端

cd /sys/bus/pci/devices

echo 0 > 0000\:00\:00.0/enable && echo 1 > 0000\:00\:00.0/enable


3、拷机测试（连续100次，必须100%成功）：每5分钟运行一次第2步骤的命令。
