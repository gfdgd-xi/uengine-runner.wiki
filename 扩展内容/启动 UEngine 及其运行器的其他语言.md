# UEngine 设置语言
## 打开系统设置
在启动器找到或在终端输入
```bash
/usr/bin/uengine-launch.sh --action=android.intent.action.MAIN --package=com.android.settings --component=com.android.settings.Settings
```
打开系统设置
![系统设置主界面](https://storage.deepin.org/thread/202109202210022409_截图_20210920220922.png)

## 添加语言
打开“语言与输入法”，然后点击“语言”

# UEngine 启动制定语言版本
在**终端**输入以下内容即可启动对应语言的版本：  
```bash
# 中文版
env LANG="zh_CN.UTF-8" uengine-runner
# 英语版
env LANG="en_US.UTF-8" uengine-runner
# 或
env LANG=" " uengine-runner  # 如果无法判断语言默认为英语
```
或直接**切换系统语言**也可以  