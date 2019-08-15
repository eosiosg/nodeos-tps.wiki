# nodeos-tps工具使用指南

1. 下载tps工具docker
```bash
docker pull dogonthetree/nodeos-tps:latest
```
1. 准备tps工具需要的信息
    1. 连接的目标节点信息: ip(或域名)，端口(例如：9876)
    1. chain_id，可通过cleos get info获取
       ![获取chain_id](https://user-images.githubusercontent.com/5662375/60793534-761a9580-a19a-11e9-9104-f871f217f475.png)
    1. 准备两个可以相互转账的测试账户以及私钥: nodeostps111、nodeostps112
        ```bash
        # url、createUser需要替换成自己网络的url和有创建账户权限的账户
        # 另外注意货币符号(现在写的是BOS)
        cleos -u 'url' system newaccount 'createUser' nodeostps111 EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV --stake-net '10.0000 BOS' --stake-cpu '10.0000 BOS' --buy-ram '10.0000 BOS'
        cleos -u 'url' system newaccount bpe nodeostps112 EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV --stake-net '10.0000 BOS' --stake-cpu '10.0000 BOS' --buy-ram '10.0000 BOS'
        ```
    1. 为测试账号抵押充分的cpu/net资源
        ```bash
        cleos -u 'url' system delegatebw 'createUser' nodeostps111 '100000.0000 BOS' '10000000.0000 BOS'
        cleos -u 'url' system delegatebw 'createUser' nodeostps112 '100000.0000 BOS' '10000000.0000 BOS'
        ```
    1. 为测试账号转一些币
        ```bash
        cleos -u 'url' push action eosio.token transfer '["createUser", "nodeostps111", "1000.0000 BOS", "Memo"]' -p 'createUser'@active
        cleos -u 'url' push action eosio.token transfer '["createUser", "nodeostps112", "1000.0000 BOS", "Memo"]' -p 'createUser'@active
        ```
    1. 测试一下转账是否能成功
        ```bash
        cleos -u 'url' push action eosio.token transfer '["nodeostps111", "nodeostps112", "0.0012 EOS", "Memo"]' -p nodeostps111@active
        ```
1. 生成配置文件，配置文件格式如下
    **注意：不要有空格，最后一行不要有回车**
    ```
    第一行:tps三个字母写死
    第二行:<chain_id>
    第三行:第一个测试转账的账户名
    第四行:第一个测试转账的账户私钥
    第五行:第二个测试转账的账户名
    第六行:第二个测试转账的账户私钥
    第七行:symbol (BOS/EOS/SYS ....)
    第八行:eosio.token
    第九行:每隔多少微秒发送一次transaction，例如5000表示每5毫秒发送一次
    第十行:每次发送的transaction数量
    第11行:peer节点的总个数，记为n
    接下来的2n行是peer列表，每一个peer占用两行:第一行是peer的域名，第二行是peer的端口
    ```
    举个例子：
    ```
    tps
    02ce5aa2a05e594cc3c041fc8989cf8ff4fd6efe828a23d7b3825d51b70fa2ed
    nodeostps111
    5KQwrPbwdL6PhXujxW37FSSQZ1JiwsKKkKKKKKkKKKKkkkkkkkk
    nodeostps112
    5KQwrPbwdL6PhXujxW37FSSQZ1JiwsKKkKKKKKkKKKKkkkkkkkk
    EOS
    eosio.token
    100000
    1
    10
    peer-boscore-lib-testnet-1-ali-ap-hongkongb-a.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-ap-jakartaa-bcd.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-ap-kualalumpura-efg.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-ap-munbaia-hij.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-ap-singaporeb-klm.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-eu-frankfurta-nop.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-eu-frankfurtb-qrs.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-us-siliconvalleya-tuv.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-us-virginiaa-wxy.keosd.io
    9876
    peer-boscore-lib-testnet-1-ali-us-virginiab-z.keosd.io
    9876
    ```

1. 使用nodeos-tps工具
     ```bash
    # <ip> <port> ip可以使用域名，ip+port连接的是p2p-peer-address
    # chain_id是前面cleos get info查询出来的
    # <user1> <private_key_of_user1> <user2> <private_key_of_user2> 分别是用于测试转账的用户和私钥
    # TokenName是货币名称(例如：BOS)
    # microseconds_interval表示每隔多少微秒发送一次transaction，例如：5000表示每隔5ms(毫秒)发送一次
    # count_for_each表示每次发送的数据量
    # 例如：5000 1 表示每个5ms发送1个transaction，即200TPS
    # 2500 1 表示每个2.5ms发送1个transaction，即400TPS
    docker run --net=host --name=tps -d dogonthetree/nodeos-tps:latest nodeos-tps <ip>  <port> <chain_id> <user1> <private_key_of_user1> <user2> <private_key_of_user2> <TokenName> eosio.token <microseconds_interval> <count_for_each>
    ```