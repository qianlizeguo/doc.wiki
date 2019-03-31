<div id="content_views" class="markdown_views prism-atom-one-dark">
							<!-- flowchart 箭头图标 勿删 -->
							<svg xmlns="http://www.w3.org/2000/svg" style="display: none;"><path stroke-linecap="round" d="M5,0 0,2.5 5,5z" id="raphael-marker-block" style="-webkit-tap-highlight-color: rgba(0, 0, 0, 0);"></path></svg>
							<p><a href="https://github.com/grpc/grpc" rel="nofollow" target="_blank">gRPC</a>：一个高性能、开源的通用 RPC 框架，基于标准的 <a href="https://http2.github.io/" rel="nofollow" target="_blank">HTTP/2</a> 进行传输，默认采用 <a href="https://github.com/protocolbuffers/protobuf" rel="nofollow" target="_blank">Protocol Buffers</a> 序列化结构化数据。本文将介绍如何从零搭建一个 <a href="https://golang.org/" rel="nofollow" target="_blank">Golang</a> 的 gRPC 服务。</p>
<h2><a name="t0"></a><a id="_2" target="_blank"></a>准备工作</h2>
<p>本文所述的搭建环境基于<a href="https://blog.didiyun.com" rel="nofollow" target="_blank">滴滴云</a>提供的 CentOS 7.2 标准镜像</p>
<h3><a name="t1"></a><a id="_Golang_6" target="_blank"></a>安装 Golang</h3>
<h4><a id="_Golang__8" target="_blank"></a>下载最新版本的 Golang 安装包</h4>
<p>gRPC 依赖于 1.6 以上版本，如果对其他版本有诉求可以在 <code>https://golang.org/dl/</code> 选择下载</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">wget</span> https://dl.google.com/go/go1.11.2.linux-amd64.tar.gz
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h4><a id="_14" target="_blank"></a>解压安装包</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">tar</span> zxvf go1.11.2.linux-amd64.tar.gz
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h4><a id="_19" target="_blank"></a>配置环境变量</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">mkdir</span> /home/dc2-user/gopath
$ <span class="token function">sudo</span> vim /etc/profile.d/go.sh

<span class="token function">export</span> GOROOT<span class="token operator">=</span>/home/dc2-user/go
<span class="token function">export</span> GOPATH<span class="token operator">=</span>/home/dc2-user/gopath
<span class="token function">export</span> PATH<span class="token operator">=</span><span class="token variable">$GOROOT</span>/bin:<span class="token variable">$GOPATH</span>/bin:<span class="token variable">$PATH</span>

$ <span class="token function">source</span> /etc/profile.d/go.sh
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li></ul></pre>
<h4><a id="_30" target="_blank"></a>检查安装结果</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go version <span class="token operator">&amp;&amp;</span> go <span class="token function">env</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<p>出现以下信息则表明安装成功</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">go version go1.11.2 linux/amd64
GOARCH<span class="token operator">=</span><span class="token string">"amd64"</span>
GOBIN<span class="token operator">=</span><span class="token string">""</span>
GOCACHE<span class="token operator">=</span><span class="token string">"/home/dc2-user/.cache/go-build"</span>
GOEXE<span class="token operator">=</span><span class="token string">""</span>
GOFLAGS<span class="token operator">=</span><span class="token string">""</span>
GOHOSTARCH<span class="token operator">=</span><span class="token string">"amd64"</span>
GOHOSTOS<span class="token operator">=</span><span class="token string">"linux"</span>
GOOS<span class="token operator">=</span><span class="token string">"linux"</span>
GOPATH<span class="token operator">=</span><span class="token string">"/home/dc2-user/gopath"</span>
GOPROXY<span class="token operator">=</span><span class="token string">""</span>
GORACE<span class="token operator">=</span><span class="token string">""</span>
GOROOT<span class="token operator">=</span><span class="token string">"/home/dc2-user/go"</span>
GOTMPDIR<span class="token operator">=</span><span class="token string">""</span>
GOTOOLDIR<span class="token operator">=</span><span class="token string">"/home/dc2-user/go/pkg/tool/linux_amd64"</span>
GCCGO<span class="token operator">=</span><span class="token string">"gccgo"</span>
CC<span class="token operator">=</span><span class="token string">"gcc"</span>
CXX<span class="token operator">=</span><span class="token string">"g++"</span>
CGO_ENABLED<span class="token operator">=</span><span class="token string">"1"</span>
GOMOD<span class="token operator">=</span><span class="token string">""</span>
CGO_CFLAGS<span class="token operator">=</span><span class="token string">"-g -O2"</span>
CGO_CPPFLAGS<span class="token operator">=</span><span class="token string">""</span>
CGO_CXXFLAGS<span class="token operator">=</span><span class="token string">"-g -O2"</span>
CGO_FFLAGS<span class="token operator">=</span><span class="token string">"-g -O2"</span>
CGO_LDFLAGS<span class="token operator">=</span><span class="token string">"-g -O2"</span>
PKG_CONFIG<span class="token operator">=</span><span class="token string">"pkg-config"</span>
GOGCCFLAGS<span class="token operator">=</span><span class="token string">"-fPIC -m64 -pthread -fmessage-length=0 -fdebug-prefix-map=/tmp/go-build425133327=/tmp/go-build -gno-record-gcc-switches"</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li></ul></pre>
<h3><a name="t2"></a><a id="_Protocol_Buffers_65" target="_blank"></a>安装 Protocol Buffers</h3>
<h4><a id="_Protobuf__67" target="_blank"></a>下载最新版本的 Protobuf 安装包</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">wget</span> https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-all-3.6.1.tar.gz
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h4><a id="_73" target="_blank"></a>解压安装包</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">tar</span> zxvf protobuf-all-3.6.1.tar.gz
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h4><a id="_Protobuf_79" target="_blank"></a>安装 Protobuf</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">cd</span> protobuf-3.6.1/
$ ./configure <span class="token operator">&amp;&amp;</span> <span class="token function">make</span> <span class="token operator">&amp;&amp;</span> <span class="token function">sudo</span> <span class="token function">make</span> <span class="token function">install</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<h4><a id="_Protobuf_Golang__85" target="_blank"></a>安装 Protobuf Golang 插件</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go get -u -v github.com/golang/protobuf/protoc-gen-go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h4><a id="_90" target="_blank"></a>检查安装结果</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ protoc --version <span class="token operator">&amp;&amp;</span> <span class="token function">which</span> protoc-gen-go

