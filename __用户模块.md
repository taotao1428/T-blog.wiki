# 用户模块
## 数据表的设计
### 1. 用户user
1. id
2. slug
3. nickname
4. email
5. emailConfirmed
6. preferredNoteType
7. acceptStrangerMessage
8. emailNotify:
9. avatorId
10. followingCount
11. followerCount
12. notesCount
13. likesCount
14. wordCount
15. gender
16. intro
17. homepage： 个人网站主页
18. createdAt：账户创建时间

### 2. 黑名单blacklist
1. userId
2. blackUserId：被加入黑名单用户的id

### 3. 头像数据avatar（包括用户头像与专题头像）
1. uuid
2. name 文件原名
3. savename 保存的名字
4. savepath 保存的路径


## 相关接口

### 1. 注册
```text
api: /users/register 
method: post
```
##### 参数
```js
{
    email：XXXXX.XX.com, 
    nickname: XXX, 
    password: XXXXX,
    token: 1234 // 验证码type=register
}
```
##### 说明
用户注册之后往邮箱里发送一个验证邮件，邮件里面有激活链接，用户访问之后账号才激活，否者与没有登录时一样的。

### 2. 登录
在表单中注入验证码填写
```text
api: /users/login
method: post
```
##### 参数
```js
{
    email: xxxx.xxx.com, 
    password: xxxx,
    token: XXXX // 验证码type=login
}
```

### 3. 重置密码
```text
api: /users/password/email_reset
method: post
```
##### 参数
```js
{
    email: xxxx.xxx.com, 
    password: xxxx,
    emailToken: XXXX // 邮箱验证码
}
```

### 4. 获得用户基础设置信息
##### 请求

```text
api: /settings/basic
method: get
```
##### 成功返回

```js
{
    data: {
        avatar: "http://img", // 头像链接
        nickname: "涛涛", // 昵称
        email: "12343@qq.com", // 邮箱
        emailConfirmed: false, // 邮箱验证
        preferredNoteType: 0, // 喜欢的编辑器类型，0：富文本，1：markdown
        acceptStrangerMessage: true, // 接收谁的信息，true：所有人，false：我关注的人，我发过信息的人
        emailNotify: 0 // 邮箱通知，0：所有动态，1：每天未读汇总，2，不接受
    }
}
```

### 5. 上传新头像
新的头像分为3个尺寸
1. 原始尺寸
2. 240*240
3. 120*120

把以前的头像删除

##### 请求
```text
api: /settings/avatar
method: post
```
##### 参数
使用multipart/form-data发送，文件字段为：avatar

##### 成功返回

```js
{
    data: {
        avatar: "http://new/img" // 新头像的链接
    }
}
```

### 6. 修改设置
##### 请求
```text
api: /settings
method: put
```
##### 参数
仅提交需要修改的数据
```js
{
    nickname: "新昵称", // 用户新昵称，非必须
    preferredNoteType: 1, // 默认编辑器，非必须
    emailNotify: 1, // 提醒邮箱通知，非必须
    acceptStrangerMessage: true, // 接收谁的消息， 非必须
    gender: 2, // 新的性别
    intro: "新的个人介绍", // 新的个人介绍
    homepage: "", // 新的个人网站首页
}
```

### 7. 获取用户个人资料
##### 请求

```text
api: /settings/profile
method: get
```
##### 成功返回

```js
{
    data: {
        gender: 0,  // 性别 0：男，1：女，2：保密
        intro: "个人介绍", // 个人简介
        homepage: "http://my.site" // 个人网站主页
    }
}
```

### 8. 获取黑名单
##### 请求

```text
api: /settings/blacklist
method: get
```
##### 成功返回

```js
{
    data: [
        {
            id: 324324, // 用户id
            slug: "sdf34234" // 用户的别名
            nickname: "问天", // 用户的昵称
        }
    ]
}
```

### 9. 从黑名单中删除
##### 请求

```text
api: /settings/blacklist/{userId}
method: delete
```

### 10. 添加到黑名单
##### 请求
```text
api: /settings/blacklist
method: post
```
##### 参数

```js
{
    userId: 234324 // 用户的id
}
```

