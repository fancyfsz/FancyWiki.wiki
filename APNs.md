苹果推送服务APNS 

Apple Push Notification Service

![APNs_1](./pic/APNs_1.jpg)



 可以简单把Provider理解为游戏服务器，APNS理解为苹果服务器，ClientApp理解为游戏客户端。

以下为更为详细的一个流程图：

![APNs_2](./pic/APNs_2.jpg)

`PEM` format which stands for *Privacy Enhanced Mail* is a Base64 encoded DER certificate.

生成PEM文件：

```shell
certP12FileName=$1
keyP12FileName=$2

openssl pkcs12 -clcerts -nokeys -out cert.pem -in $certP12FileName
openssl pkcs12 -nocerts -out key.pem -in $keyP12FileName
cat cert.pem key.pem > ck.pem
```

验证PEM文件：

```shell
openssl s_client -connect gateway.sandbox.push.apple.com:2195 -cert cert.pem -key key.pem
```

https://juejin.cn/post/6844903893592178696