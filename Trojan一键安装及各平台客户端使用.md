最简单的Trojan一键脚本，效率高/速度快/延迟低，系统支持centos7+/debian9+/ubuntu16+，完美支持tls1.3，个人体验速度和延迟都优于v2ray+ws+tls1.3，本次的trojan一键脚本使用了官方编译的二进制文件，搭建非常快速和简单。脚本中集成了Trojan的Windows客户端，自动配置证书及启动脚本，安装完成直接下载客户端即可。

<h2><span id="i">系统要求及脚本介绍</span></h2>
<blockquote><p>1、系统支持centos7+/debian9+/ubuntu16+</p>
<p>2、域名需要解析到VPS并生效。</p>
<p>3、脚本自动续签https证书</p>
<p>4、自动配置伪装网站，位于/usr/share/nginx/html/目录下，可自行替换其中内容</p>
<p><span style="color: #ff0000;">5、请不要在任何<strong>生产环境</strong>使用一键脚本，此条适用于本站所有脚本，专门用来科学上网的VPS可以随意使用。</span></p>
<p><span style="color: #ff0000;">6、trojan不能用CDN，不要开启CDN</span></p>
<p><span style="color: #ff0000;">7、如果你在用谷歌云、阿里云等产品的时候，需要在控制台开放80、443端口。</span></p></blockquote>

<h2><span id="i-2">一、使用一键脚本安装</span></h2>
<p>复制以下命令在VPS中执行，选择安装trojan，然后输入解析到VPS的域名并回车（不要带http://，只输入域名，例如atrandys.com或者xxx.atrandys.com），开始安装，然后等待安装完成即可。</p>
<p><span style="color: #ff0000;">注意：如果提示SELinux状态问题，请按要求<strong>输入Y重启VPS</strong>，然后再执行本脚本，<strong>否则可能https证书申请出错</strong></span></p>
<pre><code class="hljs ruby">curl -O <span class="hljs-symbol"><span class="hljs-symbol">https:</span></span>/<span class="hljs-regexp"><span class="hljs-regexp">/raw.githubusercontent.com/atrandys</span></span><span class="hljs-regexp"><span class="hljs-regexp">/trojan/master</span></span><span class="hljs-regexp"><span class="hljs-regexp">/trojan_mult.sh &amp;&amp; chmod +x trojan_mult.sh &amp;&amp; ./trojan</span></span>_mult.sh</code></pre>

<blockquote>
<p>如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl<br />
ubuntu/debian 系统安装 Curl 方法: <code>apt-get update -y &amp;&amp; apt-get install curl -y</code><br />
centos 系统安装 Curl 方法: <code>yum update -y &amp;&amp; yum install curl -y</code><br />
安装好 curl 之后就能安装脚本了</p>
</blockquote>

<p>另外建议安装bbr，来源于网络分享，以下脚本安装，建议用原版bbr加速，不赘述了</p>
<pre><code class="hljs nginx"><span class="hljs-attribute">cd</span> /usr/src &amp;&amp; wget -N --<span class="hljs-literal">no</span>-check-certificate <span class="hljs-string">"https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh"</span> &amp;&amp; chmod +x tcp.sh &amp;&amp; ./tcp.sh</code></pre>



转载自：atrandys.com，感谢大佬的一键脚本！