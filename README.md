Dischat 聊天应用
 
该应用支持在线社区聊天室的实时消息功能，同时也可与他人进行一对一私信沟通。
 
系统依赖
 
本应用采用Ruby on Rails搭建JSON接口服务，前端基于Redux和React开发。
前端代码存放于 /frontend/ 目录下，对接Rails提供的 static_pages#root 静态页面。
 
配置方法
 
配置本应用时，执行 npm install 和 bundle install 命令，安装所需依赖包。
执行 npm run webpack 可将 /frontend/ 目录下的JavaScript文件编译为 /app/assets/javascripts/bundle.js 和 /app/assets/javascripts/bundle.js.map 文件。
启动Rails服务后，系统会自动在页面中引入该编译后的 bundle.js 文件，服务启动命令为 rails start 。
 
数据库创建
 
使用本应用的数据库，需提前安装并运行PostgreSQL数据库服务。
数据库结构通过Rails迁移文件管理，执行 rails db:create 和 rails db:migrate 命令即可创建并生成数据库结构；也可执行 rails db:seed 命令为数据库填充测试/初始数据。
 
