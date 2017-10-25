<h1>项目介绍</h1>
<p style="font-size: 14px;">   名称：canal [kə'næl]</p>
<p style="font-size: 14px;">   译意： 水道/管道/沟渠 </p>
<p style="font-size: 14px;">   语言： 纯java开发</p>
<p style="font-size: 14px;">   定位： 基于数据库增量日志解析，提供增量数据订阅&amp;消费，目前主要支持了mysql</p>
<p style="font-size: 14px;">   关键词： mysql binlog parser / real-time / queue&topic </p>
<p style="font-size: 14px;"> </p>
<h2>工作原理</h2>
<p><img width="590" src="http://dl.iteye.com/upload/attachment/0080/3107/c87b67ba-394c-3086-9577-9db05be04c95.jpg" alt="" height="273"></p>
<p>原理相对比较简单：</p>
<ol>
<li>canal模拟mysql slave的交互协议，伪装自己为mysql slave，向mysql master发送dump协议</li>
<li>mysql master收到dump请求，开始推送binary log给slave(也就是canal)</li>
<li>canal解析binary log对象(原始为byte流)</li>
</ol>

<h1>QuickStart</h1>
See the page for quick start: [[QuickStart]].

<h1>ClientExample</h1>
See the page for quick start: [[ClientExample]].

<h1>AdminGuide</h1>
See the page for admin deploy guide : [[AdminGuide]]

<h1>版本相关: </h1>
1. 建议版本：1.0.22

2. 下载发布包：<a href="https://github.com/alibaba/canal/releases">download</href>

3. maven依赖 
<pre name="wiki-code" class="java">&lt;dependency&gt;
    &lt;groupId&gt;com.alibaba.otter&lt;/groupId&gt;
    &lt;artifactId&gt;canal.client&lt;/artifactId&gt;
    &lt;version&gt;1.0.22&lt;/version&gt;
&lt;/dependency&gt;</pre>
4. 详细的issues列表可查看：<a href="http://alibaba.github.io/canal/release.html">ReleaseNotes</href>

<h1>相关资料: </h1>

* ADC阿里技术嘉年华分享ppt (放在google docs上，可能需要翻墙): <a href="https://docs.google.com/presentation/d/1MkszUPYRDkfVPz9IqOT1LLT5d9tuwde_WC8GZvjaDRg/edit?usp=sharing">ppt下载</href>  
* [与阿里巴巴的RocketMQ配合使用](https://github.com/alibaba/RocketMQ)

<h1>如何参与：</h1>

1. 代码
提交pull request : <a href="https://help.github.com/articles/using-pull-requests">https://help.github.com/articles/using-pull-requests</a>
2. 捐助
canal和otter目前开源版本的开发和技术支持都是业余时间支持，如果产品用着觉的不错，又愿意提供捐赠支持QQ开源群日常费用，请扫码: 
![支持canal开源](http://dl2.iteye.com/upload/attachment/0115/1033/5e50dc14-a365-36ac-ae7f-727746bee4d2.png)

--------
<h3>最新更新</h3>
<ol>
<li>canal QQ讨论群已经建立，群号：161559791 ，欢迎加入进行技术讨论。</li>
<li>canal消费端项目开源: Otter(分布式数据库同步系统)，<a href="https://github.com/alibaba/otter">地址：https://github.com/alibaba/otter</a></li>
</ol>

<pre>
【招聘】阿里巴巴中间件团队招聘JAVA高级工程师
岗位主要为技术型内容(非业务部门)，阿里中间件整个体系对于未来想在技术上有所沉淀的同学还是非常有帮助的
工作地点：杭州、北京均可. ps. 阿里待遇向来都是不错的，有意者可以QQ、微博私聊. 
具体招聘内容：https://job.alibaba.com/zhaopin/position_detail.htm?positionId=32666
</pre>