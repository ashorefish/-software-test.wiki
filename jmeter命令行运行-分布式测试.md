http://www.cnblogs.com/miaomiaokaixin/p/6116927.html

https://www.cnblogs.com/fengpingfan/p/5586711.html

https://blog.csdn.net/defonds/article/details/40858005

JMeter生成报告
2018年03月28日 18:49:38
阅读数：667
生成指令

JMeter4.0提供了两种方式，皆为命令行指令。

(1)    jmeter –n –t <JMX filepath> -l <csv log path> -e –o <report folder path>

该方式的输入，为JMX file path，另外两个参数（CSV log和report folder）皆为输出。

需要注意的是，csv log不能在report folder下，否则将报类似csv log is not empty之类的错误。
[html] view plain copy

    jmeter –n –t C:\D\JMeterSpace\CA\CA.jmx –l C:\D\JMeterSpace\CA\csvlog.log –e –o C:\D\JMeterSpace\CA\Report  

(2)    jmeter –g <csv log path>-o <report folder path>

该方式是一种间接生成方式，以方式1的输出csv log文件作为输入，生成报告。
[html] view plain copy

    jmeter –g C:\D\JMeterSpace\CA\csvlog.log –o C:\D\JMeterSpace\CA\Report  

两条指令的区别是，前者将触发JMX的运行，运行的同时生成报告；而后者，则仅是生成报告。