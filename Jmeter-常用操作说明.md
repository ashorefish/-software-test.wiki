1、Jmeter-字符串随机函数
${__RandomString(5,qwertyuiopasdfghjklzxcvbnm,)}
使用格式：${__RandomString(10,abcde,myResult)}，其中
第一个参数10表示希望生成的字符串的长度，必填
第二个参数abcde，表示从这些字符中随机组合，非必填
第三个参数myResult，表示生成的字符串保存在这个变量中，非必填
一般有三种用法：
1、${__RandomString(10)}
2、${__RandomString(10,abcde)}
3、${__RandomString(10,abcde,myResult)}

2、在beanshell中添加
vars.put("k1","${__RandomString(10)}");
vars.put("k2","${__RandomString(10,abcde)}");
vars.put("k3","${__RandomString(10,abcde,myResult)}");

2、Jmeter-随机数函数
__Random( , , )，获取值的方式：${__Random( param1,param2 ,param3 )}，param1为随机数的下限，param2为随机数的上限，param3为存储随机数的变量名，是选填项。所以，也还可以这样调用此函 数：_Random(param1,param2,param3)，然后再取param3的值。

1、场景：在做接口测试时（本例子是采用的牛刀小试里面的添加学生信息），这里要求用户的手机号码不允许重复，那此时可以通过Random 随机函数来解决此问题：
1、在JMeter 工具中，选择{选项-函数助手对话框-} 函数助手中选择 Random 
一个范围内的最小值：设置一个范围最小值
一个范围内的最大值：设置一个范围最大值，生成数不能超过此
Name of variable in which to store the result(optional)：设置一个参数
注意： phone为生成随机数变量的名称，可以自行定义
{
"phone":"130600${_Random(11111,99999,phone)}"
}