<div class="post-content">
<p>支持 V2Ray 绝大多数传输协议，WebSocket + TLS，HTTP/2，Shadowsocks，动态端口，集成 BBR 和锐速优化等。</p>
<p>科学上网请合理合规使用哦~</p>

<h2 id="前言">前言</h2>

<p>V2Ray 官网：<a href="https://www.v2ray.com" rel="nofollow" target="_blank">https://www.v2ray.com</a></p>

<p>V2Ray 是一个于 Shadowsocks 之后非常好用的代理软件，但是由于 V2Ray 的配置略复杂，GUI 客户端不完善，所以 V2Ray 并没有像 Shadowsocks 在科学上网人群之中那么流行。<br />
不过我想，像我这种小小白萌新，更需要的是一个好用的一键安装脚本……<br />
所以，此脚本是为了方便像我这种小小白萌新更加容易去使用 V2Ray，配置 V2Ray。希望对你有帮助 ^_^</p>



<h2 id="更新日志">更新日志</h2>

<ul>
<li>2018-01-28<br />
第一个完善版本发布&hellip;<br /></li>
<li>2018-5-2<br />
支持 HTTP/2 &hellip; 懒得发一个版本就在这里写一下<br /></li>
<li>2018-5-26<br />
支持 Socks5 &hellip;<br /></li>
<li>2019-1-5<br />
v3 版本，更加好用了。新年快乐！<br />
<br /></li>
</ul>

<h2 id="这是一个提示">这是一个提示</h2>

<p>真是无聊，折腾啥啊。如果你担心 IP 被墙，建议买个 <a href="https://justmysocks2.net/members/aff.php?aff=8172
" class="links" target="_blank">搬瓦工 Just My Socks </a>先凑合用着就可以了，<b>被墙自动换 IP，无须担心 IP 被墙！</b>Just My Socks 是搬瓦工出品的代理服务，质量可靠，优质 CN2 GIA 线路，并且支持退款，放心无忧。</p>

<a href="https://github.com/pitech007/v2ray/wiki/%E6%90%AC%E7%93%A6%E5%B7%A5Just-My-Socks-%E5%9B%BE%E6%96%87%E8%B4%AD%E4%B9%B0%E6%95%99%E7%A8%8B
" class="links" target="_blank">Just My Socks图文购买+使用教程</a>

<h2 id="温馨提示">温馨提示</h2>

<p><strong>特么这个脚本没有挖矿，没有挖矿，没有挖矿。</strong> 我很抱歉……认真的开了个玩笑<br />
脚本是开源的，开源地址： <a href="https://github.com/233boy/v2ray" rel="nofollow" target="_blank">https://github.com/233boy/v2ray</a></p>

<h2 id="功能特点">功能特点</h2>

<ol>
<li>支持 V2Ray 多数传输协议<br /></li>
<li>支持 WebSocket + TLS / HTTP/2<br /></li>
<li>支持 动态端口 (WebSocket + TLS，Socks5， HTTP/2 除外)<br /></li>
<li>支持 屏蔽广告<br /></li>
<li>支持 配置 Shadowsocks<br /></li>
<li>支持 下载客户端配置文件 (不用 Xshell 也可以下载)<br /></li>
<li>客户端配置文件同时支持 SOCKS 和 HTTP<br /></li>
<li>支持 生成 V2Ray 配置二维码链接 (仅适用部分客户端)<br /></li>
<li>支持 生成 V2Ray 配置信息链接<br /></li>
<li>支持 生成 Shadowsocks 配置二维码链接<br /></li>
<li>支持修改 V2Ray 传输协议<br /></li>
<li>支持修改 V2Ray 端口<br /></li>
<li>支持修改 动态端口<br /></li>
<li>支持修改 用户ID<br /></li>
<li>支持修改 TLS 域名<br /></li>
<li>支持修改 Shadowsocks 端口<br /></li>
<li>支持修改 Shadowsocks 密码<br /></li>
<li>支持修改 Shadowsocks 加密协议<br /></li>
<li>自动启用 BBR 优化 (如果内核支持)<br /></li>
<li>集成可选安装 BBR (by teddysun.com)<br /></li>
<li>集成可选安装 锐速 (by moeclub.org)<br /></li>
<li>一键 查看运行状态 / 查看配置信息 / 启动 / 停止 / 重启 / 更新 / 卸载 / 等等…<br /></li>
<li>人性化向导 &amp; 纯净安装 &amp; 卸载彻底<br />
<br /></li>
</ol>

<p>哈哈哈..我故意要写够 23 条的。说着当然，脚本肯定都会有如上所说的功能。</p>

<h2 id="安装或卸载">安装或卸载</h2>

<blockquote>
<p>温馨提醒，此脚本默认屏蔽一些不友好的网站！(仅限轮子相关)</p>
</blockquote>

<p>要求：Ubuntu 16+ / Debian 8+ / CentOS 7+ 系统<br />
推荐使用 Debian 9 系统，脚本会自动启用 BBR 优化。<br />
备注：不推荐使用 Debian 8 系统，因为 Caddy 申请证书可能会出现一些莫名其妙的问题<br />
<strong>我们推荐使用 <a href="https://bwh88.net/aff.php?aff=18747" rel="nofollow" target="_blank">搬瓦工VPS</a>，稳定，快速，针对中国线路专门优化，无须担心跑路，服务好，并且支持退款。<br />
</a>

