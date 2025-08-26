# NFT 交易所大纲
### 1、NFT资产管理
NFT验证与登记：要支持主流的NFT标准，如ERC-721、ERC-1155等，对NFT进行唯一性验证和登记，包括NFT的合约地址、代币ID、所有者信息、元数据链接等
NFT托管机制：提供安全的NFT托管功能，交易过程中，卖家将NFT暂时托管到交易所合约，待交易完成后自动转移给买家，取消，则返回

#### 角色定义
```
VERIFIER_ROLE：拥有 NFT 官方验证权限，可标记 NFT 为可信状态。​
OPERATOR_ROLE：负责批量更新所有者等维护操作，属于运营角色。​
DEFAULT_ADMIN_ROLE：默认管理员角色，可分配其他角色权限。
```

#### 事件机制

```
NFTRegistered:记录NFT登记信息，包括NFT的核心数据
NFTVerified：NFT官方验证
NFTOwnerUpdated：所有者更新
NFTMetadataUpdate：记录NFT核心数据更新
ContractBlackList：NFT合约地址黑名单变更
ContractWriteList：NFT合约地址白名单变更
BatchRegistrationComplate：标记批量登记完成，统计登记数量
```