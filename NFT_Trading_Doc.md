
# NFT 订单撮合与执行系统 - 技术文档

## 1. 项目简介
该项目实现了一个基于 EIP-712 签名验证的 NFT 交易撮合系统，支持 ERC-721 资产的挂单、匹配和执行。
系统由三个核心合约组成：
- **NFTOrderManager**：订单管理与撮合逻辑
- **EIP712**：用于结构化数据签名与验证
- **OrderStruct**：订单数据结构定义

该系统支持透明代理模式（Transparent Proxy），可通过 OpenZeppelin Upgrades 实现合约升级。

---

## 2. 核心合约说明

### 2.1 NFTOrderManager.sol
负责订单的创建、匹配、执行，并与 ExecutionDelegate 合约交互完成 NFT 资产的转移。
主要功能：
- 订单上链与撮合
- EIP-712 签名验证
- 调用 ExecutionDelegate 执行资产转移
- 检查 MatchingPolicy 白名单

### 2.2 EIP712.sol
实现 EIP-712 规范的结构化数据哈希与签名验证。
- `DOMAIN_SEPARATOR`：EIP-712 域分隔符
- `hashOrder`：对订单进行结构化哈希
- `verify`：验证订单签名有效性

### 2.3 OrderStruct.sol
定义订单结构体及相关枚举类型：
- `Order`：包含交易双方、NFT 信息、价格、时间戳、签名等
- `AssetType`：资产类型枚举（ERC721、ERC1155 等）
- `Side`：订单方向（买单 / 卖单）

---

## 3. 数据结构与枚举

### Order
| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `trader` | address | 订单创建者地址 |
| `side` | uint8 | 0=Sell, 1=Buy |
| `matchingPolicy` | address | 匹配策略合约地址 |
| `nftContract` | address | NFT 合约地址 |
| `tokenId` | uint256 | NFT 代币 ID |
| `amount` | uint256 | 数量（ERC1155 可用） |
| `price` | uint256 | 价格（单位 Wei） |
| `listingTime` | uint256 | 挂单时间戳 |
| `expirationTime` | uint256 | 过期时间戳 |
| `createAT` | uint256 | 创建时间（撮合比较用） |
| `v, r, s` | bytes / uint8 | 签名参数 |

### AssetType 枚举
```solidity
enum AssetType {
    ERC721,
    ERC1155
}
```

---

## 4. 核心方法说明

### `createOrder(Order calldata order)`
创建新订单，需附带签名，存储在链上。

### `matchOrders(Order calldata sell, Order calldata buy)`
撮合买单和卖单：
1. 检查 MatchingPolicy 白名单
2. 验证签名有效性
3. 调用 ExecutionDelegate 执行转移

### `cancelOrder(bytes32 orderHash)`
取消指定订单。

### `isPolicyWhitelisted(address policy)`
检查匹配策略是否在白名单中。

---

## 5. 交互流程

```mermaid
sequenceDiagram
    participant User
    participant NFTOrderManager
    participant ExecutionDelegate
    participant ERC721

    User->>NFTOrderManager: 授权 NFTOrderManager 代币转移
    User->>NFTOrderManager: 提交订单（签名）
    NFTOrderManager->>NFTOrderManager: 验证签名 & 匹配订单
    NFTOrderManager->>ExecutionDelegate: 调用 transferERC721()
    ExecutionDelegate->>ERC721: safeTransferFrom(from, to, tokenId)
    ERC721-->>ExecutionDelegate: 转账成功事件
    ExecutionDelegate-->>NFTOrderManager: 返回执行结果
    NFTOrderManager-->>User: 撮合完成
```

---

## 6. 注意事项
- 用户必须授权 **ExecutionDelegate** 才能完成 NFT 转移（即使已授权 NFTOrderManager）
- MatchingPolicy 必须在白名单中，否则撮合会失败
- 系统运行在透明代理模式下，升级时需保留存储布局

