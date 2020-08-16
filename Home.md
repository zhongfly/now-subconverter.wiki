Welcome to the now-subconverter wiki!

使用github action对最新commit进行编译，使用zeit.co进行自动部署，使用ifttt+cloudflare worker推送commit更新信息。

# github action
见[workflow文件](https://github.com/zhongfly/now-subconverter/blob/master/.github/workflows/main.yml)

其中设置通过workflow_dispatch触发action，输入变量`message`作为commit信息

# cloudflare worker
部署后，将ifttt发送的请求转发至`url`地址，并且添加`'Authorization'`请求头，去除ifttt发送的message中首尾的空格与回车。

使用的js脚本见[wiki](https://github.com/zhongfly/now-subconverter/wiki/cloudflare-worker%E8%84%9A%E6%9C%AC)


# ifttt设置：
if this then that

this：通过RSS订阅出现new item触发，[RSS订阅链接](https://github.com/tindy2013/subconverter/commits/master.atom)

that：执行动作Wwebhook中的make a web request

method：POST

Content Type：application/json

URL：`https://xxxxxx.xxxxxx.workers.dev/?https://api.github.com/repos/_user_/_repo_/actions/workflows/_workflow_file_name_/dispatches`

其中`https://xxxxxx.xxxxxx.workers.dev/`为部署的worker地址，_workflow_file_name_为xxx.yml（包含后缀）

请求体（body）：

```
{
     "token": "your github repo token",

     "ref": "master",

     "inputs": {

         "message": "<<<{{EntryTitle}}>>>"
     }
 }
```