libprotoc 3.6.1
~/gopath/bin/protoc-gen-go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li></ul></pre>
<h3><a name="t3"></a><a id="_gRPC_98" target="_blank"></a>安装 gRPC</h3>
<p>网络环境允许的同学安装 gRPC 非常方便，直接执行以下命令即可安装完成：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go get -u -v google.golang.org/grpc
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">Fetching https://google.golang.org/grpc?go-get<span class="token operator">=</span>1
https fetch failed: Get https://google.golang.org/grpc?go-get<span class="token operator">=</span>1: dial tcp 216.239.37.1:443: i/o <span class="token function">timeout</span>
package google.golang.org/grpc: unrecognized <span class="token function">import</span> path <span class="token string">"google.golang.org/grpc"</span> <span class="token punctuation">(</span>https fetch: Get https://google.golang.org/grpc?go-get<span class="token operator">=</span>1: dial tcp 216.239.37.1:443: i/o timeout<span class="token punctuation">)</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li></ul></pre>
<p>如果出现以上问题，则可以按照下面的方式进行安装：</p>
<h4><a id="_GOPATH__googlegolangorg__114" target="_blank"></a>在 GOPATH 下创建 <a href="http://google.golang.org" rel="nofollow" target="_blank">google.golang.org</a> 目录</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">mkdir</span> -p <span class="token variable">$GOPATH</span>/src/google.golang.org/
$ <span class="token function">cd</span> <span class="token variable">$GOPATH</span>/src/google.golang.org/
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<h4><a id="_gRPC__121" target="_blank"></a>下载 gRPC 最新代码并解压</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">wget</span> https://github.com/grpc/grpc-go/archive/master.tar.gz
$ <span class="token function">tar</span> zxvf master.tar.gz
$ <span class="token function">mv</span> grpc-go-master/ grpc
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li></ul></pre>
<h4><a id="_gRPC_129" target="_blank"></a>安装 gRPC</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go <span class="token function">install</span> google.golang.org/grpc
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">grpc/internal/transport/controlbuf.go:27:2: cannot <span class="token function">find</span> package <span class="token string">"golang.org/x/net/http2"</span> <span class="token keyword">in</span> any of:
	/home/dc2-user/go/src/golang.org/x/net/http2 <span class="token punctuation">(</span>from <span class="token variable">$GOROOT</span><span class="token punctuation">)</span>
	/home/dc2-user/gopath/src/golang.org/x/net/http2 <span class="token punctuation">(</span>from <span class="token variable">$GOPATH</span><span class="token punctuation">)</span>
grpc/internal/transport/controlbuf.go:28:2: cannot <span class="token function">find</span> package <span class="token string">"golang.org/x/net/http2/hpack"</span> <span class="token keyword">in</span> any of:
	/home/dc2-user/go/src/golang.org/x/net/http2/hpack <span class="token punctuation">(</span>from <span class="token variable">$GOROOT</span><span class="token punctuation">)</span>
	/home/dc2-user/gopath/src/golang.org/x/net/http2/hpack <span class="token punctuation">(</span>from <span class="token variable">$GOPATH</span><span class="token punctuation">)</span>
grpc/server.go:36:2: cannot <span class="token function">find</span> package <span class="token string">"golang.org/x/net/trace"</span> <span class="token keyword">in</span> any of:
	/home/dc2-user/go/src/golang.org/x/net/trace <span class="token punctuation">(</span>from <span class="token variable">$GOROOT</span><span class="token punctuation">)</span>
	/home/dc2-user/gopath/src/golang.org/x/net/trace <span class="token punctuation">(</span>from <span class="token variable">$GOPATH</span><span class="token punctuation">)</span>
grpc/internal/channelz/types_linux.go:26:2: cannot <span class="token function">find</span> package <span class="token string">"golang.org/x/sys/unix"</span> <span class="token keyword">in</span> any of:
	/home/dc2-user/go/src/golang.org/x/sys/unix <span class="token punctuation">(</span>from <span class="token variable">$GOROOT</span><span class="token punctuation">)</span>
	/home/dc2-user/gopath/src/golang.org/x/sys/unix <span class="token punctuation">(</span>from <span class="token variable">$GOPATH</span><span class="token punctuation">)</span>
grpc/status/status.go:37:2: cannot <span class="token function">find</span> package <span class="token string">"google.golang.org/genproto/googleapis/rpc/status"</span> <span class="token keyword">in</span> any of:
	/home/dc2-user/go/src/google.golang.org/genproto/googleapis/rpc/status <span class="token punctuation">(</span>from <span class="token variable">$GOROOT</span><span class="token punctuation">)</span>
	/home/dc2-user/gopath/src/google.golang.org/genproto/googleapis/rpc/status <span class="token punctuation">(</span>from <span class="token variable">$GOPATH</span><span class="token punctuation">)</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li></ul></pre>
<p>如果在安装过程中出现以上错误，表明 gRPC 依赖的库缺失，则需按照错误提示逐步补全安装其依赖库</p>
<h4><a id="_golangorgx_155" target="_blank"></a>安装 <a href="http://golang.org/x/*" rel="nofollow" target="_blank">golang.org/x/*</a></h4>
<p><code>golang.org/x/</code> 在 <code>github.com/golang/</code> 下均有 mirror，利用这个我们可以以 GitHub 为跳板来安装相应依赖。执行以下脚本则可以自动完成  <code>golang.org/x/*</code> 的安装</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)"><span class="token shebang important">#!/bin/bash</span>
MODULES<span class="token operator">=</span><span class="token string">"crypto net oauth2 sys text tools"</span>
<span class="token keyword">for</span> module <span class="token keyword">in</span> <span class="token variable">${MODULES}</span>
<span class="token keyword">do</span>
    <span class="token function">wget</span> https://github.com/golang/<span class="token variable">${module}</span>/archive/master.tar.gz -O <span class="token variable">${GOPATH}</span>/src/golang.org/x/<span class="token variable">${module}</span>.tar.gz
    <span class="token function">cd</span> <span class="token variable">${GOPATH}</span>/src/golang.org/x <span class="token operator">&amp;&amp;</span> <span class="token function">tar</span> zxvf <span class="token variable">${module}</span>.tar.gz <span class="token operator">&amp;&amp;</span> <span class="token function">mv</span> <span class="token variable">${module}</span>-master/ <span class="token variable">${module}</span>
<span class="token keyword">done</span>
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li></ul></pre>
<h4><a id="__googlegolangorggenproto_169" target="_blank"></a>安装  <a href="http://google.golang.org/genproto" rel="nofollow" target="_blank">google.golang.org/genproto</a></h4>
<p><code>google.golang.org/genproto</code> 在GitHub 上的 mirror 地址为：<code>github.com/google/go-genproto</code></p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">wget</span> https://github.com/google/go-genproto/archive/master.tar.gz -O <span class="token variable">${GOPATH}</span>/src/google.golang.org/genproto.tar.gz
$ <span class="token function">cd</span> <span class="token variable">${GOPATH}</span>/src/google.golang.org <span class="token operator">&amp;&amp;</span> <span class="token function">tar</span> zxvf genproto.tar.gz <span class="token operator">&amp;&amp;</span> <span class="token function">mv</span> go-genproto-master genproto
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<p>依赖安装完毕后再次执行  <code>go install google.golang.org/grpc</code> 即可完成 gRPC 的安装，自此环境相关的准备工作完成。</p>
<h2><a name="t4"></a><a id="_gRPC__180" target="_blank"></a>构建一个简单的 gRPC 服务</h2>
<p>以该 <code>helloworld.proto</code> 文件为例</p>
<pre class="prettyprint"><code class="prism language-protobuf has-numbering" onclick="mdcp.copyCode(event)">syntax = "proto3";

option go_package = "github.com/grpc/example/helloworld";

package helloworld;

// The greeting service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

// The request message containing the user's name.
message HelloRequest {
  string name = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li></ul></pre>
<h3><a name="t5"></a><a id="_proto__207" target="_blank"></a>编译 .proto 文件</h3>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ protoc helloworld.proto --go_out<span class="token operator">=</span>output
$ tree <span class="token keyword">.</span>
<span class="token keyword">.</span>
├── helloworld.proto
└── output
    └── github.com
        └── grpc
            └── example
                └── helloworld
                    └── helloworld.pb.go
5 directories, 2 files
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li></ul></pre>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">head</span> -n 15 output/github.com/grpc/example/helloworld/helloworld.pb.go

// Code generated by protoc-gen-go. DO NOT EDIT.
// source: helloworld.proto

package helloworld

<span class="token function">import</span> <span class="token punctuation">(</span>
	<span class="token function">fmt</span> <span class="token string">"fmt"</span>
	proto <span class="token string">"github.com/golang/protobuf/proto"</span>
	math <span class="token string">"math"</span>
<span class="token punctuation">)</span>

// Reference imports to suppress errors <span class="token keyword">if</span> they are not otherwise used.
var _ <span class="token operator">=</span> proto.Marshal
var _ <span class="token operator">=</span> fmt.Errorf
var _ <span class="token operator">=</span> math.Inf
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li></ul></pre>
<p>这样编译出来结果只是将 <code>.proto</code> 文件中描述的结构与方法翻译成了 Golang 而已，如果需要将其以 gRPC 的方式提供服务的话，需需要在编译时指定插件</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ protoc helloworld.proto --go_out<span class="token operator">=</span>plugins<span class="token operator">=</span>grpc:output
$ tree <span class="token keyword">.</span>
<span class="token keyword">.</span>
├── helloworld.proto
└── output
    └── github.com
        └── grpc
            └── example
                └── helloworld
                    └── helloworld.pb.go

5 directories, 2 files
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li></ul></pre>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">head</span> output/github.com/grpc/example/helloworld/helloworld.pb.go -n 15
// Code generated by protoc-gen-go. DO NOT EDIT.
// source: helloworld.proto

package helloworld

<span class="token function">import</span> <span class="token punctuation">(</span>
	context <span class="token string">"context"</span>
	<span class="token function">fmt</span> <span class="token string">"fmt"</span>
	proto <span class="token string">"github.com/golang/protobuf/proto"</span>
	grpc <span class="token string">"google.golang.org/grpc"</span>
	math <span class="token string">"math"</span>
<span class="token punctuation">)</span>

// Reference imports to suppress errors <span class="token keyword">if</span> they are not otherwise used.
var _ <span class="token operator">=</span> proto.Marshal
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li></ul></pre>
<h3><a name="t6"></a><a id="_clientgo__servergo_277" target="_blank"></a>编写 client.go 与 server.go</h3>
<p>在当前目录下创建一个 <code>client.go</code>，一个 <code>server.go</code> 文件，目录结构如下：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ tree <span class="token keyword">.</span>
<span class="token keyword">.</span>
├── client.go
├── helloworld.proto
├── output
│   └── github.com
│       └── grpc
│           └── example
│               └── helloworld
│                   └── helloworld.pb.go
└── server.go

5 directories, 4 files
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li></ul></pre>
<h4><a id="_clientgo_297" target="_blank"></a>编写 client.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
	"context"
	"log"
	"os"
	"time"

	"google.golang.org/grpc"
	pb "./output/github.com/grpc/example/helloworld"
)

const (
	address     = "localhost:50051"
	defaultName = "world"
)

func main() {
	// Set up a connection to the server.
	conn, err := grpc.Dial(address, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %v", err)
	}
	defer conn.Close()
	c := pb.NewGreeterClient(conn)

	// Contact the server and print out its response.
	name := defaultName
	if len(os.Args) &gt; 1 {
		name = os.Args[1]
	}
	ctx, cancel := context.WithTimeout(context.Background(), time.Second)
	defer cancel()
	r, err := c.SayHello(ctx, &amp;pb.HelloRequest{Name: name})
	if err != nil {
		log.Fatalf("could not greet: %v", err)
	}
	log.Printf("Greeting: %s", r.Message)
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li><li style="color: rgb(153, 153, 153);">38</li><li style="color: rgb(153, 153, 153);">39</li></ul></pre>
<h4><a id="_servergo_341" target="_blank"></a>编写 server.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
	"context"
	"log"
	"net"

	"google.golang.org/grpc"
	pb "./output/github.com/grpc/example/helloworld"
	"google.golang.org/grpc/reflection"
)

const (
	port = ":50051"
)

// server is used to implement helloworld.GreeterServer.
type server struct{}

// SayHello implements helloworld.GreeterServer
func (s *server) SayHello(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
	return &amp;pb.HelloReply{Message: "Hello " + in.Name}, nil
}

func main() {
	lis, err := net.Listen("tcp", port)
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}
	s := grpc.NewServer()
	pb.RegisterGreeterServer(s, &amp;server{})
	// Register reflection service on gRPC server.
	reflection.Register(s)
	if err := s.Serve(lis); err != nil {
		log.Fatalf("failed to serve: %v", err)
	}
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li></ul></pre>
<h3><a name="t7"></a><a id="_gRPC__383" target="_blank"></a>运行 gRPC 服务</h3>
<p>打开两个会话窗口，在其中之一执行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go run server.go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<p>在另一个会话窗口运行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)"> $ go run client.go gRPC
 2018/12/09 18:05:22 Greeting: Hello gRPC
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<p>自此一个简单的 gRPC 服务就搭建起来了。</p>
<h2><a name="t8"></a><a id="_gRPC__398" target="_blank"></a>构建一个安全的 gRPC 服务</h2>
<p>同样是上面的 <code>.proto</code> 文件，我们想要为其增加<strong>鉴权</strong>与<strong>加密传输</strong>的能力</p>
<h3><a name="t9"></a><a id="_TLS_402" target="_blank"></a>增加 TLS</h3>
<h4><a id="_404" target="_blank"></a>生成服务端公私钥</h4>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ openssl genrsa -out server.key 2048
$ openssl req -x509 -key server.key -out server.pem
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<p>目录结构为：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ tree <span class="token keyword">.</span>
<span class="token keyword">.</span>
├── client.go
├── helloworld.proto
├── output
│   └── github.com
│       └── grpc
│           └── example
│               └── helloworld
│                   └── helloworld.pb.go
├── server.go
├── server.key
└── server.pem

5 directories, 6 files
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li></ul></pre>
<h4><a id="_servergo_431" target="_blank"></a>改写 server.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
        "context"
        "crypto/tls"
        "log"
        "net"

        "google.golang.org/grpc"
        "google.golang.org/grpc/credentials"
        pb "./output/github.com/grpc/example/helloworld"
        "google.golang.org/grpc/reflection"
)

const (
        port = ":50051"
)

// server is used to implement helloworld.GreeterServer.
type server struct{}

// SayHello implements helloworld.GreeterServer
func (s *server) SayHello(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
        return &amp;pb.HelloReply{Message: "Hello " + in.Name}, nil
}

func main() {
        cert, err := tls.LoadX509KeyPair("./server.pem", "./server.key")
        if err != nil {
                log.Fatalf("failed to load key pair: %s", err)
        }
        lis, err := net.Listen("tcp", port)
        if err != nil {
                log.Fatalf("failed to listen: %v", err)
        }
        opts := []grpc.ServerOption{
                // Enable TLS for all incoming connections.
                grpc.Creds(credentials.NewServerTLSFromCert(&amp;cert)),
        }
        s := grpc.NewServer(opts...)
        pb.RegisterGreeterServer(s, &amp;server{})
        // Register reflection service on gRPC server.
        reflection.Register(s)
        if err := s.Serve(lis); err != nil {
                log.Fatalf("failed to serve: %v", err)
        }
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li><li style="color: rgb(153, 153, 153);">38</li><li style="color: rgb(153, 153, 153);">39</li><li style="color: rgb(153, 153, 153);">40</li><li style="color: rgb(153, 153, 153);">41</li><li style="color: rgb(153, 153, 153);">42</li><li style="color: rgb(153, 153, 153);">43</li><li style="color: rgb(153, 153, 153);">44</li><li style="color: rgb(153, 153, 153);">45</li><li style="color: rgb(153, 153, 153);">46</li><li style="color: rgb(153, 153, 153);">47</li></ul></pre>
<h4><a id="_clientgo_483" target="_blank"></a>改写 client.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
        "context"
        "crypto/tls"
        "log"
        "os"
        "time"

        "google.golang.org/grpc"
        "google.golang.org/grpc/credentials"
        pb "./output/github.com/grpc/example/helloworld"
)

const (
        address     = "localhost:50051"
        defaultName = "world"
)

func main() {
        opts := []grpc.DialOption{
                // credentials.
                grpc.WithTransportCredentials(
                        credentials.NewTLS(&amp;tls.Config{InsecureSkipVerify: true}),
                ),
        }
        // Set up a connection to the server.
        conn, err := grpc.Dial(address, opts...)
        if err != nil {
                log.Fatalf("did not connect: %v", err)
        }
        defer conn.Close()
        c := pb.NewGreeterClient(conn)

        // Contact the server and print out its response.
        name := defaultName
        if len(os.Args) &gt; 1 {
                name = os.Args[1]
        }
        ctx, cancel := context.WithTimeout(context.Background(), time.Second)
        defer cancel()
        r, err := c.SayHello(ctx, &amp;pb.HelloRequest{Name: name})
        if err != nil {
                log.Fatalf("could not greet: %v", err)
        }
        log.Printf("Greeting: %s", r.Message)
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li><li style="color: rgb(153, 153, 153);">38</li><li style="color: rgb(153, 153, 153);">39</li><li style="color: rgb(153, 153, 153);">40</li><li style="color: rgb(153, 153, 153);">41</li><li style="color: rgb(153, 153, 153);">42</li><li style="color: rgb(153, 153, 153);">43</li><li style="color: rgb(153, 153, 153);">44</li><li style="color: rgb(153, 153, 153);">45</li><li style="color: rgb(153, 153, 153);">46</li><li style="color: rgb(153, 153, 153);">47</li></ul></pre>
<h3><a name="t10"></a><a id="_gRPC__535" target="_blank"></a>运行 gRPC 服务</h3>
<p>打开两个会话窗口，在其中之一执行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go run server.go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<p>在另一个会话窗口运行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go run client.go tls_gRPC
2018/12/09 21:19:07 Greeting: Hello tls_gRPC
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<h3><a name="t11"></a><a id="_OAuth2__548" target="_blank"></a>增加 OAuth2 鉴权</h3>
<h4><a id="_servergo_550" target="_blank"></a>改写 server.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
        "context"
        "crypto/tls"
        "log"
        "net"
        "strings"

        "google.golang.org/grpc"
        "google.golang.org/grpc/codes"
        "google.golang.org/grpc/credentials"
        pb "./output/github.com/grpc/example/helloworld"
        "google.golang.org/grpc/reflection"
        "google.golang.org/grpc/metadata"
        "google.golang.org/grpc/status"
)

const (
        port = ":50051"
)

var (
        errMissingMetadata = status.Errorf(codes.InvalidArgument, "missing metadata")
        errInvalidToken    = status.Errorf(codes.Unauthenticated, "invalid token")
)

// server is used to implement helloworld.GreeterServer.
type server struct{}

// SayHello implements helloworld.GreeterServer
func (s *server) SayHello(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
        return &amp;pb.HelloReply{Message: "Hello " + in.Name}, nil
}

func main() {
        cert, err := tls.LoadX509KeyPair("./server.pem", "./server.key")
        if err != nil {
                log.Fatalf("failed to load key pair: %s", err)
        }
        lis, err := net.Listen("tcp", port)
        if err != nil {
                log.Fatalf("failed to listen: %v", err)
        }
        opts := []grpc.ServerOption{
                // The following grpc.ServerOption adds an interceptor for all unary
                // RPCs. To configure an interceptor for streaming RPCs, see:
                // https://godoc.org/google.golang.org/grpc#StreamInterceptor
                grpc.UnaryInterceptor(ensureValidToken),
                // Enable TLS for all incoming connections.
                grpc.Creds(credentials.NewServerTLSFromCert(&amp;cert)),
        }
        s := grpc.NewServer(opts...)
        pb.RegisterGreeterServer(s, &amp;server{})
        // Register reflection service on gRPC server.
        reflection.Register(s)
        if err := s.Serve(lis); err != nil {
                log.Fatalf("failed to serve: %v", err)
        }
}

// valid validates the authorization.
func valid(authorization []string) bool {
        if len(authorization) &lt; 1 {
                return false
        }
        token := strings.TrimPrefix(authorization[0], "Bearer ")
        // Perform the token validation here. For the sake of this example, the code
        // here forgoes any of the usual OAuth2 token validation and instead checks
        // for a token matching an arbitrary string.
        if token != "some-secret-token" {
                return false
        }
        return true
}

// ensureValidToken ensures a valid token exists within a request's metadata. If
// the token is missing or invalid, the interceptor blocks execution of the
// handler and returns an error. Otherwise, the interceptor invokes the unary
// handler.
func ensureValidToken(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
        md, ok := metadata.FromIncomingContext(ctx)
        if !ok {
                return nil, errMissingMetadata
        }
        // The keys within metadata.MD are normalized to lowercase.
        // See: https://godoc.org/google.golang.org/grpc/metadata#New
        if !valid(md["authorization"]) {
                return nil, errInvalidToken
        }
        // Continue execution of handler after ensuring a valid token.
        return handler(ctx, req)
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li><li style="color: rgb(153, 153, 153);">38</li><li style="color: rgb(153, 153, 153);">39</li><li style="color: rgb(153, 153, 153);">40</li><li style="color: rgb(153, 153, 153);">41</li><li style="color: rgb(153, 153, 153);">42</li><li style="color: rgb(153, 153, 153);">43</li><li style="color: rgb(153, 153, 153);">44</li><li style="color: rgb(153, 153, 153);">45</li><li style="color: rgb(153, 153, 153);">46</li><li style="color: rgb(153, 153, 153);">47</li><li style="color: rgb(153, 153, 153);">48</li><li style="color: rgb(153, 153, 153);">49</li><li style="color: rgb(153, 153, 153);">50</li><li style="color: rgb(153, 153, 153);">51</li><li style="color: rgb(153, 153, 153);">52</li><li style="color: rgb(153, 153, 153);">53</li><li style="color: rgb(153, 153, 153);">54</li><li style="color: rgb(153, 153, 153);">55</li><li style="color: rgb(153, 153, 153);">56</li><li style="color: rgb(153, 153, 153);">57</li><li style="color: rgb(153, 153, 153);">58</li><li style="color: rgb(153, 153, 153);">59</li><li style="color: rgb(153, 153, 153);">60</li><li style="color: rgb(153, 153, 153);">61</li><li style="color: rgb(153, 153, 153);">62</li><li style="color: rgb(153, 153, 153);">63</li><li style="color: rgb(153, 153, 153);">64</li><li style="color: rgb(153, 153, 153);">65</li><li style="color: rgb(153, 153, 153);">66</li><li style="color: rgb(153, 153, 153);">67</li><li style="color: rgb(153, 153, 153);">68</li><li style="color: rgb(153, 153, 153);">69</li><li style="color: rgb(153, 153, 153);">70</li><li style="color: rgb(153, 153, 153);">71</li><li style="color: rgb(153, 153, 153);">72</li><li style="color: rgb(153, 153, 153);">73</li><li style="color: rgb(153, 153, 153);">74</li><li style="color: rgb(153, 153, 153);">75</li><li style="color: rgb(153, 153, 153);">76</li><li style="color: rgb(153, 153, 153);">77</li><li style="color: rgb(153, 153, 153);">78</li><li style="color: rgb(153, 153, 153);">79</li><li style="color: rgb(153, 153, 153);">80</li><li style="color: rgb(153, 153, 153);">81</li><li style="color: rgb(153, 153, 153);">82</li><li style="color: rgb(153, 153, 153);">83</li><li style="color: rgb(153, 153, 153);">84</li><li style="color: rgb(153, 153, 153);">85</li><li style="color: rgb(153, 153, 153);">86</li><li style="color: rgb(153, 153, 153);">87</li><li style="color: rgb(153, 153, 153);">88</li><li style="color: rgb(153, 153, 153);">89</li><li style="color: rgb(153, 153, 153);">90</li><li style="color: rgb(153, 153, 153);">91</li><li style="color: rgb(153, 153, 153);">92</li><li style="color: rgb(153, 153, 153);">93</li></ul></pre>
<h4><a id="_clientgo_648" target="_blank"></a>改写 client.go</h4>
<pre class="prettyprint"><code class="prism language-golang has-numbering" onclick="mdcp.copyCode(event)">package main

import (
        "context"
        "crypto/tls"
        "log"
        "os"
        "time"

        "golang.org/x/oauth2"
        "google.golang.org/grpc"
        "google.golang.org/grpc/credentials"
        "google.golang.org/grpc/credentials/oauth"
        pb "./output/github.com/grpc/example/helloworld"
)

const (
        address     = "localhost:50051"
        defaultName = "world"
)

func main() {
        perRPC := oauth.NewOauthAccess(fetchToken())
        opts := []grpc.DialOption{
                // In addition to the following grpc.DialOption, callers may also use
                // the grpc.CallOption grpc.PerRPCCredentials with the RPC invocation
                // itself.
                // See: https://godoc.org/google.golang.org/grpc#PerRPCCredentials
                grpc.WithPerRPCCredentials(perRPC),
                // oauth.NewOauthAccess requires the configuration of transport
                // credentials.
                grpc.WithTransportCredentials(
                        credentials.NewTLS(&amp;tls.Config{InsecureSkipVerify: true}),
                ),
        }
        // Set up a connection to the server.
        conn, err := grpc.Dial(address, opts...)
        if err != nil {
                log.Fatalf("did not connect: %v", err)
        }
        defer conn.Close()
        c := pb.NewGreeterClient(conn)

        // Contact the server and print out its response.
        name := defaultName
        if len(os.Args) &gt; 1 {
                name = os.Args[1]
        }
        ctx, cancel := context.WithTimeout(context.Background(), time.Second)
        defer cancel()
        r, err := c.SayHello(ctx, &amp;pb.HelloRequest{Name: name})
        if err != nil {
                log.Fatalf("could not greet: %v", err)
        }
        log.Printf("Greeting: %s", r.Message)
}

// fetchToken simulates a token lookup and omits the details of proper token
// acquisition. For examples of how to acquire an OAuth2 token, see:
// https://godoc.org/golang.org/x/oauth2
func fetchToken() *oauth2.Token {
        return &amp;oauth2.Token{
                AccessToken: "some-secret-token",
        }
}
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li><li style="color: rgb(153, 153, 153);">7</li><li style="color: rgb(153, 153, 153);">8</li><li style="color: rgb(153, 153, 153);">9</li><li style="color: rgb(153, 153, 153);">10</li><li style="color: rgb(153, 153, 153);">11</li><li style="color: rgb(153, 153, 153);">12</li><li style="color: rgb(153, 153, 153);">13</li><li style="color: rgb(153, 153, 153);">14</li><li style="color: rgb(153, 153, 153);">15</li><li style="color: rgb(153, 153, 153);">16</li><li style="color: rgb(153, 153, 153);">17</li><li style="color: rgb(153, 153, 153);">18</li><li style="color: rgb(153, 153, 153);">19</li><li style="color: rgb(153, 153, 153);">20</li><li style="color: rgb(153, 153, 153);">21</li><li style="color: rgb(153, 153, 153);">22</li><li style="color: rgb(153, 153, 153);">23</li><li style="color: rgb(153, 153, 153);">24</li><li style="color: rgb(153, 153, 153);">25</li><li style="color: rgb(153, 153, 153);">26</li><li style="color: rgb(153, 153, 153);">27</li><li style="color: rgb(153, 153, 153);">28</li><li style="color: rgb(153, 153, 153);">29</li><li style="color: rgb(153, 153, 153);">30</li><li style="color: rgb(153, 153, 153);">31</li><li style="color: rgb(153, 153, 153);">32</li><li style="color: rgb(153, 153, 153);">33</li><li style="color: rgb(153, 153, 153);">34</li><li style="color: rgb(153, 153, 153);">35</li><li style="color: rgb(153, 153, 153);">36</li><li style="color: rgb(153, 153, 153);">37</li><li style="color: rgb(153, 153, 153);">38</li><li style="color: rgb(153, 153, 153);">39</li><li style="color: rgb(153, 153, 153);">40</li><li style="color: rgb(153, 153, 153);">41</li><li style="color: rgb(153, 153, 153);">42</li><li style="color: rgb(153, 153, 153);">43</li><li style="color: rgb(153, 153, 153);">44</li><li style="color: rgb(153, 153, 153);">45</li><li style="color: rgb(153, 153, 153);">46</li><li style="color: rgb(153, 153, 153);">47</li><li style="color: rgb(153, 153, 153);">48</li><li style="color: rgb(153, 153, 153);">49</li><li style="color: rgb(153, 153, 153);">50</li><li style="color: rgb(153, 153, 153);">51</li><li style="color: rgb(153, 153, 153);">52</li><li style="color: rgb(153, 153, 153);">53</li><li style="color: rgb(153, 153, 153);">54</li><li style="color: rgb(153, 153, 153);">55</li><li style="color: rgb(153, 153, 153);">56</li><li style="color: rgb(153, 153, 153);">57</li><li style="color: rgb(153, 153, 153);">58</li><li style="color: rgb(153, 153, 153);">59</li><li style="color: rgb(153, 153, 153);">60</li><li style="color: rgb(153, 153, 153);">61</li><li style="color: rgb(153, 153, 153);">62</li><li style="color: rgb(153, 153, 153);">63</li><li style="color: rgb(153, 153, 153);">64</li><li style="color: rgb(153, 153, 153);">65</li></ul></pre>
<p>由于 <code>golang.org/x/oauth2</code> 中依赖了 <code>cloud.google.com/go/compute/metadata</code>，其在 GitHub 上的 mirror 地址为 <code>github.com/googleapis/google-cloud-go</code>，于是我们需要按照之前的方式安装该依赖。</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ <span class="token function">mkdir</span> -p <span class="token variable">${GOPATH}</span>/src/cloud.google.com/
$ <span class="token function">wget</span> https://github.com/googleapis/google-cloud-go/archive/master.tar.gz -O <span class="token variable">${GOPATH}</span>/src/cloud.google.com/go.tar.gz
$ <span class="token function">cd</span> <span class="token variable">${GOPATH}</span>/src/cloud.google.com/ <span class="token operator">&amp;&amp;</span> <span class="token function">tar</span> zxvf go.tar.gz <span class="token operator">&amp;&amp;</span> <span class="token function">mv</span> google-cloud-go-master go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li></ul></pre>
<h3><a name="t12"></a><a id="_gRPC__726" target="_blank"></a>运行 gRPC 服务</h3>
<p>打开两个会话窗口，在其中之一执行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go run server.go
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<p>在另一个会话窗口运行：</p>
<pre class="prettyprint"><code class="prism language-bash has-numbering" onclick="mdcp.copyCode(event)">$ go run client.go oauth2_tls_gRPC
2018/12/09 21:27:56 Greeting: Hello oauth2_tls_gRPC
<div class="hljs-button {2}" data-title="复制"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li></ul></pre>
<p>自此一个安全的 gRPC 服务就搭建起来了。</p>

            </div>