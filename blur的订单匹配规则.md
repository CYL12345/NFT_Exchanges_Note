# blur的交易策略

### 数据结构
```
using EnumerableSet for EnumerableSet.AddressSet;
EnumerableSet.AddressSet private _whitelistedPolicies;
```
OpenZeppelin 的 EnumerableSet.AddressSet 存储白名单策略地址，这是一种高效的集合数据结构：
·确保地址唯一
·支持快速查询、添加、删除操作
·可枚举（查看所有白名单策略）

交易input : buy 和 sell
1、验证buy和sell的参数（order的参数和订单是否在取消列表内）
2、验证buy和sell的签名
（1）先验证订单是集合还是单独
    独立订单，将订单哈希转为EIR712格式哈希，再还原签名作对比
    集合订单，通过merkle树获得根节点，用根节点还原签名作对比


### 标准策略

#### StandardPolicyERC721 标准策略
比较买卖单建立时间，判断卖单和买单谁是挂单方，谁是吃单方，价格已挂单为准

### StandardPolicyERC721_1 Oracle标准
Oracle标准订单会有专门参数extraParams 如果有且第一个数据为"\x01"便是Orecle订单则需要Oracle签名，双重签名

### SafeCollectionBidPolicyERC721 
BID模式，买家对一个系列NFT出价，因此不会有卖单优先的情况，只能由卖家接受出价，这个模式不会校验tokenId