
## 核心验证流程

Blur的交易验证机制在`_execute()`方法中实现，包含以下关键步骤： 
### 1. 订单哈希计算与参数验证

系统首先计算买卖订单的哈希值，并验证订单参数的有效性： 

订单哈希通过`_hashOrder()`方法生成，结合订单数据和用户的nonce值：

### 2. 签名验证机制

Blur支持两种主要的签名验证方式： 

#### User Authorization
- **单一签名（Single）**：直接对订单哈希进行签名验证
- **批量签名（Bulk）**：使用Merkle Tree技术，允许用户一次签名多个订单 

#### Oracle Authorization  
这是Blur的创新功能，实现免gas取消订单： 

当订单的`extraParams[0] = 0x01`时，需要Oracle签名验证，这使得用户可以通过链下方式取消订单而无需支付gas费用。 

### 3. 订单匹配验证

通过`_canMatchOrders()`方法验证买卖订单是否可以匹配： 

系统会检查：
- 交易策略是否在PolicyManager白名单中
- 调用相应的MatchingPolicy进行具体匹配验证

### 4. 状态管理与防重放

验证通过后，系统将订单标记为已完成，防止重复执行： 

`cancelledOrFilled`映射记录已取消或已完成的订单，`nonces`映射支持批量取消用户所有订单。 [10](#0-9) 

## 安全保护机制

### 重入攻击防护
使用`isInternal`标志和`setupExecution`修饰符防止重入攻击： (#0-10) 

### 访问控制
- `isOpen`开关控制交易的开启和关闭
- 区块高度限制（`blockRange`）确保Oracle签名的时效性 

## Notes

Blur的验证机制设计巧妙地结合了链上安全性和链下便利性。特别是Oracle Authorization机制，通过链下服务器控制签名生成，实现了免gas取消订单的创新功能，这是Blur相比OpenSea等传统NFT交易平台的重要优势。系统支持三种交易策略：StandardPolicyERC721（普通和oracle版本）以及SafeCollectionBidPolicyERC721，分别服务于不同的交易场景。

