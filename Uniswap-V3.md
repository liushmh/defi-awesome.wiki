## 矿池的逻辑结构

v3 设定价格区间，可以选择不同的价格区间添加流动性

<img width="986" alt="Screen Shot 2022-04-13 at 8 48 30 PM" src="https://user-images.githubusercontent.com/4527891/163292495-fc9026eb-1338-4c7d-9c70-d29b1978961b.png">

左边的图 uniswap v2是从0到无穷大均匀分配  
中间的图 单个价格区间  
右边，给不同的区间添加流动性后产生的token分布  

下图为实际的ETH/USDC矿池  
<img width="825" alt="Screen Shot 2022-04-13 at 8 52 53 PM" src="https://user-images.githubusercontent.com/4527891/163292900-acd94b9c-2c29-4636-be0a-06bf634bb73d.png">

***

## 交易 swap  

### 价格是如何形成的  

先根据P，x，y 计算L，然后根据L 和 新的P计算 新的x 和 y， 两者之差就是交换的token数，delta x / delta y就是交换价格  
也可以通过计算delta P 来直接计算delta x 和delta y， 计算方法来自白皮书的6.13-6.16

<img width="1093" alt="Screen Shot 2022-04-13 at 10 36 32 PM" src="https://user-images.githubusercontent.com/4527891/163302778-6390f762-1bc4-4870-9176-825bdec4ffbd.png">


***

**此处来自白皮书6.13-6.16**  
<img width="562" alt="Screen Shot 2022-04-13 at 10 33 08 PM" src="https://user-images.githubusercontent.com/4527891/163302446-bf009d0e-f5fc-4611-b8fa-263c8deed67b.png">

https://atiselsts.github.io/pdfs/uniswap-v3-liquidity-math.pdf


***

### 交易流程  
<img width="1029" alt="Screen Shot 2022-04-13 at 9 33 56 PM" src="https://user-images.githubusercontent.com/4527891/163296502-52406abb-aff8-4e2b-a2de-263c058bfbb5.png">


## 如何挖矿

<img width="365" alt="Screen Shot 2022-04-13 at 10 19 50 PM" src="https://user-images.githubusercontent.com/4527891/163301046-efd132b8-e19e-431a-ae96-e44b6adb1640.png">

<img width="914" alt="Screen Shot 2022-04-13 at 10 45 55 PM" src="https://user-images.githubusercontent.com/4527891/163303678-5dc49990-67e6-45a7-882f-935608a80d41.png">

稳定币之间极端的区间  
<img width="672" alt="Screen Shot 2022-04-13 at 10 46 58 PM" src="https://user-images.githubusercontent.com/4527891/163303834-e05e35ed-8abd-40f2-8856-67ce724c7190.png">


***



## Price Oracle  
<img width="911" alt="Screen Shot 2022-04-13 at 10 49 08 PM" src="https://user-images.githubusercontent.com/4527891/163303996-49dabec9-c381-4386-8942-89884d5444d0.png">

## 可能的改进以及思考  
1. 大量资金实际上是闲置的
2. 正在交易区间的LP，如果要交易，如何定价？