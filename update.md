<div class="markdown-body">
                <div class="markdown-heading"><h2 class="heading-element">小版本更新</h2><a id="user-content-小版本更新" class="anchor" aria-label="Permalink: 小版本更新" href="#小版本更新"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如若版本未作任何需要工具更新得说明或没有数据库表结构得更新，那么直接全量覆盖源代码即可。<br>
建议的方式：保留<code>.env</code>和<code>install.lock</code>文件，然后<code>全量覆盖</code>，然后替换原<code>.env</code>和<code>install.lock</code>文件。<br>
做任何操作之前请备份好原数据，养成一个好的习惯可以避免很多损失！！</p>
<div class="markdown-heading"><h2 class="heading-element">1.8.2更新2.x版本教程</h2><a id="user-content-182更新2x版本教程" class="anchor" aria-label="Permalink: 1.8.2更新2.x版本教程" href="#182更新2x版本教程"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<div class="markdown-heading"><h3 class="heading-element">一、安装2.x</h3><a id="user-content-一安装2x" class="anchor" aria-label="Permalink: 一、安装2.x" href="#一安装2x"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如果你当前使用的是1.8.2版本，想迁移至2.x版本。<br>
首先第一步去安装最新的2.x版本系统。<br>
记得新建一个网站和数据库安装2.x版本，安装完成以后不要在2.x版本做任何新增删除操作，以免迁移失败！！</p>
<p><a href="https://github.com/assimon/dujiaoka/wiki/2.x_bt_install">2.x版本宝塔安装教程</a></p>
<p>⚠注意，做任何相关数据库变更先备份！养成一个良好的习惯！</p>
<div class="markdown-heading"><h3 class="heading-element">二、下载独角数卡工具箱</h3><a id="user-content-二下载独角数卡工具箱" class="anchor" aria-label="Permalink: 二、下载独角数卡工具箱" href="#二下载独角数卡工具箱"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>然后将编译好的独角数卡工具箱下载至你的服务器。<br>
<a href="https://github.com/assimon/dujiaoka-tools/releases">https://github.com/assimon/dujiaoka-tools/releases</a></p>
<p>我这里以我的centos服务器系统举例，请下载对应自己操作系统的发行版本。<br>
一般的linux服务器按照我的操作来即可！<br>
<a href="https://imgtu.com/i/W4agJA" rel="nofollow"><img src="https://camo.githubusercontent.com/be04c30ec4ca4824f3112ac8a7574db5d769339762a0f95c358850335aab03e3/68747470733a2f2f7a332e617831782e636f6d2f323032312f30372f32372f573461674a412e706e67" alt="W4agJA.png" data-canonical-src="https://z3.ax1x.com/2021/07/27/W4agJA.png"></a></p>
<p>shell命令参考(不要复制#号及后面的内容)：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre><span class="pl-c1">cd</span> /tmp  <span class="pl-c"><span class="pl-c">#</span> 1.进入临时目录</span>
wget https://github.com/assimon/dujiaoka-tools/releases/download/v1.0.0/dujiaoka-tools_v1.0.0_build_Linux_x86_64.tar.gz <span class="pl-c"><span class="pl-c">#</span> 2.下载工具压缩包</span>
tar -xvzf dujiaoka-tools_v1.0.0_build_Linux_x86_64.tar.gz <span class="pl-c"><span class="pl-c">#</span> 3.解压工具包</span>
chmod +x dujiaoka-tools <span class="pl-c"><span class="pl-c">#</span> 4.给予执行权限</span>
mkdir -p conf <span class="pl-k">&amp;&amp;</span> <span class="pl-c1">cd</span> conf <span class="pl-k">&amp;&amp;</span> touch config.ini <span class="pl-c"><span class="pl-c">#</span> 5.同级目录下新建conf/config.ini文件</span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="cd /tmp  # 1.进入临时目录
wget https://github.com/assimon/dujiaoka-tools/releases/download/v1.0.0/dujiaoka-tools_v1.0.0_build_Linux_x86_64.tar.gz # 2.下载工具压缩包
tar -xvzf dujiaoka-tools_v1.0.0_build_Linux_x86_64.tar.gz # 3.解压工具包
chmod +x dujiaoka-tools # 4.给予执行权限
mkdir -p conf &amp;&amp; cd conf &amp;&amp; touch config.ini # 5.同级目录下新建conf/config.ini文件" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>将以下配置信息保存至<code>config.ini</code>文件。</p>
<div class="highlight highlight-source-ini notranslate position-relative overflow-auto"><pre><span class="pl-c"><span class="pl-c">#</span> 这里配置1.x版本的独角数卡数据库信息</span>
<span class="pl-en">[migrate_old_db]</span>
<span class="pl-k">host</span> = 127.0.0.1
<span class="pl-k">port</span> = 3306
<span class="pl-k">user</span> = root
<span class="pl-k">password</span> = root
<span class="pl-k">database</span> = dujiao_old

<span class="pl-c"><span class="pl-c">#</span> 这里配置2.x版本的独角数卡数据库信息</span>
<span class="pl-en">[migrate_new_db]</span>
<span class="pl-k">host</span> = 127.0.0.1
<span class="pl-k">port</span> = 3306
<span class="pl-k">user</span> = root
<span class="pl-k">password</span> = root
<span class="pl-k">database</span> = dujiaoka_2</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="# 这里配置1.x版本的独角数卡数据库信息
[migrate_old_db]
host = 127.0.0.1
port = 3306
user = root
password = root
database = dujiao_old

# 这里配置2.x版本的独角数卡数据库信息
[migrate_new_db]
host = 127.0.0.1
port = 3306
user = root
password = root
database = dujiaoka_2" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<div class="markdown-heading"><h3 class="heading-element">三、执行迁移数据库命令</h3><a id="user-content-三执行迁移数据库命令" class="anchor" aria-label="Permalink: 三、执行迁移数据库命令" href="#三执行迁移数据库命令"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>核对配置文件没有问题以后，使用以下命令执行数据库迁移：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>./dujiaoka-tools mvtt</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="./dujiaoka-tools mvtt" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p><a href="https://imgtu.com/i/W4st00" rel="nofollow"><img src="https://camo.githubusercontent.com/233912a2927d26a219746c74214c67f640e822e0d9059b19549663f2005caf0e/68747470733a2f2f7a332e617831782e636f6d2f323032312f30372f32372f5734737430302e706e67" alt="W4st00.png" data-canonical-src="https://z3.ax1x.com/2021/07/27/W4st00.png"></a></p>
<div class="markdown-heading"><h3 class="heading-element">四、迁移图片</h3><a id="user-content-四迁移图片" class="anchor" aria-label="Permalink: 四、迁移图片" href="#四迁移图片"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>将老版本根目录下<code>/public/uploads</code>目录拷贝至新版本根目录下<code>/public/uploads</code>即可。<br>
注意只需要拷贝<code>uploads</code>目录过去覆盖即可！！两个版本的图片资源目录是一样的。</p>
<div class="markdown-heading"><h3 class="heading-element">四、值得注意的点</h3><a id="user-content-四值得注意的点" class="anchor" aria-label="Permalink: 四、值得注意的点" href="#四值得注意的点"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>本次数据迁移仅支持<code>订单</code>,<code>商品</code>,<code>卡密</code>,<code>优惠券</code>,<code>分类</code>, 不会迁移你的系统配置和支付方式，需要自己自行配置一次即可。
如果你的系统版本过于古老或进行了大量二次开发，数据结构早已变动会导致迁移失败这是很正常的事情，毕竟我不是神无法兼容每个人的系统。<br>
但是只要是未经二次开发的原版是99%都能成功的。<br>
如果你尝试多次迁移失败或对linux毫无熟知度，那么我建议你还是全新安装，时间成本最重要，朋友！</p>

              </div>