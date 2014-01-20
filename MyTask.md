我的学习任务<br />
1.nide的了解<br />
2.bby的策划<br />
3.给自己找一套合适的开发环境<br />
4.mongodb数据库设计<br />
5.首先实现用户登录注册<br />
 登录注册已经实现，但是是基于原生的mongodb写的数据操作，打算改为mongoose方便以后。<br />
<h1>Question 1：app.use(express.cookieParser());</h1>
app.js文件有些东西是手写，一开是本想着不借助IDE，然后就需要很细致的代码习惯，很显然我还没够火候<br />
<a href='http://expressjs.jser.us/api.html#req.cookies' target='_blank'>关于cookieParser的说明:Cookie解析中间件</a>
<h1>Question 2：edit</h1>
<p>perInfo返回的信息always==1</p>
<p><a href='http://mongoosejs.com/docs/api.html#model_Model.update'>mongoose的update参数</a></p>
<p></p>
<h1>Question 3：异步</h1>
<h1>Question 4：书本属性和书本内容的同时存储</h1>
<h1>Question 5：了解model和routes执行顺序（构造函数）</h1>
<h1>Question 6：Model.update(conditions, update, [options], [callback])</h1>
<h1>Question 7：服务器端脚本与客户端脚本</h1>
<h1>Question 8：确定取消按钮，取消时的事件处理</h1>
<h1>Question 9：路由匹配顺序</h1>
<h1>Question 10：form publisher and bookName to ID for updating</h1>
<p>in the update function,when I post the new book's contents,it awlays redirected to the /book/my/userName/undefined.And sometimes it would prompt </p>