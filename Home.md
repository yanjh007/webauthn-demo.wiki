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

# 背景和原理
现有的用户认证方式，通常是围绕这密码这种认证方式来进行的，为了提高安全性，人们做了很多努力，如引入密码策略，使用更长更复杂的密码，密码编码和加密方式的改进，一次性和动态密码的使用，但还是有很多问题，如：

* 密码的使用过程可能会被窥视
* 账号可能会被没有感知的劫持或偷窃
* 可能被钓鱼攻击
* 密码在不同的系统间重用
* 密码的重置和恢复过程繁琐
* 密码的记忆和使用不变
* 不安全密码会被重复的输入和使用，增加了安全风险

解决方案： 不使用密码

本项目的主要技术背景是FIDO2。它的出现主要的目的包括：
* 提供一种无密码的认证方式和机制，或者在密码认证基础上的多因子认证加强
* 支持现代操作系统和浏览器应用平台
* 支持多种认证和硬件设备
* 提供更好的安全性
* 提供良好的应用体验和简便的认证过程


相关的名词解释和说明：
* FIDO2
Fast Identity Online,快速在线标识版本2，是一种基于硬件验证器实现的安全身份认证的机制和体系。由FIDO联盟(FIDO Alliance，其核心成员包括Google、Facebook、ebay、Softbank等业界巨头)倡导。FIDO2是Webauthn的超集，增加了CTAP部分，提供了更广泛完善的技术框架。
FIDO2 几乎解决了传统身份验证的所有问题:
安全性：FIDO2 加密登录认证在每个网站上都是唯一的，生物识别技术或密码等秘密永远不会离开用户的设备，也不会存储在服务器上。这种安全模块消除了网络钓鱼、各种形式的密码窃取和反复攻击的风险。
便捷性：用户可以使用指纹识别器、相机传感器、FIDO 安全密钥或个人移动设备等便捷方法进行登录。
私密性：由于 FIDO 密钥对于每个网址都是唯一的，因此它们不能用于跨站点跟踪用户。
可扩展性：网站可以通过简单的 API 调用，在用户每天使用的数十亿设备上的所有受支持的浏览器和平台上启用 FIDO2。

![USB认证器](https://www.ilsoftware.it/public/shots/un_mondo_senza_password_phishing_0418.jpg)


* Webauthn
Webauthn已经成为新的Web认证标准（由W3C在2019年正式发布）。WebAuthn 是 FIDO 联盟指导下的 FIDO2 项目的核心组成部分。该项目的目标是标准化用户对基于 Web 的应用程序和服务的公钥认证的接口。在此之前，该技术已经发展多年，并得到了广泛支持，包括Windows 10, Android, Chrome, Edge, Firefox等主流浏览器平台。


![FIDO2和Webauthn的关系](https://media.fidoalliance.org/wp-content/uploads/2019/04/FIDO2-Graphic-v3.jpg)


* CTAP
Client to Authenticator Protocol, 客户端到认证器协议，CTAP实现了客户端到认证器的关联。

* Authenticator
认证器，在FIDO技术规范中，认证器是关键的一个环节，它提供了硬件和等效的机制，它的本质是一个内置认证算法和私钥认证程序的认证载体。在认证过程中，认证计算和私钥不会离开此硬件，从而保证了认证过程的安全。
认证器的形式可以是USB Key，蓝牙设备或NFC等等，本案中使用的是yubico的Security Key。


* OTP
One Time Password，一次性密码是一种一次性密钥生成算法。OTP本身和Webauthn或FIDO没有直接的关联。但它基于标准OTP算法，程序的实现和集成更加简单。





# 实现过程
根据技术标准和规范，整个系统的应用，分为两个主要流程：注册和认证(登录)。这个过程在Mozilla开发站点有详细的描述

https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API

## 注册

![Webauthn注册](https://mdn.mozillademos.org/files/16189/WebAuthn_Registration_r4.png)

说明：

0 注册请求，包括用户登录名称和显示名称信息

1 服务器收到请求，基于请求构造用户信息结构，响应信息包括用户信息(id,name)、挑战信息和信任域信息(Relying Party)

2 浏览器基于响应信息调用认证器的凭据创建方法(authenticatorMakeCredential() )

3 认证器创建新的密钥对和证明（签名？）

4 认证器将新的公钥、凭据标识和证明信息返回浏览器

5 浏览器创建响应信息，返回给服务器

6 服务器验证响应信息，完成注册过程(如记录用户公钥)

包括：验证挑战信息未被修改，确认来源不变，验证客户端数据签名有效

7 服务器响应注册过程（成功或错误）


## 认证

![Webauthn认证](https://mdn.mozillademos.org/files/15802/MDN%20Webauthn%20Authentication%20(r1).png)

0 客户端请求认证信息，主要包括登录名称

1 服务器响应挑战信息

2 浏览器基于认证信息和挑战信息，调用认证器的凭据获取方法(authenticatorGetCredential)

3 认证器获取凭据，并创建证明

4 认证器返回数据到浏览器

5 浏览器创建响应信息，并返回到服务器

6 服务器验证和完成认证过程

包括：使用公钥验证响应的签名信息，并使用签名确认挑战信息是服务器生成的，确认认证域是匹配的

7 服务器响应认证过程（成功或错误），可能包括颁发应用Token等等



系统实现，在大的组成方面，也分为两个部分， 客户端和服务端

## 客户端
广义的客户端包括操作系统，认证器硬件设备，驱动程序，浏览器，认证协议和认证API。
侠义的客户端主要指运行在浏览器中的认证相关API和过程代码，主要是JavaScript实现。


## 服务端
服务端主要由一系列接口、认证信息处理方法、认证信息的存储和系统间集成构成。对于客户端，主要是指以HTTP协议实现的API接口。







