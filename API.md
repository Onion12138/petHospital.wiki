# 接口文档 v1.0

[TOC]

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
       "user": {
            "id": 1,
            "status": 1,
            "password": "e909944090f27e35beb0e966956dfe2e",
            "userMail": "leodpen@gmail.com",
            "stuId": "10175101126",
            "nickName": "LEO D PEN",
            "avatar": "https://lh3.googleusercontent.com/a-/AOh14GiXVArNJZA_0nl5O5KhejZZxYEA_nJCNRECjsB0=s96-c",
            "location": "zh-CN",
            "gender": "未知"
           },
        "socialUsrId": "1",
        "token": "wygqljcvhbw"
    }
}
```

## 接口定义

### 登录注册相关

#### 登录

- **接口说明：** 用户登录
- **接口地址：** /oauth/login/normal || /oauth/login/{type}【比如/oauth/login/google】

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
        "stuId": "10175101126", // 11位
        "pwd": "xxxxxxxx", // 8位到50位
        "socialUsrId": "1" // 默认没有，不需要传；如果有，说明是先三方再登录的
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

+ 如果是直接学号密码登录，则返回如下，登录成功
```json
{
    "code": 200,
    "msg": "success",
    "data":{
        "token":"CA64A439E7C344B0BA7F5C825E17C7AB",
        "socialUsrId":null,
        "token":"xxxxxxxxxx" // 以后的请求头需要带上
    }
}
```

+ 如果是三方登录，且已经和用户绑定，则返回如下，登录成功
```json
{
    "code":200,
    "msg":"调用成功",
    "data":{
       "user": {
            "id": 1,
            "status": 1,
            "password": "e909944090f27e35beb0e966956dfe2e",
            "userMail": "leodpen@gmail.com",
            "stuId": "10175101126",
            "nickName": "LEO D PEN",
            "avatar": "https://lh3.googleusercontent.com/a-/AOh14GiXVArNJZA_0nl5O5KhejZZxYEA_nJCNRECjsB0=s96-c",
            "location": "zh-CN",
            "gender": "未知"
           },
        "socialUsrId": null,
        "token": "wygqljcvhbw"
    }
}
```

+ 如果是三方登录，且没有和用户绑定，则返回如下；此时需要条跳转注册，以绑定三方账号;
```json
{
    "code":200,
    "msg":"调用成功",
    "data":{
       "user": null,
        "socialUsrId":"1",
        "token": null // 接下来是跳转注册
    }
}
```


#### 注册

##### 注册【无论是三方or普通都会走到这里】

/oauth/register/all

+ 请求：
```json
{
    "stuId": "10175101126", // 11位
    "pwd": "xxxxxxxx", // 8位到50位，前端应该做一次重复输入校验
    "socialUsrId": "1" // 默认没有，不需要传；如果有，说明是先三方再登录的，则是绑定该用户与三方用户
}
```

+ 返回
```json
{
    "code":200,
    "msg":"调用成功",
    "data": true // 接下来是跳转到登录页面
}
```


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

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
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
| RequestParam | &nbsp;   | O        | 请求参数                        |
| &emsp;page | int   | O        |   页数号，默认为0                    |
| &emsp;size | int   | O        |   页面数据条数，默认为10              |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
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
| RequestParam | &nbsp;   | R        | 请求参数                        |
| &emsp;caseId | long   | R        |   病例Id                   |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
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
| RequestParam | &nbsp;   | R        | 请求参数                        |
| &emsp;caseId | long   | R        |   病例Id                   |
##### 返回结果

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
| Data     | object | R        | 无 |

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
| Body | &nbsp;   | R       | 请求体，参见示例                       |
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
| Data     | object | R        | 无 |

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
| Body | &nbsp;   | R        | 请求体，参见示例                       |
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
| Data     | object | R        | 无 |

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
      	"option": "String(用'|'分隔)",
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
    "data":{}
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
    "data":{}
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
        "admName": "String",
        "diseaseName": "String",
        "stem": "String",
        "options": "List<String>",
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
        "admName": "String",
        "diseaseName": "String",
        "stem": "String",
        "options": "List<String>",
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
        "admName": "String",
        "diseaseName": "String",
        "stem": "String",
        "options": "List<String>",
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
    "body":{
      	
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
        "admName": "String",
        "diseaseName": "String",
        "stem": "String",
        "options": "List<String>",
        "answer": "String",
        "questionCreatedTime": "String",
        "questionUpdatedTime": "String"
    	}
    ]
}
```

#### 7. 增加试卷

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
    "data": {}
}
```

#### 8. 修改试卷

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
    "data": {}
}
```

#### 9. 删除试卷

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
    "data": {}
}
```

#### 10. 获取试卷

- **接口说明：** 获取试卷内容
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
              "options": "List<String>",
              "answer": "String",
              "score": "int"
            }
          ]
      }
    ]
}
```

#### 11. 新增考试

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
    "data": {}
}
```

#### 12. 获取可用考试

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
    "body": {}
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
      	"admName": "String",
      	"startTime": "String",
        "endTime": "String"
      }
    ]
}
```

#### 13. 记录分数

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
    "data": {}
}
```

### 医院导览相关

#### 1. 请求所有科室信息


- **接口说明：** 请求所有科室信息
- **接口地址：** /usr/getDepartments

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
            ]
        }
    ]
}
```

### 角色扮演相关

#### 1. 使用科室+角色，请求流程列表

- **接口说明：**  使用科室+角色，请求流程列表
- **接口地址：** /usr/findProcessByDepartmentAndRole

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
        "roleId": "int",
        "departmentId": "int"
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
- **接口地址：** /usr/findStepsByProcessId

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

| 参数名称 | 类型   | 出现要求 | 描述   |
| :------- | :----- | :------- | :----- |
| Code     | int    | R        | 响应码 |
| Msg      | string | R        | &nbsp; |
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

## 附录

### A 响应码

| 响应码 | 说明                         |
| ------ | :--------------------------- |
| 200    | 处理成功                     |
| 301    | 解析报文错误                 |
| 302    | 无效调用凭证【比如没有登录】 |
| 303    | 参数不正确                   |
| 500    | 系统内部错误                 |
| 999    | 处理失败                       |
