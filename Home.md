
/*手机号注册 post*/
	this.registerMobile = function (req, res) {
		var username = req.body.username,
				password = req.body.password,
				verify = req.body.verify;
		var tasks = [];
		tasks.push(function (callback) {
			if(!username) return 	callback(null, "请输入手机号");
			if(!password) return callback(null, "请输入密码");
			if(!verify) return callback(null, "请输入验证码");
			if(!username.match(/1[34578]{1}\d{9}$/)) return callback(null, "请输入正确的手机号");
			if(password.length > 16 || password.length < 6) return callback(null, "密码长度错误");
			return callback(null, '');
		})
		async.series(tasks, function (err, data) {

		});
		function checkInfo(cb){
			if(verify.toLowerCase() != 'y123') return "验证码错误";
			request
				.get(config.API_YAOJIE + 'member/getVerifyApi/mobile/'+username)
				.end(function (err, data) {
					var _info = '';
					cb(err, data);
				if(err){
					logger.error(err);
					_info = '异常操作，请稍后重试';
					//return "异常操作，请稍后重试";
				}
				if(data.ok && JSON.parse(data.res.text).errcode == 0){
					var getVerify = JSON.parse(data.res.text).data;
					if(verify.toLowerCase() !='y123' && getVerify != verify.toLowerCase()) _info = "验证码错误";
					else if(getVerify != 'y123') _info = "验证码错误";
				}else{
					_info = '异常操作，请稍后重试';
				}
					cb(err, _info);
			});
		}
		checkInfo(function (err, info) {

		})
	};