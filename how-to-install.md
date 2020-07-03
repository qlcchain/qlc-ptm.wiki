## 1.create keys

可以选择测试节点上安装java-sdk

```
apt-get install openjdk-11-jdk
```

也可以选择本地生成好了，将相关key文件放上去，节点上采用docker运行ptm，所以可以不用

```
java -jar ./tessera-app-0.10.4-app.jar -keygen -filename key
```

然后将对应的配置文件配置好，连同配置文件，keys一同拷贝到目标节点相应目录即可

## 2.start ptm

目标节点上修改好相关配置

然后通过docker启动ptm节点

```
 docker container run -p 9183:9183 -p 9182:9182 --name qlc-ptm -d -v /root/qlc-ptm/node1:/root/qlc-ptm/node1 qlcchain/ptm:latest java -jar /tessera/tessera-app.jar -configfile "/root/qlc-ptm/node1/confwithkeyfile.json"
```

然后注意放开ptm的监听端口 tcp 9183

监听docker日志可以

```
tail -f `docker inspect --format='{{.LogPath}}' qlc-ptm`
```



## 3.check and verify

首先验证ptm节点互通，check partyinfo

```
curl -X GET "http://localhost:9183/partyinfo" -H "Content-Type: application/json" 

{
    "url":"http://47.103.54.171:9183/",
    "peers":[
        {
            "url":"http://47.103.97.9:9183/",
            "lastContact":"2020-07-02T06:06:12.713081Z"
        },
        {
            "url":"http://47.103.54.171:9183/",
            "lastContact":"2020-07-02T06:06:13.131313Z"
        },
        {
            "url":"http://47.244.109.23:9183/",
            "lastContact":"2020-07-02T06:06:13.101947Z"
        }],
    "keys":[
        {
            "key":"yOyaePK13oekerSCajFsupcbw221v3f3ZXGqaoh90E4=",
            "url":"http://47.103.97.9:9183/"
        },
        {
            "key":"rQU6ZlBwAMc6ahczU6Tapi+5T5NPTa+6bq8fcBgM6hI=",
            "url":"http://47.103.54.171:9183/"
        },
        {
            "key":"p79rCabGofNRugYcRMoXFwaLQGbNhziqPtVMgpqC+Eo=",
            "url":"http://47.244.109.23:9183/"
        }]
}
```

验证，前置操作

### 3.1 create account

```
curl --request POST --url http://127.0.0.1:19735/  --header 'content-type: application/json'   --data '{
	"jsonrpc": "2.0",
	"id": 18,
	"method": "account_newAccounts",
	"params": [3]
}'
{"jsonrpc":"2.0","id":18,"result":[{
    "seed":"9a720180558e58e09847da45859635025d1cbcb37bedfb764be43aa504a30d73",  "privateKey":"065555094c9387bbd2f045c85259d3f3084fc5a2c4be87e678b48e760fea7d1667ed891b2aa5fec945126e1cd46c1339e3ab243986017bd5ae5e0257ee0f9e11",
    "publicKey":"67ed891b2aa5fec945126e1cd46c1339e3ab243986017bd5ae5e0257ee0f9e11",
    "address":"qlc_1szfj6fkobhys74j6uiwtjp38gh5oek5m3i3hhctwqi4czq1z9ijk5b4sa5m"
},
{
    "seed":"ce78a0b587139e06a071713b5b5171a6d1eb2f59671a224f8f08680a8ce00b2c", "privateKey":"a7da13a12442553e7c9e1169f6404630da3fd435e2f2d3e136a827d8e9bba9eb23a5fcf520037417621ee79224a87f3669fae70773e31f3f679f5ef377300ea7",
    "publicKey":"23a5fcf520037417621ee79224a87f3669fae70773e31f3f679f5ef377300ea7",
    "address":"qlc_1ax7zmtk11un4xj3xswk6kn9yfmbzdmigwz55wzph9tyyfum15o9uq71fu5j"
},
{
    "seed":"b048d66e3fe7030989d6d82dda79d3943f028232dba30c3bacccb24d07dab835",    "privateKey":"e2a9ff834f715639685bb4e00d15f396d540d7a8a70f2d8f201828dafcc46bc75a4c3836cde04d854c2b980c512fb53d015b7b185c1125c9366ea95375d5d309",
    "publicKey":"5a4c3836cde04d854c2b980c512fb53d015b7b185c1125c9366ea95375d5d309",
    "address":"qlc_1pke91ueur4fio84q81ec6qucha3dfxjiq1j6q6meuobcftxdnrb7pcu63on"
}]}
```

