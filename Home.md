#Download
支持断点续传功能的Android下载Demo，该demo是对慕课网的Android-Service系列之断点续传下载视频的改造。

#完成的功能：
	1.文件的下载，暂停和断点续传
	2.自动开始未完成的下载任务

#注意事项
>.使用之前，请先确定下载文件服务器是否支持断点续传功能。
>.使用curl进行测试，测试时将http连接换成自己要下载文件的连接，例如：
>.curl -i --range 0-9 http://www.baidu.com/img/bdlogo.gif
>.在cmd命令行中通过百度logo测试百度服务器是否支持断点续传，如果出现:
Accept-Ranges: bytes
Content-Length: 10
则说明服务器支持断点续传功能。

#使用
使用参考MainActivity的代码。
