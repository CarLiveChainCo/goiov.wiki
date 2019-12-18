参与或退出一条已有侧链 :
前提条件：加入iov   
参与：加入iov并同步区块数据后，通过eth.newSideChain(“appId”)加入对应侧链并开始同步侧链数据。
退出：通过eth.deleteSideChain(“appId”)命令退出该侧链。


发送交易 :

主链交易：

前提条件：1：解锁iov账号 2：并且账号拥有足够的iov支付转账金额和手续费（即便转账金额为0也会有少量手续费）
命令：eth.sendTransaction ( { from : " 本账号地址 " , to : " 目标地址 " , value : 转账金额 } )
实例：eth.sendTransaction ( { from : " 3ad3b536e7b1c297e4cffeac975e4f63fe4b62ab" , to :" c2f870b3ef81031fd502e6ad92b5dcb1db423dd3 " , value : web3.toWei ( 10 , ' ether ' ) } )
 

侧链交易：

前提条件：1：解锁iov账号 2：确认节点已参与该侧链 3：账号在该侧链有足够的token支付转账金额和手续费（即便转账金额为0也会有少量手续费）
命令：eth.sendTransaction ( { from : " 本账号地址 " , to : " 目标地址 " , value:转账金额 , appId : “appId”} )
实例：eth.sendTransaction ( { from : " 3ad3b536e7b1c297e4cffeac975e4f63fe4b62ab" , to : "c2f870b3ef81031fd502e6ad92b5dcb1db423dd3 " , value : web3.toWei ( 10 , ' ether ' )  , appId : “222”} )


4：投票 :
（每一条链投票选举出前21名矿工进行挖矿，在一条相同的链上，一个账号只能投一个地址，如果想更改投票需要先撤销投票）



主链投票：