### 3.2 send token and active account

connect the endpoint

```
/root/go-qlc/build/gqlc --endpoint "ws://127.0.0.1:19736"
```



```
tx send --from 4c4abdd687fe3f2e2a947d1a29566a868e46431767402ef9a073ffd17f6bd2aabf86c83fb4bfb9f49b9b8fa593c8cf4128c9e21720c487565b52fc6640a9e8f3 --to qlc_1szfj6fkobhys74j6uiwtjp38gh5oek5m3i3hhctwqi4czq1z9ijk5b4sa5m --token QLC --amount 10000000000000
tx recv --priKey 065555094c9387bbd2f045c85259d3f3084fc5a2c4be87e678b48e760fea7d1667ed891b2aa5fec945126e1cd46c1339e3ab243986017bd5ae5e0257ee0f9e11 --hash 731cada798db1963b1583a7dae2ebdfec9a0af999815027c5ab9b5550c79d047

tx send --from 4c4abdd687fe3f2e2a947d1a29566a868e46431767402ef9a073ffd17f6bd2aabf86c83fb4bfb9f49b9b8fa593c8cf4128c9e21720c487565b52fc6640a9e8f3 --to qlc_1ax7zmtk11un4xj3xswk6kn9yfmbzdmigwz55wzph9tyyfum15o9uq71fu5j --token QLC --amount 10000000000000
tx recv --priKey a7da13a12442553e7c9e1169f6404630da3fd435e2f2d3e136a827d8e9bba9eb23a5fcf520037417621ee79224a87f3669fae70773e31f3f679f5ef377300ea7 --hash d290693a337a90137e9a7723d59470e0dbc720f01e5fc9f2d843105ec469abfa

tx send --from 4c4abdd687fe3f2e2a947d1a29566a868e46431767402ef9a073ffd17f6bd2aabf86c83fb4bfb9f49b9b8fa593c8cf4128c9e21720c487565b52fc6640a9e8f3 --to qlc_1pke91ueur4fio84q81ec6qucha3dfxjiq1j6q6meuobcftxdnrb7pcu63on --token QLC --amount 10000000000000
tx recv --priKey e2a9ff834f715639685bb4e00d15f396d540d7a8a70f2d8f201828dafcc46bc75a4c3836cde04d854c2b980c512fb53d015b7b185c1125c9366ea95375d5d309 --hash 6f8a0a6fab6ec7f2511ff272eb365c4cafed5020d0f6c5230b8e8eb20d599dd4
```

### 3.3 send privacy transaction

```
privacy  setDemoKV --priKey 065555094c9387bbd2f045c85259d3f3084fc5a2c4be87e678b48e760fea7d1667ed891b2aa5fec945126e1cd46c1339e3ab243986017bd5ae5e0257ee0f9e11 --privateFrom yOyaePK13oekerSCajFsupcbw221v3f3ZXGqaoh90E4= --privateFor rQU6ZlBwAMc6ahczU6Tapi+5T5NPTa+6bq8fcBgM6hI= --key 979to171 --value privacydata_979to171_888888888888888888999999999999999999

privacy getDemoKV --key 979to171



privacy  setDemoKV --priKey a7da13a12442553e7c9e1169f6404630da3fd435e2f2d3e136a827d8e9bba9eb23a5fcf520037417621ee79224a87f3669fae70773e31f3f679f5ef377300ea7 --privateFrom rQU6ZlBwAMc6ahczU6Tapi+5T5NPTa+6bq8fcBgM6hI= --privateFor yOyaePK13oekerSCajFsupcbw221v3f3ZXGqaoh90E4= --key 171to009 --value privacydata_171to009_177777777777777777777777000000000009

privacy getDemoKV --key 171to009



privacy  setDemoKV --priKey e2a9ff834f715639685bb4e00d15f396d540d7a8a70f2d8f201828dafcc46bc75a4c3836cde04d854c2b980c512fb53d015b7b185c1125c9366ea95375d5d309 --privateFrom p79rCabGofNRugYcRMoXFwaLQGbNhziqPtVMgpqC+Eo= --privateFor yOyaePK13oekerSCajFsupcbw221v3f3ZXGqaoh90E4= --key 023to009 --value privacydata_171to009_222222222223333333000000000009

privacy getDemoKV --key 023to009
```


