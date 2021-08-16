# 扩展（非使用必须掌握内容）
## 使用命令安装apk
```bash
sudo /usr/bin/uengine-session-launch-helper -- uengine install --apk='apk路径'
```
## 使用命令运行Android app
```bash
/usr/bin/uengine-launch.sh --package=APK包名 --component=APK的Activity
```
## 使用命令卸载apk
```bash
pkexec /usr/bin/uengine-session-launch-helper -- uengine uninstall --pkg='apk包名'
```
## 获取apk信息（包名）
```bash
aapt dump badging apk路径
```

## 清空Android系统设置/数据
```bash
sudo rm -rfv /data/uengine
```
## 启用或禁用 uengine
启用：
```bash
sudo systemctl enable uengine-container uengine-session
sudo systemctl start uengine-container uengine-session
```
禁用：
```bash
sudo systemctl disable uengine-container uengine-session
```