Ubuntu 22.04 xrdp闪退最常见的原因是环境变量冲突和dbus-x11组件缺失，其次是会话冲突或配置文件问题。问题可能集中在startwm.sh配置和dbus组件上。

方案一：修复环境变量和dbus配置（最有效）
步骤1：安装dbus-x11

sudo apt install dbus-x11 -y

步骤2：修改startwm.sh配置文件

sudo nano /etc/xrdp/startwm.sh

在文件最开头（#!/bin/sh之后）添加以下内容：

unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR
export $(dbus-launch)

关键位置：确保这几行添加在test -x /etc/X11/Xsession这行代码之前，否则可能不生效。

步骤3：重启服务
sudo systemctl restart xrdp
这个方案解决了90%的Ubuntu 22.04 xrdp闪退问题，因为22.04的GNOME桌面对dbus和会话管理更严格，缺少这些环境变量会导致图形会话启动失败。
