1.安装证书操作步骤

（1）从抓包软件中下载证书

打开 Charles，顶部菜单栏点击help-ssl proxying-save charles···，保存证书

（2）启动模拟器，在菜单栏顶部打开设置中心，勾选可写系统盘，保存重启

（3）执行命令：

openssl x509 -subject_hash_old -in /Users/game-netease/Downloads/charles-ssl-proxying-certificate.pem  

输出结果第一行类似：af06d509

将charles-ssl-proxying-certificate.pem更名为 af06d509.0

（4）用adb把证书放到系统目录

adb root 在模拟器中会弹出超级用户提示，勾选允许

adb push /Users/game-netease/Downloads/af06d509.0  /system/etc/security/cacerts

adb shell "chmod 664 /system/etc/security/cacerts/af06d509.0"

（5）打开要抓包的软件即可