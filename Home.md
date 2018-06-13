Welcome to the chrome-console wiki!

## 目标

前端已经有不少用于同类工具了，例如 [vConsole](https://github.com/Tencent/vConsole)、[eruda](https://github.com/liriliri/eruda)，我也都用过一段时间，对于习惯了 Chrome DevTools 的我，希望有一款移动端的 Web 调试工具能具有桌面 Chrome DevTools 相似的强大功能和 UI。这就是我开发这款工具的初衷。


## 路线图

**v0.1**
* 实现 console 面板
    * 支持 console 的 log/warn/error/info/debug
    * 支持 console 的 clear
* 实现 network 面板
  * 支持展示 XMLHttpRequest 请求的概略信息

**v0.2**
* console 面板
  * 支持以树形结构输出对象
  * log等接口支持格式化参数（`%i`,`%O`,`%s`）
* network 面板
  * 请求 headers 面板增加展示响应头、GET 查询参数、POST 请求数据
  * 请求 response 面板增加语法高亮
  * 增加 preview 面板，支持按数据格式预览响应内容