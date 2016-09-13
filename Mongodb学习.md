**#第一章**

1、Mongodb的安装：http://www.runoob.com/mongodb/mongodb-window-install.html

2、mongoose 是一个操作mongodb 数据库的js 控件（插件），里面有很多API可以操作数据库！下面是一些别人写的一些文章以及一些网站：

（1）mongoose 文档 http://mongoosejs.com/docs/guide.html

（2）别人的学习笔记 http://blog.csdn.net/sinat_25127047/article/details/50560167

**#第二章**

1、MongoDB的逻辑结构是一种层次结构，主要由：文档(document)、集合(collection)、数据库(database)这三部分组成的。
 
2、文档(document)：由键/值对构成，像{a:1}；{s:”abc”}等，它是MongoDB核心单元，MongoDB的文档（document），相当于关系数据库中的一行记录。 

3、集合（Collection）：多个文档组成一个集合（collection），相当于关系数据库的表。 

4、数据库（database）：多个集合（collection），逻辑上组织在一起，就是数据库（database）。

5、一个MongoDB实例支持多个数据库（database）。

MongoDB基础

Schema ： 一种以文件形式存储的数据库模型骨架，不具备数据库的操作能力

Model ： 由Schema发布生成的模型，具有抽象属性和行为的数据库操作对

Entity ： 由Model创建的实体，他的操作也会影响数据库

Schema 

Schema —— 一种以文件形式存储的数据库模型骨架，无法直接通往数据库端，也就是说它不具备对数据库的操作能力，仅仅只是数据库模型在程序片段中的一种表现，可以说是数据属性模型(传统意义的表结构)，又或着是“集合”的模型骨架。 

定义

`var mongoose = require("mongoose")`

`var TestSchema = new mongoose.Schema({`

    `name : {type:String},`

    `age : {type:Number,default:0},`

    `time : {type:Date,default:Date.now},`

    `emial : {type:String,default:''}`

`});`
