# 笔记模块
## 数据表设计
### 1. 笔记本表notebook
1. id
2. slug
3. name
4. seq
5. userId
6. deleted 是否被删除
7. deletedAt 删除时间

### 2. 笔记note
1. id
2. slug
3. notebookId
4. seq
5. noteType
6. title
7. content
8. userId
9. updatedAt
10. createdAt
11. deleted
12. deletedAt
13. shared 是否已经发布
14. sharedLogId 发布的版本号
15. sharedTitle 发布的标题
16. sharedContent 发布的内容，如果是markdown这里放编译后文本
17. coverId 文章封面id
18. wordCount sharedContent的字数统计
19. viewsCount
20. commentsCount
21. likesCount
22. sharedAt 第一次分享时间


### 3. 笔记历史表noteLog
1. uuid
2. noteLogType
3. title
4. content
5. noteId
6. updateAt 保存时间

## 相关接口

## 笔记本相关
### 1. 获得所有的笔记本（notebooks）
##### 请求
```text
api: /author/notebooks 需要登录
method: get
```
##### 成功返回

```js
{
    data: [
        {
            id: 10, // 笔记本的数据库id
            name: '笔记', // 笔记本的名称
            seq: 0, // 排序，数值越小，排在越前面
        },
        {
            id: 11,
            name: '随笔',
            seq: 1,
        }
    ]
}
```

### 2. 添加新笔记本
保证新笔记本的排序第一
##### 请求

```text
api: /author/notebooks
method: post
```
##### 参数

```js
{
    name: "名称" // 笔记本的名称
}
```
##### 成功返回

```js
{
    data: {
        id: 234,  //新笔记本的id
        name: "名称", // 名称
        seq: 0 // 排序
    }
}
```

### 3. 修改笔记本的名称
##### 请求

```text
api: /author/notebooks/{notebookId}
method: put
```
##### 参数

```
{
    name: "新名称" // 新的名称
}
```

### 4. 笔记本删除（软删除）
笔记本删除后，它里面的笔记全部放到回收站。
> 笔记本是软删除，因为后面笔记回收需要
##### 请求

```text
api: /author/notebooks/{notebookId}/soft_destroy
method: post
```

### 5. 调整笔记本排序
##### 请求

```text
api: /author/notebooks/sequence
method: put
```
##### 参数
数组中id的顺序就是笔记本的顺序
```js
{
    sequence:[
        123434, // 笔记本的id
        3243243,
        23434,
        234565,
        35435
    ]
}
```


## 笔记相关
### 1. 获得笔记本下的所有笔记（notes）
##### 请求
```text
api: /author/notebooks/{notebookId}/notes 需要登录
method: get
```
##### 成功返回

```js
{
    data: [
        {
            id: 23434, // 笔记的id
            slug: "12sdf3434", // 笔记的别名，用于添加在链接上面
            shared: false, // 是否已经发布
            notebookId: 10, // 所在笔记本的id
            seq: 0, // 在笔记本中的排序，数值越小，排在越前面
            noteType: 2, // 笔记的类型，1为普通富文本，2为markdown
            title: "javascript解析器", // 笔记标题
            updatedAt: 12343434 // 笔记的最后更新时间
        },
        ...
    ]
}
```
### 2. 获得笔记的内容
##### 请求

```text
api: /author/notes/{noteId}/content 需要登录
method: get
```
##### 成功返回
```js
{
    data: {
        content: "lksdfjl啊哈就" // 文章的内容
    }
}
```

### 3. 保存笔记
##### 请求

```text
api: /author/notes/{noteId} 需要登录
method: put
```
##### 参数

```js
{
    title: "新标题", // 新标题
    content: "新内容" // 新内容
}
```

### 4. 新建笔记
在写入数据库时，让新笔记排在第一位
##### 请求
```text
api: /author/notes 需要登录
method: post
```
##### 参数

```js
{
    title: "2018-09-04", // 笔记的标题
    notebookId: 34 // 笔记所在笔记本id
}
```
##### 成功返回

```js
{
    data: {
        id: 23434, // 笔记的id
        slug: "12sdf3434", // 笔记的别名，用于添加在链接上面
        shared: false, // 是否已经发布
        notebookId: 34, // 所在笔记本的id
        seq: 0, // 在笔记本中的排序，数值越小，排在越前面
        noteType: 2, // 笔记的类型，1为普通富文本，2为markdown
        title: "2018-09-04", // 笔记标题
        updatedAt: 12343434 // 笔记的最后更新时间
    }
}
```

### 5. 调整排序
##### 请求

```text
api: /author/notes/sequence
method: put
```
##### 参数
数组中id的顺序就是笔记的顺序
```js
{
    sequence:[
        123434, // 笔记的id
        3243243,
        23434,
        234565,
        35435
    ]
}
```

### 6. 删除笔记（软删除，可在回收站回收）
##### 请求
```text
api: /author/notes/{noteId}/soft_destroy
method: post
```

### 7. 发布笔记
也就是分享出去
##### 请求
```text
api: /author/notes/{noteId}/publicize
method: post
```

### 8. 移动笔记到另一个笔记本
##### 请求

```text
api: /author/notes/{noteId}/move
method: post
```
##### 参数

```js
{
    notebookId: 23434 // 新笔记本的id
}
```

### 9. 获得笔记的历史版本
##### 请求

```text
api: /author/notes/{noteId}/note_logs
method: get
```
##### 成功返回

```js
{
    data: [
        {
            id: "jksdfjfj-34343", // 历史版本的id
            noteLogType: 1, // 保存类型，1：自动保存，2：发表文章时保存，3：版本恢复时保存，4：发布更新时保存
            noteType: 1, // 笔记类型,1：富文本，2：markdown
            updatedAt: 23423432 //保存时间
        },
        ...
    ]
}
```

### 10. 获得历史版本的详细信息
##### 请求
```text
api: /author/notes/{noteId}/note_logs/{logId}
method: get
```
##### 成功返回

```js
{
    data: {
        id: "23432434asdf", // 历史版本的id
        title: "标题", // 历史版本的标题
        content: "内容" // 历史版本的内容
    }
}
```

### 11. 将笔记恢复到历史版本
##### 请求

```text
api: /author/notes/{noteId}/restore
method: post
```
##### 参数
```js
{
    logId: "234324-sdaf" // 历史版本id
}
```

### 12. 将发布的文章重新设为私密
不分享
##### 请求

```text
api: /author/notes/{noteId}/privatize
method: post
```


## 回收站相关


### 1. 获得回收站笔记列表
##### 请求
```text
api: /author/recycle/notes
method: get
```
##### 成功返回

```js
{
    data: [
        {
            id: 23434, // 笔记id
            notebookId: 324, // 笔记所在笔记本id
            title: "笔记标题", // 笔记标题
            noteType: 2, // 笔记类型
            deletedAt: 1234234 //笔记删除时间
        },
        ...
    ]
}
```

### 2. 从回收站回收笔记
##### 请求

```text
api: /author/recycle/notes/{noteId}/restore
method: post
```

### 3. 彻底删除笔记
##### 请求
```text
api: /author/recycle/notes/{noteId}
method: delete
```