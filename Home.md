# Welcome to the linphone-android wiki!
## 编译步骤简介
由于网络问题，下载工程代码需要很长时间，尝试了几次，发现都不能成功clone下来代码，于是想到另一种方法来编译UI代码
步骤如下：
1. 直接下载linphone-android的ZIP包代码到本地
2. 从MAVEN仓库下载aXMLRPC-1.8.0.jar
3. 从官网下载liblinphone sdk for android压缩包
4. 下载linphone源码，也就是liblinphone

以上完成了准备工作，接下来要修改代码：
因为在魅族MX5手机上打开直接黑屏，无法启动，而相同的APK在荣耀5X手机上就是正常的，查看日志发现，原来是调用LinphoneFriendImpl类中的setName方法参数为空导致JNI直接CORE了，所以在上面第4步时只要找到这个类并修改下setName方法（判空一下就行），然后把编译好的class替换掉官方liblinphone.jar中的类即可