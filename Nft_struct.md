# OrderStruct.sol 接口参数文档

## 枚举类型

### `enum AssetType`

* **ERC721** — 表示资产为 ERC-721 类型 NFT
* **ERC1155** — 表示资产为 ERC-1155 类型 NFT

### `enum SignatureVersion`

* **Single** — 单一订单签名验证
* **Bulk** — 批量订单签名验证

### `enum Side`

* **Sell** — 卖单
* **Buy** — 买单

---

## 结构体

### `struct Order`

| 字段               | 类型          | 说明                                     |
| ---------------- | ----------- | -------------------------------------- |
| `trader`         | `address`   | 下单用户地址                                 |
| `side`           | `Side`      | 订单方向（Sell/Buy）                         |
| `matchingPolicy` | `address`   | 匹配策略合约地址                               |
| `nftContract`    | `address`   | NFT 合约地址                               |
| `tokenId`        | `uint256`   | NFT 代币 ID                              |
| `AssetType`      | `AssetType` | NFT 类型（ERC721 / ERC1155）               |
| `amount`         | `uint256`   | 数量（ERC1155 可能大于 1，ERC721 固定为 1）        |
| `paymentToken`   | `address`   | 支付代币地址（如 ERC20 代币地址，或 0x0 表示 ETH）      |
| `price`          | `uint256`   | 价格（单位 wei）                             |
| `validUntil`     | `uint256`   | 订单有效期截止时间（时间戳）                         |
| `createAT`       | `uint256`   | 订单创建时间（时间戳）                            |
| `fees`           | `Fee[]`     | 费用数组                                   |
| `extraParams`    | `bytes`     | 额外数据（如果长度 > 0 且第一个元素是 1，则表示 oracle 授权） |
| `nonce`          | `uint256`   | 订单唯一随机数，防止重放攻击                         |

---

### `struct Input`

| 字段                 | 类型                 | 说明                                            |
| ------------------ | ------------------ | --------------------------------------------- |
| `order`            | `Order`            | 订单数据                                          |
| `v`                | `uint8`            | 签名参数 v                                        |
| `r`                | `bytes32`          | 签名参数 r                                        |
| `s`                | `bytes32`          | 签名参数 s                                        |
| `extraSignature`   | `bytes`            | 批量订单验证时的默克尔树路径节点（Oracle 校验时包含 Oracle 的签名 vrs） |
| `signatureVersion` | `SignatureVersion` | 签名版本（Single / Bulk）                           |
| `blockNumber`      | `uint256`          | 区块号（Oracle 校验时使用）                             |

---

### `struct Fee`

| 字段          | 类型        | 说明                       |
| ----------- | --------- | ------------------------ |
| `rate`      | `uint16`  | 费率（单位：万分比，例如 250 = 2.5%） |
| `recipient` | `address` | 收款地址                     |

---

