# 汇编语言
### mload
从指定的内存地址读取32字节（256）的数据，并压入栈顶
```
 let memPointer := mload(0x40)
```
EVM规定 0X40 位置存着“空闲内存的起始地址”。
memPointer 可以安全存储数据的地方

### calldataload()
直接从calldata中指定的偏移量读取32字节数据，并压入栈顶
```
calldataload(offset)
```
从calldata的offset位置开始，读取32字节的数据
若offset超出calldata的实际长度，超出部分会被视为0

##### ·关键特性
1、calldata 无法被修改，长度开始便固定，只能读取，与memory不同
2、gas成本低

### add
取出栈顶元素，计算它们的和，压回栈顶
```
let result := add(a,b)
```
等价于
```
push a;
push b;
add;
pop result;
```
#### ·关键特性
1、add处理的是无符号整数
2、a+b若超过256位，仅保留256位作为结果，不会报错
```
push 0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff  // 2^256 - 1
push   1                                                                   // 1
add                                                                      // 结果为 0（溢出后截断）
```
3、gas成本很低，仅仅消耗3gas

### mul
取出栈顶两元素，计算它们的乘积。压回栈顶
#### ·关键特性
1、无符号运算
2、溢出静默 ：乘积超过256位，仅保留256位
3、gas成本，消耗5gas

```
  let order_location := calldataload(add(executions.offset, mul(i, 0x20)))
```
executions.offset 数组在calldata中的起始偏移地址
获取数组元素在calldata的32位数据
（在复杂数据中，如结构体，calldata中存储的是偏移量）
如
```
                let order_location := calldataload(add(executions.offset, mul(i, 0x20)))
                let order_pointer := add(executions.offset, order_location)
```
order_location 是得到的结构体数组这个元素在calldata的偏移量
order_pointer 再通过加上偏移量获取实际的数据

### sub
取出栈顶两元素，做减法，压回栈顶

### mstore 
向内存（memory）写入数据，将一个256位的值写入内存
（mstore）写入的是完整的32字节数据，内存地址有数据也会被完全覆盖

执行流程：
1.从栈顶弹出两个值，一个是内存地址（offsert,字节单位），第二个是要写入的值
2.从内存的offset位置开始， 连续写入32字节，将value按字节拆分写入
3.操作完成后，栈顶两个元素被消耗（栈深度-2），无返回值

#### 关键特性
1、内存自动扩展：若写入的offset超过当前已使用的范围，EVM会自动扩展内存，按256位的倍数扩展。但扩展会消耗额外的gas
2、32字节自动对齐：mstore总是会写入32位。若不足32位会自动在高位补0，
例如：写入0x12 s实际内存会存储 0x000...0012（共 32 字节）
3、覆盖写入：若offset位置有数据，会直接覆盖，不会追加

EVM中还有个类似的  ，mstore8 
两者核心区别就是写入长度，mstore8hi只写1字节

### calldatacopy
从 calldata 指定位置复制一段连续的字节数据到内存的指定位置。复制长度自定
caldatacopy是三操作数指定
1、栈顶弹出3个值
    mem_offset：内存中的目标起始位置（复制到内存的位置）
    calldata_offset:calldata中的源起始位置（从calldata的该位置开始复制）
    length:复制的长度
2、从 calldata 的 calldata_offset 位置开始，复制 length 字节的数据，写入内存的 mem_offset 位置。
3、操作完成后，栈顶的三个元素被消耗（栈深度-3）无返回值

关键特性：
1、边界处理：calldata_offset+length超过calldata总长度，超出部分以9填充
2、内存自动扩展，memory超出已分配范围，EVM会自动扩展
3、length为0,不执行操作
4、gas成本：每复制32字节 消耗3gas，不足32也算3gas

### delegatecall
保留调用者的上下文（如 msg.sander,msg.value和存储storage）执行另一个合约的代码

多操作数指令。
```
[gas, target, inputOffset, inputSize, outputOffset, outputSize]
```
参数说明
gas:分配给本次调用的gas
target:被调用的目标合约地址
inputOffset:内存中输入数据（调用参数，按ABI编码）的起始偏移量
inputSize：输入的字节数据长度 
outputOffset:内存中存储返回数据的起始偏移量
outputsize:期望返回数据的字节长度（超出部分会截断）

执行流程：
1、从栈顶抛出上述6个参数
2、以当前合约的上下文执行target合约中与输入数据匹配的函数代码
3、执行成功时，将返回值写入内存的outputOffset位置，并向栈压入1(成功)，失败则是0

```
let result := delegatecall(gas(),address(),memPointer,add(size,0x04),0,0)
```
gas()：剩余的所有gas
address():当前合约地址
memPointer: 内存里的执行指令
add(size,0x04)传参数据的字节长度+函数选择器
最后两个0表示不接收返回数据

### 案例分析
```
assembly {
                let memPointer := mload(0x40)

                let order_location := calldataload(add(executions.offset, mul(i, 0x20)))
                let order_pointer := add(executions.offset, order_location)

                let size
                switch eq(add(i, 0x01), executionsLength)
                case 1 {
                    size := sub(calldatasize(), order_pointer)
                }
                default {
                    let next_order_location := calldataload(add(executions.offset, mul(add(i, 0x01), 0x20)))
                    let next_order_pointer := add(executions.offset, next_order_location)
                    size := sub(next_order_pointer, order_pointer)
                }

                mstore(memPointer, 0xe04d94ae00000000000000000000000000000000000000000000000000000000) // _execute
                calldatacopy(add(0x04, memPointer), order_pointer, size)
                // must be put in separate transaction to bypass failed executions
                // must be put in delegatecall to maintain the authorization from the caller
                let result := delegatecall(gas(), address(), memPointer, add(size, 0x04), 0, 0)
            }
```
1、先获取内存空余位置 memPoint
2、获取结构体存储在calldate数据在memory的地址偏移量 order_localtion
3、通过order_localtion 通过executions.offset+order_localtion得到内存地址
4、计算内存存储数据的字节长度 如果最后一个订单就是整个结构体的数据字节长度-这单个元素的数据起始地址 其他的就是获取下一个订单的calldata中的数据偏移量，通过offset + 下一个订单偏移量，减去这个订单的起点，得到数据字节大小
5、将函数选择器加入空余的内存地址
6、calldatacopy复制参数字节数据到函数选择器后面
7、delegatecall目标函数