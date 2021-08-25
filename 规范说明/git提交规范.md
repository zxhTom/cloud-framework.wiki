# 基本格式



```tex
<type>(<scope>): <subject>
// 空一行
<body>
// 空一行
<footer>
```



# 解释



- 上面给我们git message约定了一种格式。我们需要根据我们每次提交不同的需求来进行书写，这样当我们在review我们代码的时候就会清晰明了了。
- 上面的格式一共分为5行说明。
- 第一行我们称之为header,第二行和第四行是空行。第三行第五行使我们的说明。这里并不是说我们信息只能是一行，这里只是方便说明而已

```tex
fix($controller): 新增用户查询功能

查询用户时隐藏密码等关键信息

BREAKING CHANGE：查询用户与原分片查询用户功能无法兼容

参考以下示例
上一个版本：
userClient.selectUser
本次版本
userClient.selectUserHiddenPassword
请使用到selectUser地方进行及时更换，后续版本该方法可能被废弃
```

- 在上面的message中footer部分就很多行说明。

## type

| 类型     | 描述                                         |
| -------- | -------------------------------------------- |
| feat     | 新功能                                       |
| fix      | 修复bug                                      |
| docs     | 文档                                         |
| style    | 不影响整体功能使用前提修改样式               |
| refactor | 重构(既没有feat也没有fix,纯粹优化使用此类型) |
| test     | 增加测试                                     |
| chore    | 构建构成或辅助工具的变动                     |

## scope

- 用于说明此版本代码影响的范围，在Spring中三层架构中对关键层我们通过$开头说明

## subject

- 对我们本次提交进行简短的描述

> - 以动词开头，使用第一人称现在时，比如`change`，而不是`changed`或`changes`
>
> - 第一个字母小写
>
> - 结尾不加句号（`.`）
>
>   

## body

Body 部分是对本次 commit 的详细描述，可以分成多行。下面是一个范例。

```tex
本次对系统用户、角色等相关模块进行性能优化
除此以外我们还对用户和角色进行解耦操作
用户和角色进行轻关联。
```

## Footer

- footer目前只兼容两种说明`BREAKING CHANGE`、`Closes `。前者是说明不兼容情况及迁移说明，后者是针对github上Issue的关闭

### BREAKING CHANGE

如果当前代码与上一个版本不兼容，则 Footer 部分以`BREAKING CHANGE`开头，后面是对变动的描述、以及变动理由和迁移方法。

```tex
BREAKING CHANGE：查询用户与原分片查询用户功能无法兼容

参考以下示例
上一个版本：
userClient.selectUser
本次版本
userClient.selectUserHiddenPassword
请使用到selectUser地方进行及时更换，后续版本该方法可能被废弃
```



### Closes

```tex
Closes #1, #2, #9
```

# Revert



- 这是一种特殊情况。当我们需要回退我们的代码的时候我们需要revert后面加上回退的commit的当时提交的头部信息

```tex
revert:fix($controller): 新增用户查询功能
```

