# My Graduation Design -- BBY  
### Q1：`app.use(express.cookieParser());`
app.js文件有些东西是手写，一开是本想着不借助IDE，然后就需要很细致的代码习惯，很显然我还没够火候  
<a href='http://expressjs.jser.us/api.html#req.cookies' target='_blank'>关于cookieParser的说明:Cookie解析中间件</a>
### Q2：edit
perInfo返回的信息always==1  
<a href='http://mongoosejs.com/docs/api.html#model_Model.update'>mongoose的update参数</a>  
  
### Q3：异步
### Q4：书本属性和书本内容的同时存储  
### Q5：了解model和routes执行顺序（构造函数）
### Q6：`Model.update(conditions, update, [options], [callback])`
### Q7：服务器端脚本与客户端脚本
### Q8：确定取消按钮，取消时的事件处理
### Q9：路由匹配顺序
### Q10：form publisher and bookName to ID for updating
In the update function,when I post the new book's contents,it awlays redirected to the /book/my/userName/undefined.And sometimes it would prompt 'argument passed in must be a single String of 12 bytes or a string of 24 Hex characters'.    
When you see one you think it is serious,don't be fluster.Use your beatiful IED to solve problem.And always rember the breakpoint is important.The problem is:I forgeted to ensure the view is consistent with the route.  
### Q11:It's time to add the 'want reading readed'  
### Q12:Grunt.js/require.js/sea.js/backbone.js/underscore.js/