前提条件：1：解锁iov账号。 2：投票账号拥有的iov数量不低于投票票数。3：投票票数不低于最小投票数。 4：被投人是候选人或者自己。
命令：eth.sendTransaction({from : "本账号地址" , to : "被投人地址" , value : 0,data : web3.toHex("ufo:1:event:vote : 投票票数 " ) } )
实例：eth.sendTransaction({from:"3ad3b536e7b1c297e4cffeac975e4f63fe4b62ab",to:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",value:0,data:web3.toHex("ufo:1:event:vote:10000000000000000000")})


主链投票撤销：

前提条件：1：解锁iov账号 2：投票账号投过票
命令：eth.sendTransaction({from : "本账号地址" , to : "本账号地址" , value:0,data:web3.toHex("ufo:1:event:cancel")})
实例：eth.sendTransaction({from:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",to:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",value:0,data:web3.toHex("ufo:1:event:cancel")})
 

侧链投票：

前提条件：1：解锁iov账号。 2：确认节点已参与该侧链。 3：投票账号拥有的侧链token不低于投票票数。4：投票票数不低于最小投票数。5：被投人是候选人或自己。
命令：eth.sendTransaction({from:"本账号地址",to:"被投人地址",value:0,data:web3.toHex("ufo:1:event:vote:投票票数") ,appId:目标侧链appId})
实例：eth.sendTransaction({from:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",to:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",value:0,data:web3.toHex("ufo:1:event:vote:10000000000000000000") ,appId:"68"})


侧链投票撤销：

前提条件：1：解锁iov账号 2：本账号投过票
命令：eth.sendTransaction({from : "本账号地址", to:"被投人地址" , value:0,data:web3.toHex("ufo:1:event:cancel") , appId : 目标侧链appId})
实例：eth.sendTransaction({from:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",to:"c2f870b3ef81031fd502e6ad92b5dcb1db423dd3",value:0,data:web3.toHex("ufo:1:event:cancel") ,appId:"12"})
 

5：参与挖矿 :
（参与挖矿需要抵押一定量的token，并通过所有参与者的投票票数决定谁可以成为矿工，每一个周期更新一次矿工列表）

主链挖矿：

前提条件：1：解锁iov账号 2：挖矿账号投票给自己的票数大于等于挖矿抵押金的要求
命令：miner.start()
 

主链挖矿停止：

命令：miner.stop()
 

侧链挖矿：

前提条件：1：解锁iov账号 2：确认节点已参与该侧链 3：挖矿账号投票给自己的票数大于等于挖矿抵押金的要求
命令：miner.sideMinerStart("appId")
实例：miner.sideMinerStart("222")
 

侧链挖矿停止：

命令：miner.stopSide(“appId”)
实例：miner.stopSide(“222”)


6：创建合约（侧链）:
1: 编写智能合约程序

2: 转为合约部署代码 ( 推荐使用 Browser-Solidity 转换 )

3: 在合约部署命令后加上appId

4: 发送创建合约命令

5: 创建成功

可选：

6: 参与该侧链开始同步侧链区块数据

7: 开始侧链挖矿

8: 为了侧链合约的扩展性，可以在侧链继续创建合约，但也仅限于该侧链的创建者

9: appId为1-100之间的侧链有特殊权限，主链矿工会在该链没有候选人和矿工的时候帮其挖矿，但一开

始需要侧链创建者自己挖矿并发送该链的撤销投票交易，才能将候选人清空。

10: 创建侧链后创世合约的地址可通过命令eth.getTransactionReceipt(appId)获得。


新增rpc接口
注：appId均为string类型

 

eth

 

1: 获取侧链账户余额

eth.getSideBalance(appId, addr)            

调用示例：

eth.getSideBalance( "1", eth.accounts[0])
 

2: 获取侧链区块

eth.getSideBlock(appId, blockNumber/blockHash)

调用示例：

eth.getSideBlock("1", 100)
eth.getSideBlock("1", "0x8fab96565acc8662347aa9f884e322a4261a0060b1bc0b98def6316f18fc0c8d")
 

3: 引入一条侧链

eth.newSideChain ( appid )         

调用示例：

eth.newSideChain ( "1" ) 
 

4: 删除本节点引入的某条侧链

eth.deleteSideChain ( appid )

调用示例：

eth.deleteSideChain ( "1" )
 

5: 获取所有侧链基本信息

eth.getAllApp()

调用示例：


eth.getAllApp()
 

6: 获取指定块的奖励情况

（矿工奖励，投票奖励。注：矿工奖励为总奖励的61.8%，可以和投票奖励叠加）

eth.getBlockRewards(blockNumber , appId)    //appId可不写，默认为主链

调用示例：



eth.getBlockRewards(1)
eth.getBlockRewards(1,"2")


7: 获取指定应用链的创世合约地址

eth.getContractAddrByAppId(appId) 

调用示例：



eth.getContractAddrByAppId("1")

eth.getContractAddrByAppId("1")


miner

 

1: 侧链开始挖矿

miner.SideMinerStart(appid)

调用示例：

miner.SideMinerStart ( "1" ) 
 

2: 停止侧链挖矿

miner.stopside(appid)

调用示例：

miner.stopside ( "1" )
 

alien

1: 获取侧链快照

alien.getSideSnapshot(appid)

调用示例：

alien.getSideSnapshot ( "1" )
输出以主链快照为例：
 alien.getSnapshot()
{
  Candidates: { //候选人对应的投票
    0x5240d8781c619c9a2c2593a649ac5cf72438d5cb: [{
        Candidate: "0x5240d8781c619c9a2c2593a649ac5cf72438d5cb",
        Stake: 10000000000000000000,
        Voter: "0x5240d8781c619c9a2c2593a649ac5cf72438d5cb"
    }]
  },
  LCRS: 1, //出块多少轮以后重新计算候选人的排名
  cancelers: {}, //撤销人及发起撤销的块号
  cancels: {}, //所有的撤销
  confirmedNumber: 2330,
  confirms: {
    2328: ["0xf49023f5de9d5d33e71eb85dc3439a5362998042"]
  },
  hash: "0x9a820e2bfa4bb22da64f0e0408133fe7028fb14ad099356479c4cd80729d5da7",
  headerTime: 1561103990,
  historyHash: ["..."],
  loopStartTime: 1554183425,
  number: 2333, //块号
  period: 3, //出块间隔
  proposals: {},
  punished: {
    0x5240d8781c619c9a2c2593a649ac5cf72438d5cb: 100368,
  },
  signers: ["0xf49023f5de9d5d33e71eb85dc3439a5362998042", "0xed2c690d6f9c801a0f96bb0e3019c3dcd8587249"], //矿工队列
  tally: { //得票
    0x5240d8781c619c9a2c2593a649ac5cf72438d5cb: 10000000000000000000
  },
  voters: { //投票人：发起投票的块号
    0x5240d8781c619c9a2c2593a649ac5cf72438d5cb: 0,
  },
  votes: { //所有投票
    0x5240d8781c619c9a2c2593a649ac5cf72438d5cb: {
      Candidate: "0x5240d8781c619c9a2c2593a649ac5cf72438d5cb",
      Stake: 10000000000000000000,
      Voter: "0x5240d8781c619c9a2c2593a649ac5cf72438d5cb"
    }
  }
}
 2: 仅获取主链个人的投票的信息

alien.getVote(addr)

调用示例：


alien.getVote ( eth.accounts[0] )
 3: 仅获取侧链个人的投票的信息

alien.getSideVote(addr，appid)

调用示例：


alien.getSideVote ( eth.accounts[0], "1" )
 4: 仅获取主链个人的冻结余额

alien.getFreezeBalance(addr)

调用示例：


alien.getFreezeBalance ( eth.accounts[0] )
 5: 仅获取侧链个人的投票的信息

alien.getSideFreezeBalance(addr，appid)

调用示例：


alien.getSideFreezeBalance ( eth.accounts[0], "1" )
 6: 仅获取主链个人的剩余冻结时间

alien.getRemainingFreezeTime(addr)

调用示例：


alien.getRemainingFreezeTime ( eth.accounts[0] )
 7: 仅获取侧链个人的剩余冻结时间

alien.getSideRemainingFreezeTime(addr，appid)

调用示例：


alien.getSideRemainingFreezeTime ( eth.accounts[0], "1" )
 8: 仅获取主链个人的得票

alien.getTally(addr)

调用示例：


alien.getTally ( eth.accounts[0] )
 9: 仅获取侧链个人的得票

alien.getSideTally(addr，appid)

调用示例：


alien.getSideTally ( eth.accounts[0], "1" )
 10: 获取主链矿工以及他们的得票

alien.getCandidatesAndTally()

调用示例：


alien.getCandidatesAndTally (  )
 11: 获取侧链矿工以及他们的得票

alien.getSideCandidatesAndTally(appid)

调用示例：


alien.getSideCandidatesAndTally ( "1" )