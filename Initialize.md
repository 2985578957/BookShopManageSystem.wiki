Welcome to the BookShopManageSystem wiki!

### 使用前请自行建数据库
##### 建表语句及测试数据如下


```
/*
Navicat SQL Server Data Transfer

Source Server         : SQL Server-localhost
Source Server Version : 140000
Source Host           : localhost:1433
Source Database       : BookShop
Source Schema         : dbo

Target Server Type    : SQL Server
Target Server Version : 140000
File Encoding         : 65001

Date: 2018-06-22 00:08:27
*/


-- ----------------------------
-- Table structure for AdminList
-- ----------------------------
DROP TABLE [dbo].[AdminList]
GO
CREATE TABLE [dbo].[AdminList] (
[用户名] varchar(50) NOT NULL ,
[密码] nvarchar(50) NOT NULL ,
[权限] nvarchar(10) NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of AdminList
-- ----------------------------
INSERT INTO [dbo].[AdminList] ([用户名], [密码], [权限], [备注]) VALUES (N'admin', N'fRPzmIxJuVZmqh8CgcYfllciPb4=', N'管理员', null)
GO
GO
INSERT INTO [dbo].[AdminList] ([用户名], [密码], [权限], [备注]) VALUES (N'importer', N'fRPzmIxJuVZmqh8CgcYfllciPb4=', N'进货员', null)
GO
GO
INSERT INTO [dbo].[AdminList] ([用户名], [密码], [权限], [备注]) VALUES (N'seller', N'fRPzmIxJuVZmqh8CgcYfllciPb4=', N'销售员', null)
GO
GO
INSERT INTO [dbo].[AdminList] ([用户名], [密码], [权限], [备注]) VALUES (N'Test', N'fRPzmIxJuVZmqh8CgcYfllciPb4=', N'管理员', null)
GO
GO

-- ----------------------------
-- Table structure for Book
-- ----------------------------
DROP TABLE [dbo].[Book]
GO
CREATE TABLE [dbo].[Book] (
[图书号] nvarchar(24) NOT NULL ,
[存货] int NOT NULL ,
[标价] float(53) NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of Book
-- ----------------------------
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-04-018921-6', N'96', N'39', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-04-018922-3', N'37', N'59.2', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-04-039662-1', N'32', N'39.3', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-04-039663-8', N'56', N'47.6', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-111-21382-6', N'34', N'108', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-111-25583-3', N'26', N'52', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-111-42190-0', N'77', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-111-49937-4', N'52', N'69', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-111-59005-7', N'14', N'99', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-14554-3', N'16', N'99', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-32010-0', N'43', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-33921-8', N'34', N'59', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-37959-7', N'49', N'108', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-41477-9', N'29', N'99', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-41629-2', N'72', N'59', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-43161-5', N'22', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-115-43179-0', N'33', N'45', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-121-23856-7', N'94', N'36', null)
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-121-28809-8', N'64', N'35', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-121-31298-4', N'30', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-121-33571-6', N'42', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-302-29315-6', N'21', N'69.8', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-302-34030-0', N'4', N'39.5', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-302-34864-1', N'29', N'39.5', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-302-44702-3', N'25', N'98', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-302-46848-6', N'38', N'59', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-5083-4498-0', N'21', N'79', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-5083-8698-0', N'27', N'58', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-5123-9396-7', N'184', N'39', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-5192-2363-2', N'195', N'29.8', N'')
GO
GO
INSERT INTO [dbo].[Book] ([图书号], [存货], [标价], [备注]) VALUES (N'978-7-88765-984-2', N'106', N'29.8', N'')
GO
GO

-- ----------------------------
-- Table structure for BookInfo
-- ----------------------------
DROP TABLE [dbo].[BookInfo]
GO
CREATE TABLE [dbo].[BookInfo] (
[图书号] nvarchar(24) NOT NULL ,
[书名] varchar(50) NOT NULL ,
[作者] varchar(50) NOT NULL ,
[出版社] varchar(50) NOT NULL ,
[图书分类] varchar(50) NOT NULL ,
[价格] float(53) NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of BookInfo
-- ----------------------------
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-04-018921-6', N'数字电子技术基础简明教程（第三版）', N'余孟尝', N'高等教育出版社', N'电子信息', N'41.7', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-04-018922-3', N'模拟电子技术基础（第四版）', N'童诗白、华成英', N'高等教育出版社', N'电子信息', N'59.2', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-04-039662-1', N'高等数学（第七版）（下）', N'同济大学数学系', N'高等教育出版社', N'数学', N'39.3', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-04-039663-8', N'高等数学（第七版）（上）', N'同济大学数学系', N'高等教育出版社', N'数学', N'47.6', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-111-21382-6', N'Java编程思想', N'Bruce Eckel', N'机械工业出版社', N'计算机', N'108', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-111-25583-3', N'Effective Java中文版第2版', N'Joshua Bloch', N'机械工业出版社', N'计算机', N'52', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-111-42190-0', N'深入理解Java虚拟机——JVM高级特性与最佳实践', N'周志明', N'机械工业出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-111-49937-4', N'系统分析与设计——敏捷迭代方法', N'约翰W.萨茨辛格、罗伯特B.杰克逊、史蒂芬D.伯德', N'机械工业出版社', N'计算机', N'69', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-111-59005-7', N'深度学习之TensorFlow——入门、原理与进阶实战', N'李金洪', N'机械工业出版社', N'计算机', N'99', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-14554-3', N'C++ Primer中文版', N'Stanley B.Lippman、Josee Lajoie、Barbara E.Moo', N'人民邮电出版社', N'计算机', N'99', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-32010-0', N'挑战程序设计竞赛（第二版', N'秋叶拓哉、岩田阳一、北川宜捻', N'人民邮电出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-33921-8', N'Linux Shell脚本攻略（第二版）', N'Shantanu Tushar、Sarath Lakshman', N'人民邮电出版社', N'计算机', N'59', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-37959-7', N'Python Cookbook中文版', N'David Beazley、Brian K.Jones', N'人民邮电出版社', N'计算机', N'108', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-41477-9', N'Python核心编程（第3版）', N'Wesley Chum', N'人民邮电出版社', N'计算机', N'99', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-41629-2', N'Python网络数据采集', N'Ryan Mitchell', N'人民邮电出版社', N'计算机', N'59', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-43161-5', N'挑战程序设计竞赛2——算法和数据结构', N'渡部有隆', N'人民邮电出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-115-43179-0', N'用Python写网络爬虫', N'Richard Lawson', N'人民邮电出版社', N'计算机', N'45', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-121-23856-7', N'数据库基础教程（SQL Server平台）（第2版）', N'顾韵华、李含光', N'电子工业出版社', N'计算机', N'45', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-121-28809-8', N'电子技术实验与设计教程（第2版）', N'刘建成、冒晓莉', N'电子工业出版社', N'电子信息', N'35', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-121-31298-4', N'深度学习原理与TensorFlow实践', N'喻严、莫瑜', N'电子工业出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-121-33571-6', N'21个项目玩转深度学习——基于TensorFlow的实践详解', N'何之源', N'电子工业出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-302-29315-6', N'Android从入门到精通', N'明日科技', N'清华大学出版社', N'计算机', N'69.8', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-302-34030-0', N'Java 7实用教程', N'刘文杰、郑玉、刘志昊', N'清华大学出版社', N'计算机', N'39.5', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-302-34864-1', N'算法设计与分析（第3版）', N'王晓东', N'清华大学出版社', N'计算机', N'39.5', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-302-44702-3', N'MySQL 5.7从入门到精通（视频教学版）', N'刘增杰', N'清华大学出版社', N'计算机', N'98', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-302-46848-6', N'计算机网络（第4版）', N'吴功宜、吴英', N'清华大学出版社', N'计算机', N'59', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-5083-4498-0', N'Head First Java（中文版）——第二版——涵盖Java5.0', N'Kathy Sierra、Bert Bates', N'中国电力出版社', N'计算机', N'79', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-5083-8698-0', N'Tomcat权威指南', N'Jason Brittain、Ian F.Darwin', N'中国电力出版社', N'计算机', N'58', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-5123-9396-7', N'轻量级Django', N'Julia Elman、Mark Lavin', N'中国电力出版社', N'计算机', N'39', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-5192-2363-2', N'英语六级翻译200篇', N'潘晓燕', N'兴界图书出版公司', N'英语', N'29.8', N'')
GO
GO
INSERT INTO [dbo].[BookInfo] ([图书号], [书名], [作者], [出版社], [图书分类], [价格], [备注]) VALUES (N'978-7-88765-984-2', N'大学英语6级写作范文100篇', N'钦寅', N'兴图音像电子出版社', N'英语', N'29.8', N'')
GO
GO

-- ----------------------------
-- Table structure for SellList
-- ----------------------------
DROP TABLE [dbo].[SellList]
GO
CREATE TABLE [dbo].[SellList] (
[交易人编号] bigint NOT NULL ,
[图书号] nvarchar(24) NOT NULL ,
[交易时间] datetime NOT NULL ,
[数量] int NOT NULL ,
[收款金额] float(53) NOT NULL ,
[交易方式] varchar(50) NOT NULL ,
[交易号] nvarchar(24) NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of SellList
-- ----------------------------
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-04-018921-6', N'2018-05-31 14:41:35.000', N'2', N'78', N'支付宝', N'XzayQPRjORsO0QxEXEpZOQ==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-04-018921-6', N'2018-06-18 18:00:34.000', N'2', N'78', N'支付宝', N'OHlsbXhSUU3VKO12/ZZPcA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-111-42190-0', N'2018-06-08 18:00:34.000', N'3', N'78', N'支付宝', N'SkVM/hHHt7V47RAK6f/3+w==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-115-41629-2', N'2018-05-08 18:00:34.000', N'1', N'59', N'支付宝', N'ns6s/k2NSIR9hjnFxz3qjw==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-121-23856-7', N'2018-05-31 15:07:45.000', N'1', N'36', N'支付宝', N'IxFrnC00wDhwiR1eOAlYvA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-121-31298-4', N'2018-05-30 18:00:34.000', N'1', N'79', N'支付宝', N'NI3RwybP9JJm+3x1hWINRg==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-5123-9396-7', N'2018-05-30 18:00:34.000', N'36', N'1404', N'支付宝', N'MJS5Vc6akPHv94vPiUlrbA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-5192-2363-2', N'2018-05-20 18:00:34.000', N'36', N'1072.8', N'支付宝', N'Vt6CjqwfYFlqT7aXtcGxyA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'0', N'978-7-88765-984-2', N'2018-06-21 09:40:44.000', N'4', N'119.2', N'现金', N'6+ynwn8GsHyevYxO7cTTag==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280001', N'978-7-115-37959-7', N'2018-06-21 09:39:10.000', N'2', N'216', N'现金', N'3HoePG73KSooRAxivth9Mw==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280001', N'978-7-121-23856-7', N'2018-05-31 14:39:54.000', N'25', N'900', N'银行卡', N'Mdsql2VyTKyoRuAa7zTyUw==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280001', N'978-7-302-34030-0', N'2018-06-02 13:45:25.000', N'3', N'118.5', N'现金', N'ulg2y29c5ZxsFXjcmPMppA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-04-018922-3', N'2018-06-19 08:44:04.000', N'2', N'118.4', N'支付宝', N'/mvc+FS0JTmhKfTiRAKF/w==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-111-42190-0', N'2018-06-09 08:44:04.000', N'2', N'158', N'支付宝', N'n/jmpkBTRd53QugQOamnrg==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-111-49937-4', N'2017-09-09 08:44:04.000', N'2', N'138', N'支付宝', N'xElyQ/wDNuzRJIuKni9mhg==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-115-37959-7', N'2017-06-09 08:44:04.000', N'2', N'216', N'支付宝', N'TPYDlK+BP7PVo1rR7SASrA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-115-41477-9', N'2018-01-09 08:44:04.000', N'2', N'198', N'支付宝', N'QdiAlttMJqQWkN6Kjg3lOg==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-121-23856-7', N'2017-12-09 08:44:04.000', N'2', N'72', N'支付宝', N'TL+m7nl8IuSlGYps2O9ELQ==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280002', N'978-7-5123-9396-7', N'2017-10-09 08:44:04.000', N'2', N'78', N'现金', N'7W2GSyLEegh2IKTUXApSeA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280003', N'978-7-121-23856-7', N'2017-11-09 08:44:04.000', N'2', N'72', N'现金', N'aUul6KuhHz8XiUuMnqw15w==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280003', N'978-7-5083-4498-0', N'2017-11-09 08:44:04.000', N'2', N'158', N'现金', N'qw+aNm/qINHJwO6692j8oA==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280004', N'978-7-04-018922-3', N'2018-06-19 08:58:47.000', N'1', N'59.2', N'银行卡', N'naQbStLUXkzv0Jw/2kzF8Q==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280004', N'978-7-115-32010-0', N'2018-06-19 09:00:19.000', N'1', N'79', N'银行卡', N'kzMcVyE09x/tZASsVGA4VQ==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280004', N'978-7-121-23856-7', N'2017-01-09 08:44:04.000', N'2', N'72', N'现金', N'IN0dl97dgk2DGErUaWNpew==', N'')
GO
GO
INSERT INTO [dbo].[SellList] ([交易人编号], [图书号], [交易时间], [数量], [收款金额], [交易方式], [交易号], [备注]) VALUES (N'1805280004', N'978-7-5083-4498-0', N'2017-11-09 08:44:04.000', N'2', N'158', N'现金', N'pdDnr+rovxk2Of8KUgDZcw==', N'')
GO
GO

-- ----------------------------
-- Table structure for VipList
-- ----------------------------
DROP TABLE [dbo].[VipList]
GO
CREATE TABLE [dbo].[VipList] (
[编号] bigint NOT NULL ,
[用户名] varchar(50) NOT NULL ,
[密码] nvarchar(50) NOT NULL ,
[手机号] nvarchar(24) NOT NULL ,
[邮箱] nvarchar(50) NULL ,
[会员等级] int NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of VipList
-- ----------------------------
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'0', N'非会员', N'fRPzmIxJuVZmqh8CgcYfllciPb4=', N'18362085872', null, N'0', null)
GO
GO
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'1805280001', N'蒋鹏程', N'gsx8+jHm8vMOF8kLwDrLbaC/D4s=', N'13861161825', N'2985578957@qq.com', N'5', null)
GO
GO
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'1805280002', N'会员1', N'fEqNCco3Yq9h5ZUglD3CZJT4lBs=', N'12411231212', N'1998jiangpengcheng@163.com', N'4', null)
GO
GO
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'1805280003', N'会员2', N'jLIjfQZ5yojbZGTqxg2pY0VROWQ=', N'12452321321', N'20161344104@nuist.edu.cn', N'2', null)
GO
GO
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'1805280004', N'会员3', N'6twd2PwnlYPVVScArl0kjj+hI70=', N'15642123456', null, N'1', null)
GO
GO
INSERT INTO [dbo].[VipList] ([编号], [用户名], [密码], [手机号], [邮箱], [会员等级], [备注]) VALUES (N'1805280005', N'会员X', N'fEqNCco3Yq9h5ZUglD3CZJT4lBs=', N'11223344556', N'', N'1', null)
GO
GO

-- ----------------------------
-- Table structure for VipType
-- ----------------------------
DROP TABLE [dbo].[VipType]
GO
CREATE TABLE [dbo].[VipType] (
[等级] int NOT NULL ,
[消费金额] float(53) NOT NULL ,
[优惠折扣] float(53) NOT NULL ,
[备注] text NULL 
)


GO

-- ----------------------------
-- Records of VipType
-- ----------------------------
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'0', N'0', N'1', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'1', N'50', N'0.95', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'2', N'100', N'0.9', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'3', N'300', N'0.85', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'4', N'500', N'0.8', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'5', N'800', N'0.7', null)
GO
GO
INSERT INTO [dbo].[VipType] ([等级], [消费金额], [优惠折扣], [备注]) VALUES (N'6', N'1000', N'0.6', null)
GO
GO

-- ----------------------------
-- Indexes structure for table AdminList
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table AdminList
-- ----------------------------
ALTER TABLE [dbo].[AdminList] ADD PRIMARY KEY ([用户名])
GO

-- ----------------------------
-- Indexes structure for table Book
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table Book
-- ----------------------------
ALTER TABLE [dbo].[Book] ADD PRIMARY KEY ([图书号])
GO

-- ----------------------------
-- Checks structure for table Book
-- ----------------------------
ALTER TABLE [dbo].[Book] ADD CHECK (([标价]>=(0)))
GO
ALTER TABLE [dbo].[Book] ADD CHECK (([存货]>=(0)))
GO

-- ----------------------------
-- Indexes structure for table BookInfo
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table BookInfo
-- ----------------------------
ALTER TABLE [dbo].[BookInfo] ADD PRIMARY KEY ([图书号])
GO

-- ----------------------------
-- Checks structure for table BookInfo
-- ----------------------------
ALTER TABLE [dbo].[BookInfo] ADD CHECK (([价格]>=(0)))
GO

-- ----------------------------
-- Indexes structure for table SellList
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table SellList
-- ----------------------------
ALTER TABLE [dbo].[SellList] ADD PRIMARY KEY ([交易人编号], [图书号], [交易时间])
GO

-- ----------------------------
-- Checks structure for table SellList
-- ----------------------------
ALTER TABLE [dbo].[SellList] ADD CHECK (([收款金额]>=(0)))
GO
ALTER TABLE [dbo].[SellList] ADD CHECK (([数量]>=(0)))
GO

-- ----------------------------
-- Indexes structure for table VipList
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table VipList
-- ----------------------------
ALTER TABLE [dbo].[VipList] ADD PRIMARY KEY ([编号])
GO

-- ----------------------------
-- Uniques structure for table VipList
-- ----------------------------
ALTER TABLE [dbo].[VipList] ADD UNIQUE ([手机号] ASC)
GO

-- ----------------------------
-- Indexes structure for table VipType
-- ----------------------------

-- ----------------------------
-- Primary Key structure for table VipType
-- ----------------------------
ALTER TABLE [dbo].[VipType] ADD PRIMARY KEY ([等级])
GO

-- ----------------------------
-- Checks structure for table VipType
-- ----------------------------
ALTER TABLE [dbo].[VipType] ADD CHECK (([等级]>=(0) AND [等级]<=(6)))
GO
ALTER TABLE [dbo].[VipType] ADD CHECK (([消费金额]>=(0)))
GO
ALTER TABLE [dbo].[VipType] ADD CHECK (([优惠折扣]>=(0) AND [优惠折扣]<=(1)))
GO

-- ----------------------------
-- Foreign Key structure for table [dbo].[Book]
-- ----------------------------
ALTER TABLE [dbo].[Book] ADD FOREIGN KEY ([图书号]) REFERENCES [dbo].[BookInfo] ([图书号]) ON DELETE NO ACTION ON UPDATE NO ACTION
GO

-- ----------------------------
-- Foreign Key structure for table [dbo].[SellList]
-- ----------------------------
ALTER TABLE [dbo].[SellList] ADD FOREIGN KEY ([交易人编号]) REFERENCES [dbo].[VipList] ([编号]) ON DELETE NO ACTION ON UPDATE NO ACTION
GO
ALTER TABLE [dbo].[SellList] ADD FOREIGN KEY ([图书号]) REFERENCES [dbo].[BookInfo] ([图书号]) ON DELETE NO ACTION ON UPDATE NO ACTION
GO

-- ----------------------------
-- Foreign Key structure for table [dbo].[VipList]
-- ----------------------------
ALTER TABLE [dbo].[VipList] ADD FOREIGN KEY ([会员等级]) REFERENCES [dbo].[VipType] ([等级]) ON DELETE NO ACTION ON UPDATE NO ACTION
GO

```