<strong>搬瓦工VPS官网1： <a href="https://bwh88.net/aff.php?aff=18747" rel="nofollow" target="_blank">搬瓦工VPS官网1点我直达</a><br />
<strong>搬瓦工VPS官网2： <a href="https://bandwagonhost.com/aff.php?aff=18747" rel="nofollow" target="_blank">搬瓦工VPS官网2点我直达</a><br />
<strong>搬瓦工VPS官网3： <a href="https://bwh81.net/aff.php?aff=18747" rel="nofollow" target="_blank">搬瓦工VPS官网3点我直达</a><br />如果三个搬瓦工官网都打不开，把你的代理设置成全局模式再点击尝试</a><br />注：给壕推荐搬瓦工高端线路，适合壕小伙伴，其他用普通49.9套餐也足够满足：<br /><a href="https://bit.ly/2Cmzuhi" rel="nofollow" target="_blank">搬瓦工CN2高端线路直达链接</a><br />
<a href="https://https://bwh81.net/aff.php?aff=18747&pid=95" rel="nofollow" target="_blank">搬瓦工香港最高端线路直达链接</a>
</a>
</strong><br />
使用 root 用户输入下面命令安装或卸载</p>

<pre><code>bash &lt;(curl -s -L https://git.io/v2ray.sh)
</code></pre>

<div class="post-ad">
    
    
    
</div>


<blockquote>
<p>如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl<br />
ubuntu/debian 系统安装 Curl 方法: <code>apt-get update -y &amp;&amp; apt-get install curl -y</code><br />
centos 系统安装 Curl 方法: <code>yum update -y &amp;&amp; yum install curl -y</code><br />
安装好 curl 之后就能安装脚本了</p>
</blockquote>

<p>备注：安装完成后，输入 <code>v2ray</code> 即可管理 V2Ray<br />
如果提示你的系统不支持此脚本，那么请尝试更换系统</p>

<p>下面是此脚本的一些截图</p>

<p>安装选项</p>


<img src="https://i.loli.net/2019/01/05/5c305224cfe05.jpg" alt="安装 V2Ray">


<p>配置 Shadowsocks</p>


<img src="https://i.loli.net/2019/01/05/5c305224ad11c.jpg" alt="配置 Shadowsocks">


<p>安装完成</p>


<img src="https://i.loli.net/2019/01/05/5c305224bbd75.jpg" alt="V2Ray 安装完成">


<p>管理面板</p>


<img src="https://i.loli.net/2019/01/05/5c305224c606e.jpg" alt="V2Ray 管理面板">


<div class="post-ad">
    
    
    
</div>


<h2 id="telegram-专用代理">Telegram 专用代理</h2>

<p>如果你在使用 Telegram 的话，你可以配置一个 Telegram 的专用代理，这样来，在某些情况下你就不需要再开一个代理软件了。<br />
输入 <code>v2ray tg</code> 即可配置 TG 专用代理<br />
配置 Telegram MTProto</p>


<img src="https://i.loli.net/2019/01/05/5c3052248ea74.jpg" alt="配置Telegram MTProto">


<p>Telegram MTProto 配置信息</p>


<img src="https://i.loli.net/2019/01/05/5c3052248a10f.jpg" alt="Telegram MTProto 配置信息">


<h2 id="快速管理">快速管理</h2>

<p><code>v2ray info</code> 查看 V2Ray 配置信息<br />
 <code>v2ray config</code> 修改 V2Ray 配置<br />
 <code>v2ray link</code> 生成 V2Ray 配置文件链接<br />
 <code>v2ray infolink</code> 生成 V2Ray 配置信息链接<br />
 <code>v2ray qr</code> 生成 V2Ray 配置二维码链接<br />
 <code>v2ray ss</code> 修改 Shadowsocks 配置<br />
 <code>v2ray ssinfo</code> 查看 Shadowsocks 配置信息<br />
 <code>v2ray ssqr</code> 生成 Shadowsocks 配置二维码链接<br />
 <code>v2ray status</code> 查看 V2Ray 运行状态<br />
 <code>v2ray start</code> 启动 V2Ray<br />
 <code>v2ray stop</code> 停止 V2Ray<br />
 <code>v2ray restart</code> 重启 V2Ray<br />
 <code>v2ray log</code> 查看 V2Ray 运行日志<br />
 <code>v2ray update</code> 更新 V2Ray<br />
 <code>v2ray update.sh</code> 更新 V2Ray 管理脚本<br />
 <code>v2ray uninstall</code> 卸载 V2Ray</p>

<h2 id="配置文件路径">配置文件路径</h2>

<p>V2Ray 配置文件路径：/etc/v2ray/config.json<br />
Caddy 配置文件路径：/etc/caddy/Caddyfile<br />
脚本配置文件路径: /etc/v2ray/233blog_v2ray_backup.conf</p>

<blockquote>
<p>警告，请不要修改脚本配置文件，免得出错。。<br />
如果你不是有特别的需求，也不要修改 V2Ray 配置文件<br />
不过也没事，若你实在想要瞎折腾，出错了