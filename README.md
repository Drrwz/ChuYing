# ChuYing
作业帮口算PK比大小自动化工具  
基于[KousuanPkAssistant-v0.9.1](https://github.com/KkinW-dev/KousuanPkAssistant)使用AI改进  
褚嬴0.40.0已在作业帮14.56.2测试过  
**未在所有实体机上测试褚嬴0.40.0所有功能，可能存在bug**
## 为什么选择褚嬴
### 相比KousuanPkAssistant-v0.9.1：  
-界面更漂亮  
-增加：连续PK  
-增加：达到次数上限后停止PK  
-增加：结束后停止  
-可无视人机验证，安心挂机  
-修复：需要手动输入正确答案才可答题的bug  
-减少：对小猿的支持  
### 相比传统连点器：  
-答案全对，获得“⚡”更多，轻松上榜一
## 使用褚嬴
1.在[Releases](https://github.com/Drrwz/ChuYing/releases)中下载最新版本并安装  
2.打开褚嬴，依次点击设置>权限与授权>打开无障碍设置>-褚嬴无障碍答题服务>使用-褚嬴无障碍答题服务>允许  
3.回到褚嬴，依次点击启动自动答题>打开作业帮  
4.在作业帮（14.56.2）中登录后，依次点击首页>全部>口算PK>比大小（必须是比大小）  
5.此时褚嬴会自动答题
## 使用建议
-授予褚嬴通知权限  
-启用 主页>显示悬浮窗  
-启用 主页>达到次数上限后停止PK（8、防沉迷设置
每日累计PK场次超过1000场，将不再获得经验）  
-小心使用褚嬴（7、外挂刷分处理原则
外挂刷分，一经发现将会严肃处理，清除对应学科的等级、经验和排行；）
## 构建
JDK 17、Android SDK Platform 35、Build-Tools 35.0.1。  
./gradlew \:app:assembleDebug  
输出：app/build/outputs/apk/debug/app-debug.apk。
