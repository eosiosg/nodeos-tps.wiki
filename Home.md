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