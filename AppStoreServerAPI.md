1.在[AppStoreConnect](https://appstoreconnect.apple.com/)即苹果后台创建[API key](https://developer.apple.com/documentation/appstoreserverapi/creating_api_keys_to_use_with_the_app_store_server_api)。
> Store your private keys in a secure place. Don’t share your keys, don’t store keys in a code repository, and don’t include keys in client-side code. If you suspect a private key is compromised, immediately revoke the key in App Store Connect. See [Revoking API Keys](https://developer.apple.com/documentation/appstoreconnectapi/revoking_api_keys) for details.

注意：这个key务必保存在一个安全的地方，不要添加到代码仓库里面去。<br>

- Select Users and Access, and then select the Keys tab.
- Select In-App Purchase under the Key Type.
- Click Generate API Key or the Add (+) button.
- Enter a name for the key. The name is for your reference only and isn’t part of the key itself.
- Click Generate.

> 具体路径就是：用户和访问 -> 密钥 -> App内购买项目。添加一个名称就可以加一个key，key只能下载一次，确认好了再点击下载按钮。

2.进行API请求需要构建一个[JWT Token](https://developer.apple.com/documentation/appstoreserverapi/generating_tokens_for_api_requests)
> JSON Web Token (JWT) is an open standard ([RFC 7519](https://tools.ietf.org/html/rfc7519)) that defines a way to securely transmit information. The App Store Server API requires a JWT to authorize each request you make to the API. You create the token, signing it with the private key you downloaded from App Store Connect.

用JWT Token的目的其实就是为了给每个请求进行授权

To generate a signed JWT:
- Create the JWT header.
- Create the JWT payload.
- Sign the JWT.

> 其实也就是三个部分的东西，header/payload/signature

header部分的字段有`alg`即加密算法，这里必须填`ES256`;`kid`即key id(在第一步生成的api key的地方查看); `typ`即类型，这里必须填`JWT`<br>
payload部分的字段有`iss`即Issuer(这个每个App Store Connect主体下有唯一一个这个值，在苹果后台的密钥界面查看即可);`iat`(token的生成时间UNIX time，单位是秒)；`exp`(token的过期时间和iat一样UNIX time，单位是秒); `aud`这里必须填appstoreconnnect-v1; `bid`即bundle id是你的应用包名。<br>
> 有一个点需要注意一下： 按官方文档的意思，exp和iat的间隔不能超过60分钟否则就是无效的，如果你设置的间隔超过了60分钟，会报401的未授权错误。

signature部分有很多第三方的开源库可以来操作，这里不再赘述。<br>

[生成使用AppStoreServerAPI的JWT的python示例](./code/AppStoreServerAPIConnect.py)
