# 接口文档 v1.0

- [规范说明](#----)
  * [字符编码](#----)
  * [格式说明](#----)
  * [请求内容（RequestData）明文结构说明](#-----requestdata-------)
  * [响应报文结构](#------)
    + [结构说明](#----)
    + [响应报文示例](#------)
- [接口定义](#----)
  * [登录注册相关](#------)
    + [登录](#--)
      - [请求参数](#----)
      - [返回结果](#----)
    + [注册](#--)
  * [病种病例相关](#------)
    + [1.查找全部病种](#1------)
      - [请求参数](#-----1)
      - [返回结果](#-----1)
    + [1.查找全部病例](#1------)
      - [请求参数](#-----2)
      - [返回结果](#-----2)
    + [2.查找某个病例](#2------)
      - [请求参数](#-----3)
      - [返回结果](#-----3)
    + [3.删除某个病例](#3------)
      - [请求参数](#-----4)
      - [返回结果](#-----4)
    + [4.添加某个病例](#4------)
      - [请求参数](#-----5)
      - [返回结果](#-----5)
    + [5.更新某个病例](#5------)
      - [请求参数](#-----6)
      - [返回结果](#-----6)
  * [考试相关](#----)
    + [1. 增加考题](#1-----)
      - [请求参数](#-----7)
      - [返回结果](#-----7)
    + [2. 删除考题](#2-----)
      - [请求参数](#-----8)
      - [返回结果](#-----8)
    + [3. 根据病种查询考题](#3---------)
      - [请求参数](#-----9)
      - [返回结果](#-----9)
    + [4. 根据关键词查询考题](#4----------)
      - [请求参数](#-----10)
      - [返回结果](#-----10)
    + [5. 根据id查询考题](#5---id----)
      - [请求参数](#-----11)
      - [返回结果](#-----11)
    + [6. 查询所有考题](#6-------)
      - [请求参数](#-----12)
      - [返回结果](#-----12)
    + [7. 更新考题](#7-----)
      - [请求参数](#-----13)
      - [返回结果](#-----13)
    + [8. 增加试卷](#8-----)
      - [请求参数](#-----14)
      - [返回结果](#-----14)
    + [9. 修改试卷](#9-----)
      - [请求参数](#-----15)
      - [返回结果](#-----15)
    + [10. 删除试卷](#10-----)
      - [请求参数](#-----16)
      - [返回结果](#-----16)
    + [11. 用户获取试卷内容](#11---------)
      - [请求参数](#-----17)
      - [返回结果](#-----17)
    + [12. 获取所有试卷列表](#12---------)
      - [请求参数](#-----18)
      - [返回结果](#-----18)
    + [13. 新增考试](#13-----)
      - [请求参数](#-----19)
      - [返回结果](#-----19)
    + [14. 获取可用考试](#14-------)
      - [请求参数](#-----20)
      - [返回结果](#-----20)
    + [15. 记录分数](#15-----)
      - [请求参数](#-----21)
      - [返回结果](#-----21)
  * [医院导览相关](#------)
    + [1. 请求所有科室信息](#1---------)
      - [请求参数](#-----22)
      - [返回结果](#-----22)
  * [角色扮演相关](#------)
    + [1. 请求角色](#1-----)
      - [请求参数](#-----23)
      - [返回结果](#-----23)
    + [2. 使用角色，请求流程列表](#2------------)
      - [请求参数](#-----24)
      - [返回结果](#-----24)
    + [2. 获取步骤](#2-----)
      - [请求参数](#-----25)
      - [返回结果](#-----25)
  * [角色扮演后台](#------)
    + [1. 获取所有流程](#1-------)
      - [请求参数](#-----26)
      - [返回结果](#-----26)
    + [2. 删除流程](#2-----)
      - [请求参数](#-----27)
      - [返回结果](#-----27)
    + [3. 添加流程](#3-----)
      - [请求参数](#-----28)
      - [返回结果](#-----28)
    + [4. 更新流程](#4-----)
      - [请求参数](#-----29)
      - [返回结果](#-----29)
    + [5. 更新步骤](#5-----)
      - [请求参数](#-----30)
      - [返回结果](#-----30)
- [附录](#--)
  * [A 响应码](#a----)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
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

| 名称     | 描述                                                         | 备注                 |
| :------- | :----------------------------------------------------------- | :------------------- |
| 公共参数 | 每个接口都包含的通用参数，以JSON格式存放在Header属性(HTTP请求头部) | 详见以下公共参数说明 |
| 私有参数 | 每个接口特有的参数，以JSON格式存放在Body属性                 | 详见每个接口定义     |

### 响应报文结构

#### 结构说明

所有接口响应均采用JSON格式，如无特殊说明，每次请求的返回值中，都包含下列字段：

| 参数名称 | 类型   | 出现要求 | 描述                                  |
| :------- | :----- | :------- | :------------------------------------ |
| code     | int    | R        | 响应码，代码定义请见“附录 响应吗说明” |
| msg      | string | R        | 响应描述                              |
| data     | object | R        | 详见每个接口定义                      |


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

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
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

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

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

### 病种病例相关

#### 1.查找全部病种
- **接口说明：** 管理员查找全部病种
- **接口地址：** /disease/findAll
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    }
}
```
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述                 |
| :------- | :----- | :------- | :------------------- |
| Code     | int    | R        | 响应码               |
| Msg      | string | R        | &nbsp;               |
| Data     | object | R        | 全部病种的树形结构图 |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[{
          "diseaseId": 0,
          "name": "传染病",
          "children": [{
              "diseaseId": 21,
              "name": "蛔虫病",
              "children": []
          }],
    }]
}
```
#### 1.查找全部病例
- **接口说明：** 管理员查找全部病例
- **接口地址：** /case/findAll
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| RequestParam    | &nbsp; | O        | 请求参数                              |
| &emsp;page      | int    | O        | 页数号，默认为0                       |
| &emsp;size      | int    | O        | 页面数据条数，默认为10                |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述               |
| :------- | :----- | :------- | :----------------- |
| Code     | int    | R        | 响应码             |
| Msg      | string | R        | &nbsp;             |
| Data     | object | R        | 全部病例的分页结果 |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[{
          "caseId": 1,
          "name": "脱毛症",
          "inspection": "甲状腺功能减退，肾上腺皮质功能亢进",
          "diagnosis": "刺激性脱毛症",
          "treatment": "①勤梳理，每天梳刷被毛，促进血液循环，增进皮肤健康。",
          "creatTime": xxx,
          "updateTime: xxx,       
    }]
}
```
#### 2.查找某个病例
- **接口说明：** 管理员查找某个病例
- **接口地址：** /case/findOne
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| RequestParam    | &nbsp; | R        | 请求参数                              |
| &emsp;caseId    | long   | R        | 病例Id                                |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述           |
| :------- | :----- | :------- | :------------- |
| Code     | int    | R        | 响应码         |
| Msg      | string | R        | &nbsp;         |
| Data     | object | R        | 某个病例的数据 |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":{
          "caseId": 1,
          "name": "脱毛症",
          "inspection": "甲状腺功能减退，肾上腺皮质功能亢进",
          "diagnosis": "刺激性脱毛症",
          "treatment": "①勤梳理，每天梳刷被毛，促进血液循环，增进皮肤健康。",
          "creatTime": xxx,
          "updateTime: xxx,       
    }
}
```
#### 3.删除某个病例
- **接口说明：** 管理员查找某个病例
- **接口地址：** /case/deleteOne
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| RequestParam    | &nbsp; | R        | 请求参数                              |
| &emsp;caseId    | long   | R        | 病例Id                                |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | 无     |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```
#### 4.添加某个病例
- **接口说明：** 管理员添加某个病例
- **接口地址：** /case/addOne
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 请求体，参见示例                      |
```json
{
    "name": "脱毛症",
    "inspection": "甲状腺功能减退，肾上腺皮质功能亢进",
    "diagnosis": "刺激性脱毛症",
    "treatment": "①勤梳理，每天梳刷被毛，促进血液循环，增进皮肤健康。"
}
```
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | 无     |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```
#### 5.更新某个病例
- **接口说明：** 管理员更新某个病例
- **接口地址：** /case/updateOne
##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 请求体，参见示例                      |
```json
{
    "caseId": 0,
    "name": "脱毛症",
    "inspection": "甲状腺功能减退，肾上腺皮质功能亢进",
    "diagnosis": "刺激性脱毛症",
    "treatment": "①勤梳理，每天梳刷被毛，促进血液循环，增进皮肤健康。"
}
```
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | 无     |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

### 考试相关

#### 1. 增加考题

- **接口说明：** 管理员增加考题
- **接口地址：** /question/addQuestion

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "admId": "int",
       	"diseaseId": "int",
      	"stem": "String",
      	"choice": "String(用'|'分隔)",
      	"answer": "String"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 2. 删除考题

- **接口说明：** 管理员删除考题
- **接口地址：** /question/deleteQuestion

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
       	"questionId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 3. 根据病种查询考题

- **接口说明：** 管理员根据病种查询考题
- **接口地址：** /question/findQuestionByDiseaseId

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"diseaseId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
      {
        "questionId": "int",
        "admId": "int",
        "admName": "String",
        "diseaseId": "int",
        "diseaseName": "String",
        "stem": "String",
        "choices": "List<String>",
        "answer": "String",
        "questionCreatedTime": "String",
        "questionUpdatedTime": "String"
      }
    ]
}
```

#### 4. 根据关键词查询考题 

- **接口说明：** 管理员根据关键词查询考题
- **接口地址：** /question/findQuestionByKeyword

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"keyword": "String"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
      {
        "questionId": "int",
        "admId": "int",
        "admName": "String",
        "diseaseId": "int",
        "diseaseName": "String",
        "stem": "String",
        "choices": "List<String>",
        "answer": "String",
        "questionCreatedTime": "String",
        "questionUpdatedTime": "String"
      }
    ]
}
```

#### 5. 根据id查询考题 

- **接口说明：** 管理员获取考题内容
- **接口地址：** /question/findQuestionById

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"questionId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": {
        "questionId": "int",
     		"admId": "int",
        "admName": "String",
      	"diseaseId": "int",
        "diseaseName": "String",
        "stem": "String",
        "choices": "List<String>",
        "answer": "String",
        "questionCreatedTime": "String",
        "questionUpdatedTime": "String"
    }
}
```

#### 6. 查询所有考题 

- **接口说明：** 管理员获取考题内容
- **接口地址：** /question/findAll

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body": null
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
      {
        "questionId": "int",
        "admId": "int",
        "admName": "String",
        "diseaseId": "int",
        "diseaseName": "String",
        "stem": "String",
        "choices": "List<String>",
        "answer": "String",
        "questionCreatedTime": "String",
        "questionUpdatedTime": "String"
    	}
    ]

```

#### 7. 更新考题 

- **接口说明：** 管理员更新考题内容
- **接口地址：** /question/updateQuestion

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"questionId": "int",
        "admId": "int",
       	"diseaseId": "int",
      	"stem": "String",
      	"choice": "String(用'|'分隔)",
      	"answer": "String"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 8. 增加试卷

- **接口说明：** 管理员增加试卷
- **接口地址：** /paper/addPaper

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"paperName": "String",
      	"admId": "int",
      	"duration": "int",
      	"questions": [
          {
            "questionId": "int",
            "score": "int"
          }
        ]
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 9. 修改试卷

- **接口说明：** 管理员修改试卷
- **接口地址：** /paper/updatePaper

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"paperId": "int",
      	"paperName": "String",
      	"admId": "int",
      	"duration": "int",
      	"questions": [
          {
            "questionId": "int",
            "score": "int"
          }
        ]
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 10. 删除试卷

- **接口说明：** 管理员删除试卷
- **接口地址：** /paper/deletePaper

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
	"paperId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 11. 用户获取试卷内容

- **接口说明：** 用户获取试卷内容
- **接口地址：** /paper/findPaperById

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
	"paperId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
        {
          "paperId": "int",
          "paperName": "String",
          "admName": "String",
          "duration": "int",
          "questions": [
            {
              "questionId": "int",
              "stem": "String",
              "choices": "List<String>",
              "answer": "String",
              "score": "int"
            }
          ]
      }
    ]
}
```

#### 12. 获取所有试卷列表

- **接口说明：** 管理员获取所有试卷列表
- **接口地址：** /paper/findAll

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body": null
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "请求成功",
    "data": [
        {
            "paperId": "int",
            "paperName": "String",
            "admId": "int",
            "admName": "String",
            "duration": "int",
            "paperCreatedTime": "2021-03-25 16:27",
            "paperUpdatedTime": "2021-03-25 16:27",
            "questions": null
        }
    ]
}
```

#### 13. 新增考试

- **接口说明：** 管理员新增考试
- **接口地址：** /exam/addExam

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"paperId": "int",
      	"examName": "String",
      	"creatorId": "int",
      	"startTime": "String"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 14. 获取可用考试

- **接口说明：** 用户获取可用考试
- **接口地址：** /exam/findAvailableExams

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body": {
        "usrId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
      {
        "examId": "int",
        "paperId": "int",
      	"examName": "String",
        "admId": "int",
      	"admName": "String",
      	"startTime": "String",
        "endTime": "String",
        "totalScore": "int",
        "questionNums": "int",
        "finished": "bool"
      }
    ]
}
```

#### 15. 记录分数

- **接口说明：** 考试完毕,系统记录用户分数
- **接口地址：** /exam/saveScore

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            | &nbsp; | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
      	"examId": "int",
      	"usrId": "int",
      	"score": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

### 医院导览相关

#### 1. 请求所有科室信息


- **接口说明：** 请求所有科室信息
- **接口地址：** /guide/getDepartments

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{}
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[
        {
            "id": "int",
            "name": "String",
            "message": "String",
            "roleName": "String",
            "picture": "String",
            "position": "[int, int, int, int]",
            "equipments": [
                {
                    "name": "String",
                    "message": "String",
                    "position": "[int, int]",
                    "picture": "String"
                }
            ],
            "medicine": [
                {
                    "name": "String",
                    "message": "String",
                    "picture": "String"
                }
            ] // 在药房中才会有 medicine，否则为空数组
        }
    ]
}
```

### 角色扮演相关

#### 1. 请求角色
- **接口说明：**请求角色列表
- **接口地址：** /simulation/getRoles

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{}
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
        {
            "id": "int",
            "name": "String",
            "picture": "String"
        }
    ]
}
```



#### 2. 使用角色，请求流程列表

- **接口说明：**  使用角色id，请求流程列表
- **接口地址：** /simulation/findProcessByDepartmentAndRole

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "roleId": "int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | &nbsp; |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": [
        {
            "id": "int",
            "name": "String"
        }
    ]
}
```

#### 2. 获取步骤

- **接口说明：**  使用流程 ID，请求步骤
- **接口地址：** /simulation/findStepsByProcessId

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "processId": "Int"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述                      |
| :------- | :----- | :------- | :------------------------ |
| Code     | int    | R        | 响应码                    |
| Msg      | string | R        | &nbsp;                    |
| Data     | object | R        | picture 和 video 字段可选 |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[
        {
            "name": "String",
            "message": "String",
            "picture": "String",
            "video": "String" 
        }
    ]
}
```

### 角色扮演后台

#### 1. 获取所有流程

- **接口说明：**获取所有流程的信息
- **接口地址：**/simulation/findAllProcess

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        |        |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[
        {
            "id": "Integer",
            "name": "String",
            "roleId": "Integer"
        }
    ]
}
```

#### 2. 删除流程

- **接口说明：**通过流程的 id 删除流程
- **接口地址：**/simulation/deleteProcessById

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "id": "Integer"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        |        |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 3. 添加流程

- **接口说明：**添加流程，和流程中所有的步骤，一起添加
- **接口地址：**/simulation/addProcessWithSteps

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "name": "String",
        "roleId": "Integer",
        "steps": [
            {
                "name": "String",
                "message": "String",
                "picture": "String",
                "video": "String",
            }
        ]
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        |        |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 4. 更新流程

- **接口说明：**更新流程名、流程所属角色
- **接口地址：**/simulation/updateProcess

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "id": "Integer",
        "name": "String",
        "roleId": "Integer"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        |        |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data": null
}
```

#### 5. 更新步骤

- **接口说明：**更新步骤的内容
- **接口地址：**/simulation/updateStep

##### 请求参数

| 参数名称        | 类型   | 出现要求 | 描述                                  |
| :-------------- | :----- | :------- | :------------------------------------ |
| Header          | &nbsp; | R        | 请求报文头                            |
| &emsp;token     | string | R        | 用户登录后token，没有登录则为空字符串 |
| &emsp;version   | string | R        | 接口版本号                            |
| &emsp;timestamp | long   | R        | 当前UNIX时间戳                        |
| Body            |        | R        | 见示例                                |

请求示例：

```json
{
    "header":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "version":"1.0",
        "timestamp":1502870664
    },
    "body":{
        "id": "Integer",
        "name": "String",
        "message": "String",
        "picture": "String",
        "video": "String"
    }
}
```

##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述                      |
| :------- | :----- | :------- | :------------------------ |
| Code     | int    | R        | 响应码                    |
| Msg      | string | R        | &nbsp;                    |
| Data     | object | R        | picture 和 video 字段可选 |

返回示例：

```json
{
    "code": 200,
    "msg": "success",
    "data":[
        {
            "id": "Integer",
            "name": "String",
            "roleId": "Integer"
        }
    ]
}
```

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