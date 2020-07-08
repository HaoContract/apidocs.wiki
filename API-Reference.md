### 接口列表 ###

| 种类 | 请求URL | method | 描述 | 验证 |
|----|----|----|----|----|
|钱包|[/v2/wallets](#post-v2wallets-创建钱包地址)| POST | 创建钱包地址  | Y |
|钱包|[/v2/wallets/batchCreate](#post-v2walletsbatchcreate-批量创建钱包地址)| POST | 批量创建钱包地址  | Y |
|钱包|[/v2/wallets/show](#post-v2walletsshow-通过uuid获取地址信息)| POST | 通过uuid获取地址信息  | Y |
|钱包|[/v1/wallets/deposits](#get-v1walletsdeposits-充值记录)| GET | 充值记录  | Y |
|钱包|[/v1/wallets/withdraw](#post-v1walletswithdraw-提币)| POST | 提币  | Y |
|钱包|[/v1/wallets/transaction](#get-v1walletstransaction-对账)| GET | 对账  | Y |

以下是接口描述的事例，请按照下列格式复制填写上述接口的具体描述信息：

#### POST /v2/wallets 创建钱包地址

注意
 - 钱包地址为异步生成，为增强用户体验，建议商户提前生成地址
 - 成功发送请求后，得到钱包地址唯一标识，即 uuid
 - 一定时间后(1分钟左右)，通过 uuid 获取具体地址

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 | | usdt/eth/ttusdt/tt/pala
| name | true | string | 地址名称 |
| desc | false | string | 地址描述 |

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 | | usdt/eth/ttusdt/tt/pala
| name | true | string | 地址名称 |
| desc | false | string | 地址描述 |
| uuid | true | string | 地址唯一标识 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": {
    "currency": "usdt",
    "name": "test",
    "desc": "test",
    "uuid": "9868e024-c166-4839-afcf-4149383a94c0"
  }
}
```

#### POST /v2/wallets/batchCreate 批量创建钱包地址

注意
 - 钱包地址为异步生成，为增强用户体验，建议商户提前生成地址
 - 成功发送请求后，得到钱包地址唯一标识，即 uuid
 - 一定时间后(1分钟左右)，通过 uuid 获取具体地址

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 | | usdt/eth/ttusdt/tt/pala
| quantity | true | integer | 数量 | 100 | 100/200/500/1000

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 | | usdt/eth/ttusdt/tt/pala
| quantity | true | integer | 数量 | 100 | 100/200/500/1000
| uuid | true | array | uuid集合 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": {
    "currency": "usdt",
    "quantity": "100",
    "uuid": [
      "fb0b3f63-4b1a-48d2-a433-fc2058251790",
      "58bad939-eaec-4a51-bad0-5480018cfb23",
      ...
      "25e4c10d-26cc-4e33-8f68-666aaae832db",
      "9029bc1c-5bbf-4c2b-becb-7292829e0fc5"
    ]
  }
}
```


#### POST /v2/wallets/show 通过uuid获取地址信息

注意
 - 通过 uuid 可获取异步生成的地址
 - 若 address 为 null，则表示地址正在生成中，请稍后等待再次获取，直至成功获取地址

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| uuid | true | string | 地址唯一标识 |

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 | | usdt/eth/ttusdt/tt/pala
| name | true | string | 地址名称 |
| desc | false | string | 地址描述 |
| uuid | true | string | 地址唯一标识 |
| address | true | null/string | 地址 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": {
    "currency": "usdt",
    "name": "test",
    "desc": "test",
    "uuid": "9868e024-c166-4839-afcf-4149383a94c0",
    "address": "0xe61c1c1fac38007b938ba5a5e4d0fb4965b540a1",
  }
}
```


#### GET /v1/wallets/deposits 充值记录
提示：
 - 商户可轮询该接口，查询旗下地址的充值记录
 - 每一笔充值记录有唯一的记录id
 - 商户需保存轮询的最新记录id，从而通过offset筛选后续充值记录，以免重复上账

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| currency | false | string | 筛选币种 | null | null/usdt/eth/ttusdt/tt/pala
| address | false | string | 筛选地址 | null |
| offset | false | int | 记录id筛选偏移量 | 0 | >= 0

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| id | true | int | 充值记录id | >=offset
| currency | true | string | 币种 |  | usdt/eth/ttusdt/tt/pala
| amount | true | float | 数量 |
| fee | true | float | 手续费 |
| from | true | string | 转出地址 |
| to | true | string | 转入地址 |
| status | true | int | 状态 | 1处理中，2成功，3失败 |
| hash | true | string | hash |
| created_at | true | datetime | 创建时间 |
| updated_at | true | datetime | 更新时间 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "id": 2094,
      "currency": "usdt",
      "amount": 2008.494252,
      "fee": 0,
      "from": "0x6748f50f686bfbca6fe8ad62b22228b87f31ff2b",
      "to": "0x8bd0d8b3bcb125136b99bde625c8a6a25714962e",
      "status": 2,
      "hash": "0x69d989acdf5a37282870a2fa2d23ab04ef3673b5f3b874a1a041f7b612b4ca32",
      "created_at": "2019-07-19 07:48:05"
      "created_at": "2019-07-19 07:48:05"
    },
    {
      "id": 2348,
      "currency": "usdt",
      "amount": 806.023004,
      "fee": 0,
      "from": "0x1062a747393198f70f71ec65a582423dba7e5ab3",
      "to": "0x8bd0d8b3bcb125136b99bde625c8a6a25714962e",
      "status": 2,
      "hash": "0x8249651e01eeb589646ca8e81f311019e2040db9840309b863c009aa6db65cdb",
      "created_at": "2019-07-22 09:49:09"
      "created_at": "2019-07-22 09:49:09"
    }
  ]
}
```


#### POST /v1/wallets/withdraw 提币
提示：
 - 提币为异步交易，成功发起请求后，返回 txid
 - 通过 txid 请求对账接口获取交易信息及交易状态
 - 入参 properties 为额外属性，主要用于平台安全校验机制，非必填，一般建议填写用户 uid，例：{"user_id": xxx}


请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| currency | true | string | 币种 |  | usdt/eth/ttusdt/tt/pala
| address | true | string | 提币地址 |
| amount | true | float | 提币数量 |
| properties | false | json | 额外属性 |

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| data | true | int | txid |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": 2099
}
```


#### GET /v1/wallets/transaction 对账

提示：
 - 通过该接口查询交易详细信息，多用于确认交易最终状态

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| txid | true | int | 平台记录ID |

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| id | true | int | 地址名称 |
| currency | true | string | 币种 |  | usdt/eth/ttusdt/tt/pala
| amount | true | float | 数量 |
| fee | true | float | 手续费 |
| from | true | string | 转出地址 |
| to | true | string | 转入地址 |
| status | true | int | 状态 | 1处理中，2成功，3失败 |
| hash | true | string | hash |
| created_at | true | datetime | 创建时间 |
| updated_at | true | datetime | 更新时间 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": {
    "id": 2094,
    "currency": "usdt",
    "amount": 2008.494252,
    "fee": 0,
    "from": "0x6748f50f686bfbca6fe8ad62b22228b87f31ff2b",
    "to": "0x8bd0d8b3bcb125136b99bde625c8a6a25714962e",
    "status": 2,
    "hash": "0x69d989acdf5a37282870a2fa2d23ab04ef3673b5f3b874a1a041f7b612b4ca32",
    "created_at": "2019-07-19 07:48:05"
    "created_at": "2019-07-19 07:48:05"
  }
}
```