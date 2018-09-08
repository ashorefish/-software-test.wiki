obs_pass_chg_apply

ocr_identification

SELECT * FROM HTSEC_PRODUCT.OBS_IMPORTANT_CHG_APPLY a WHERE a.USER_ID = '21644' ORDER BY a.CREATE_TIME DESC;

SELECT * FROM OBS_USER_PROFILE a WHERE a.CUST_NO = '0502059857';

DELETE OBS_IMPORTANT_CHG_APPLY a WHERE a.id = '20118';

缺少配置，导致财富视图解绑失败
proxyConfig.properties:      WealthViewMidAddr=http://10.10.14.33:6080/


obs_pass_chg_apply 这张表 current_set改成5 绕过视频

测试环境新意接口地址更新
#XY_HttpUri=http://10.10.10.236:8080
XY_HttpUri=http://172.190.14.132:8080

解决“上传图片后，查看协议，返回后无法看到已上传的图片”
#homedir.uploader.cdn=http://apiww.httest.com:10080/abc123
homedir.uploader.cdn=/var/www/htsec/abc123

#server.staticfile.cdn=http://apiww.httest.com:10080/abc123
#这里需要配置前台地址，网厅暂时没用到这里，掌厅在打回身份信息修改页面回显历史图片的时候会用到这里，后台视频见证也会用到这里（加载证件照）
server.staticfile.cdn=http://wtww.httest.com:10443/abc123

esb接口调用失败

检查esb接口是否配置，阿里云环境是通过海通nginx中转了的

掌厅查看协议报错
修改
#protocal_web_addr=http://api.httest.cairenhui.com/abc123/
protocal_web_addr=http://bhmobile.httest.cairenhui.com/abc123
和
server.staticfile.cdn=http://bhmobile.httest.cairenhui.com/abc123
保持一致后解决