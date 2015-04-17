# grunt.js
> grunt.js 的tasks配置   
> 开源许可证   
> MIT  BSD   
> firefox 中 jQuery的backgroundPostionY不兼容   
# 最近急需解决的问题
import urllib2,os; pf='Package Control.sublime-package'; ipp = sublime.installed_packages_path(); os.makedirs( ipp ) if not os.path.exists(ipp) else None; urllib2.install_opener( urllib2.build_opener( urllib2.ProxyHandler( ))); open( os.path.join( ipp, pf), 'wb' ).write( urllib2.urlopen( 'http://sublime.wbond.net/' +pf.replace( ' ','%20' )).read()); print( 'Please restart Sublime Text to finish installation')

chrome 浏览器的回退功能
浏览器的history
css 四线 顶线，中线，基线，底线 
vertical-algin  到底应用在哪个对象上，应用之后影响对象是谁。
nodejs template ejs jade nunjucks swing 
bandlebars 是什么
backbone是什么
nodejs
mac 共享windows文件

nodejs 视图引擎 jade ejs 学习成本 doU, doT, nTenjin, jst_speed, tenjin,jqtpl
构建工具 jake < grunt < gulp
css预处理器 less sass stylus实现的功能是一样的，sass多了写继承扩展之类的功能，颜色函数，计算功能都是支持的。

针对iOS7、8的测试
http://developer.telerik.com/featured/scroll-event-change-ios-8-big-deal/
https://code.google.com/p/chromium/issues/detail?id=423444
http://ejohn.org/blog/learning-from-twitter/

在北京的搬家经历--canvas动画
北京的成长经历--
自我反省
给我的剪扣子增加后台服务，存储用户信息。增加关卡存储和选择，根据用户信息可以定位到用户的游戏进度
name
score 
level 
游戏逻辑
棋盘生成规则，预置棋盘，随机棋盘，
自动判断是否还可行--先略（下一关）
游戏逻辑：登录-关卡-游戏中-返回-关卡-登录

永丰屯-龙跃苑东五区-龙跃苑东四区-枫丹丽舍2号楼-永泰西里29号楼

rivaled-竞争
assignment-任务

渲染一个页面从多个数据源获取数据，最终渲染至客户端，nodejs同时并发对多个数据源的请求。异步机制 请求之间无阻塞。
雪崩问题，在缓存失效的情况下，大并发高访问量同时涌入数据库中查询，数据库无法承受大量的查询请求，影响到网站整体的响应速度。

eventProxy  	

UI 测试
前端测试

i/o异步和同步
i/o阻塞和非阻塞


1203846281@qq.com   123456 小丸子
1171886847@qq.com   123456 阿狸
bby_123456@126.com  123456 佛耳
ppy_12345@126.com   123456 拽拽



模板引擎
gulp task 
路由配置
视图渲染

views 目录结构
	|
	————detail（详情页面） 
	|
	————system（系统控件） 
	|
	————users（用户系统） 
	|
	————lists（列表页面）
	|	|
	|	————index（首页列表）
	|	|
	|	————item（类别列表）
	|
	————static（静态页面） 
	|	|
	|	————activities（活动页面）
	|	|
	|	————normal（普通静态页面）
	|
	————public（公共文件）

data 目录结构
	|
	————detail（详情页面） 
	|
	————system（系统控件） 
	|
	————users（用户系统） 
	|
	————lists（列表页面）
	|	|
	|	————index（首页列表）
	|	|
	|	————item（类别列表）
	|
	————static（静态页面） 
	|	|
	|	————activities（活动页面）
	|	|
	|	————normal（普通静态页面）
	|
	————public（公共文件）

	几种类型的数据接口
	首页数据
	商品列表（类别，商品）
	商品详情页面-类似文章，还是数据拼凑，

	评论纯展示，没有个人空间

	错误页面的统一处理
	模板使用习惯：遍历， 嵌套， 数据计算？

	用户系统
	手机端和PC端？

	路由管理，是否分开管理（不是很有必要）
	控制层和视图层区分开了


	swing（使用量）
	gulp 任务内容：静态文件的压缩整合。

