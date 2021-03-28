Welcome to the now-subconverter wiki!

使用github action对最新commit进行编译，使用zeit.co进行自动部署，可以使用多种方式随subconverter更新而自动更新（手动执行也不错）。

# github action
见[workflow文件](https://github.com/zhongfly/now-subconverter/blob/master/.github/workflows/main.yml)

其中设置通过workflow_dispatch触发action，输入变量`message`作为commit信息