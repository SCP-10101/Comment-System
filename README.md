# 评论系统（C 语言版）

基于 C 语言的简易评论系统，使用**多叉树**数据结构实现评论的嵌套显示、添加回复、查找评论、级联删除、点赞和统计等功能。

## 功能说明

- 评论管理
  - 添加主评论、对任意评论添加回复（动态数组存储子节点）
  - 以树形结构显示所有评论及回复关系（前序遍历）
  - 删除评论及其所有子评论（级联删除，后序遍历释放）
  - 深度限制：最大嵌套深度 3 层
- 查询功能
  - 按 ID 查找评论（深度优先搜索）
  - 按作者查找评论
- 统计功能
  - 统计主评论数量、评论总数、平均回复数、评论树最大深度
- 辅助功能
  - 给评论点赞
- 内存管理
  - 动态扩展子节点数组（realloc）
  - 退出程序时释放全部内存

## 文件结构

```
comments/
└── comment_system.c   # 主程序源码（包含全部数据结构与功能实现）
```

## 编译与运行

在 `comments` 目录下打开终端，执行：

```bash
gcc comment_system.c -o comment_system
./comment_system
```

Windows 下若控制台中文乱码，可执行：

```bash
gcc comment_system.c -o comment_system.exe -fexec-charset=GBK
./comment_system.exe
```

## 菜单说明

```
========== 评论系统 ==========
1. 添加主评论
2. 添加回复
3. 显示所有评论
4. 查找评论
5. 删除评论
6. 点赞评论
7. 统计信息
0. 退出程序
================================
```

查找子菜单：

```
========== 查找评论 ==========
1. 根据ID查找
2. 根据作者查找
0. 返回主菜单
================================
```

## 代码结构参考

```
comment_system.c
├── 头文件和宏定义
├── 数据结构定义
│   ├── CommentNode（多叉树节点）
│   └── CommentSystem（评论系统）
├── 树的基本操作
│   ├── createCommentNode
│   ├── addReply
│   ├── initCommentSystem
│   └── addRootComment
├── 树的遍历
│   ├── displayComment（前序遍历）
│   ├── postOrderTraverse（后序遍历）
│   └── displayAllComments
├── 查找操作
│   ├── findCommentById
│   ├── findCommentInSystem
│   └── findCommentsByAuthor
├── 删除操作
│   ├── removeFromParent
│   ├── deleteComment
│   └── deleteCommentFromSystem
├── 统计和辅助功能
│   ├── countAllComments
│   ├── countTotalComments
│   ├── getTreeDepth
│   ├── likeComment
│   └── inputCommentInfo
├── 菜单系统
│   ├── showMainMenu
│   ├── showSearchMenu
│   └── readChoice
└── main 函数
```
