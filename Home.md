Welcome to the webauthn-demo wiki!


# 缘起
本项目的基本内容，来自Fido Alliance的webauthn-demo:
https://github.com/fido-alliance/webauthn-demo
但这个Demo是其实不是一个完整的Demo项目，而是一个WorkShop的配套和基础项目。
https://slides.com/fidoalliance/jan-2018-fido-seminar-webauthn-tutorial#/
这个WorkShop很好的解释了如何使用NodeJS和HTML/JS建立一个基本的Webauthn应用的架构、流程和基本算法。

因此，本项目在其工作的基础上，完善为一个可以具备完整功能的Demo，同时，对其项目结构和依赖进行了优化，使其更容易移植和适应笔者的运行环境。主要的改进包括：
* 裁剪了JQUERY的依赖，前端使用纯HTML/JS实现，方便移植
* 修改了Express的依赖，替换以fastify实现
* 合并了部分模块，使其结构更合理简洁
* 中文化，主要是相关的界面和提示信息，方便演示
* 增加完善配置方式和信息，方便移植和再部署

现有存在的问题包括
* 认证信息未持久化，项目中直接使用一个全局变量作为认证信息的存储
* 只能在本地页面演示(localhost)，可能是由于收到浏览器凭证API的限制



