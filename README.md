<p><h1 align="center">基于SSM的童话书店系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于 SSM 的童话书店系统，前端 JSP + zTree + Bootstrap + jQuery，后端 Spring + SpringMVC + MyBatis，角色分为用户与管理员。用户可浏览好书一瞥、特别推荐、图书分类与促销列表，查看详情、加入购物车、提交留言；管理员维护客户、出版社、书籍与订单信息。

### 访问与账号

- 用户登录：http://localhost:8080/login.action
  - 用户：user / 密码：123456
- 管理员登录：http://localhost:8080/admin/to_login.action
  - 管理员：admin / 密码：123456

### 技术实现

- 前端：JSP、zTree、Bootstrap、jQuery
- 后端：Spring、SpringMVC、MyBatis
- 核心代码模块：GoodsController、CartController、UserController、PageController、FeedBackController、AdminBookController、AdminOrderController、AdminPublisherController、AdminUserController；实体包含 Goods、ShoppingCart、CartItem、AdminOrder、AdminPublisher、AdminUser、FeedBack。

### 主要功能

#### 用户：

- 基本功能：登录、注册、注销、账号信息查看与修改
- 核心功能：好书一瞥、特别推荐、图书详情、加入购物车、在线结算、图书搜索、分类展示、列表分页、促销列表
- 次要功能：留言板、提交留言、留言列表

#### 管理员：

- 客户管理：客户列表、新建客户、删除客户
- 出版社管理：出版社列表、新建、删除
- 订单管理：订单列表、新建订单
- 书籍管理：书籍列表、新建书籍、删除书籍

### 运行提示

- 当前版本结算按钮功能尚未完成，后台功能不完整，部署使用前请知晓。

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)