1、准备
一台云服务器,一个域名,并且域名泛解析解析到云服务器,此处我用的服务器的操作系统为CentOS7(amd64)
注：此处还要解析 @ 域名直接访问


2、安装环境
安装gcc和git（用于下载ngrok源码）
```
yum install gcc -y
yum install git -y
```

3、安装go语言环境
```
yum install -y mercurial git bzr subversion golang golang-pkg-windows-amd64 golang-pkg-windows-386
```

4、检查环境安装
```
git --version //( >= 1.7 )
go version
```

5、在服务器上搭建Ngrok服务
5.1.下载ngrok源码
```
git clone https://github.com/inconshreveable/ngrok.git
```

5.2.生成证书
```
cd ngrok

#abc.com这里修改为自己的域名
export NGROK_DOMAIN="abc.com"

openssl genrsa -out rootCA.key 2048

openssl req -x509 -new -nodes -key rootCA.key -subj "/CN=$NGROK_DOMAIN" -days 5000 -out rootCA.pem

openssl genrsa -out device.key 2048

openssl req -new -key device.key -subj "/CN=$NGROK_DOMAIN" -out device.csr

openssl x509 -req -in device.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out device.crt -days 5000
```

5.3.将新生成的证书替换，执行下面命令后 “y” 回车 一行一行执行代码！
```
cp rootCA.pem assets/client/tls/ngrokroot.crt

cp device.crt assets/server/tls/snakeoil.crt

cp device.key assets/server/tls/snakeoil.key
```

6、编译生成ngrokd（服务端）
```
GOOS=linux GOARCH=amd64 make release-server
```
​生成在~/ngrok/bin/目录中

7、编译生成ngrok（客户端）
```
GOOS=windows GOARCH=amd64 make release-client
```
​ 生成在~/ngrok/bin/windows_amd64/目录中

编译 linux 客户端
```
GOOS=linux GOARCH=amd64 make release-client 
```

编译 mac 客户端
```
GOOS=darwin GOARCH=amd64 make release-client
```

8、将~/ngrok/bin里对应系统的客户端下载到对应的机器上
window : ~/ngrok/bin/windows_amd64/ngrok.exe
linux : ~/ngrok/bin/windows_amd64/ngrok

9、在客户端执行脚本同级添加 ngrok.cfg文件
文件中输入：

```
server_addr: "abc.com:8083"
trust_host_root_certs: false
tunnels:
  http:
    subdomain: "www"
    proto:
      http: "80"
      
  https:
    subdomain: "www"
    proto:
      https: "443"
 
  ssh:
    remote_port: 2222
    proto:
      tcp: "22"

  mstsc:
        remote_port: 52222      
        proto:
         tcp: "192.168.0.107:3389"
```



