# 接口文档 v1.0

## 规范说明

### 字符编码

HTTP通讯及报文BASE64编码均采用UTF-8字符集编码格式。

### 格式说明

| 符号 | 说明                                        |
| ---- | :------------------------------------------ |
| R    | 报文中该元素必须出现（Required）            |
| O    | 报文中该元素可选出现（Optional）            |
| C    | 报文中该元素在一定条件下出现（Conditional） |

### 请求内容（RequestData）明文结构说明

采用JSON格式，其中包含Header（公有参数）、Body（私有参数）节点：

名称|描述|备注
:--|:--|:--
公共参数|每个接口都包含的通用参数，以JSON格式存放在Header属性|详见以下公共参数说明
私有参数|每个接口特有的参数，以JSON格式存放在Body属性|详见每个接口定义

### 响应报文结构
#### 结构说明
所有接口响应均采用JSON格式，如无特殊说明，每次请求的返回值中，都包含下列字段：

参数名称|类型|出现要求|描述  
:----|:---|:------|:---
code|int|R|响应码，代码定义请见“附录 响应吗说明”
msg|string|R|响应描述
data|object|R|详见每个接口定义


#### 响应报文示例

```json
{
    "code":200,
    "msg":"调用成功",
    "data":{
        "token": "wygqljcvhbw"
    }
}
```

## 接口定义

### 登录注册相关

#### 登录

- **接口说明：** 用户登录
- **接口地址：** /usr/login

##### 请求参数

> 如非三方登录

参数名称|类型|出现要求|描述  
:----|:---|:------|:---
Header|&nbsp;|R|请求报文头
&emsp;token|string|R|用户登录后token，没有登录则为空字符串
&emsp;version|string|R|接口版本号
&emsp;timestamp|long|R|当前UNIX时间戳
Body|&nbsp;|R|见示例

请求示例：

```
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "usr_email": "xxxx@gmail.com",
        "password": "xxxxxx"
    }
}
```

##### 返回结果

|参数名称|类型|出现要求|描述  |
|:----|:---|:------|:---|
|Code|int|R|响应码|
|Msg|string|R|&nbsp;|
|Data|object|R|&nbsp;|

示例：

```
{
    "code": 200,
    "msg": "success",
    "data":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "usrName":"张三",
        "profileUrl":"https://img.xx.net/afdicew8751.png"
    }
}
```


#### 注册

### 病种相关

## 附录

### A 响应码

| 响应码 | 说明                         |
| ------ | :--------------------------- |
| 200    | 处理成功                     |
| 301    | 解析报文错误                 |
| 302    | 无效调用凭证【比如没有登录】 |
| 303    | 参数不正确                   |
| 500    | 系统内部错误                 |
| 999    | 处理失败                     |