该文档用于描述接口调用权限的申请及接口的具体描述信息


### 业务流程概要
1. 为客户生成资产地址（调用「创建/批量创建钱包地址」接口）
2. 充值：用户主动向资产地址转入资产
3. 商户可随时查询旗下用户的充值明细（调用「充值记录」接口）
4. 用户充入的资产会被自动归集到平台总账户，并自动提取到商户外部收款地址
5. 平台会为商户提供一个唯一的资产储值地址，商户可在该地址充预充值足量资产，以备用户提币
6. 提币：用户可随时发起提币，发起成功后，将由商户资产储值地址向该用户转入相应资产（调用「提币」接口）
7. 商户可随时查询用户提币的交易状态（调用「对账」接口）

#### 注意：
 - 测试环境仅模拟生产环境运行逻辑，以便商户快速熟悉流程并接入
 - 测试环境不会生成地址，地址以空字符串形式展示，以免接入阶段用户误充值造成资产损失


## [API Reference](https://github.com/HaoContract/apidocs/wiki/API-Reference)

 - [创建钱包地址](https://github.com/HaoContract/apidocs/wiki/API-Reference#post-v2wallets-创建钱包地址)
 - [批量创建钱包地址](https://github.com/HaoContract/apidocs/wiki/API-Reference#post-v2walletsbatchcreate-批量创建钱包地址)
 - [通过uuid获取地址信息](https://github.com/HaoContract/apidocs/wiki/API-Reference#post-v2walletsshow-通过uuid获取地址信息)
 - [充值记录](https://github.com/HaoContract/apidocs/wiki/API-Reference#get-v1walletsdeposits-充值记录)
 - [提币](https://github.com/HaoContract/apidocs/wiki/API-Reference#post-v1walletswithdraw-提币)
 - [对账](https://github.com/HaoContract/apidocs/wiki/API-Reference#get-v1walletstransaction-对账)


## [接入说明](https://github.com/HaoContract/apidocs/wiki/接入说明)

- [接入 URL](https://github.com/HaoContract/apidocs/wiki/接入说明#接入-url)
- [限频规则](https://github.com/HaoContract/apidocs/wiki/接入说明#限频规则)
- [签名认证](https://github.com/HaoContract/apidocs/wiki/接入说明#签名认证)
- [举例](https://github.com/HaoContract/apidocs/wiki/接入说明#举例)
- [请求格式](https://github.com/HaoContract/apidocs/wiki/接入说明#请求格式)
- [返回格式](https://github.com/HaoContract/apidocs/wiki/接入说明#返回格式)
- [错误信息](https://github.com/HaoContract/apidocs/wiki/接入说明#错误信息)