# 概述
本项目是用java + spring-boot搭建的，仅仅是为了开发方便!

# 开发环境
- nginx

# 开发规范
- `html/static`  静态资源文件目录

# 开发说明
## 1. 分析无法请求的资源链接
用浏览器的debug工具，发现访问不了的静态资源，如：

`http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js`，

分析此url由两部分组成，domain + uri：

- domain：`http://ajax.googleapis.com`
- uri：`/ajax/libs/jquery/1.7.1/jquery.min.js`

## 2. 下载资源文件

通过自己的方式，去网上找到`jquery.min.js`文件。

## 3. 建立同样的相对目录

进到项目的`html/static`目录下，按照uri的规则建立目录，如本例应建的目录为：`/html/static/ajax/libs/jquery/1.7.1/`

将`jquery.min.js`文件放到`1.7.1`目录中

## 4. 重启nginx服务

重启nginx服务！
```bat
stop.bat
startup.bat
```
## 5. 在hosts文件中追加内容

打开本机的hosts文件，加入以下内容（如果是windows，则hosts文件位于`C:\Windows\System32\drivers\etc`）

```bash
127.0.0.1 ajax.googleapis.com
```

## 6. 测试

测试访问[http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js](http://127.0.0.1/ajax/libs/jquery/1.7.1/jquery.min.js)和[http://127.0.0.1/ajax/libs/jquery/1.7.1/jquery.min.js](http://127.0.0.1/ajax/libs/jquery/1.7.1/jquery.min.js)，能正常访问，并且速度奇快！

## 7. 整理

打开项目中的`hosts.list`文件，追加内容到里面，以备别人拷贝

`127.0.0.1 ajax.googleapis.com`

## 8. 提交代码并推送

```bast
git add
git commit
git push
```

ok!