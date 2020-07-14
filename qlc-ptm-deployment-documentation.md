## 1. Environmental description



```
3 nodes in 1 machines
-----------------------------------------------------------------------------------------

node1:

ip : 192.168.137.64
ports: 9181,9183

workpath:/home/qlcptm1

-----------------------------------------------------------------------------------------
node2:

ip : 192.168.137.64

ports: 9281,9283

workpath:/home/qlcptm2
-----------------------------------------------------------------------------------------

node3:

ip : 192.168.137.64

ports: 9381,9383

workpath:/home/qlcptm3

```

## 2.ptm node start command

```
start node1:
docker container run -p 9183:9183 -p 9181:9181 --name qlcptm1  -v /home/qlcptm1:/home/qlcptm1/ qlcchain/ptm:0.10.5 java -jar /tessera/tessera-app.jar -configfile "/home/qlcptm1/ptm.json" -o serverConfigs[0].serverAddress="http://127.0.0.1:9181" -o serverConfigs[0].bindingAddress="http://127.0.0.1:9181" -o serverConfigs[2].serverAddress="http://192.168.137.64:9183" -o serverConfigs[2].bindingAddress="http://192.168.137.64:9183" -o peer[0].url="http://192.168.137.64:9283" -o peer[1].url="http://192.168.137.64:9383"

start node2:
docker container run -p 9283:9283 -p 9281:9281 --name qlcptm2  -v /home/qlcptm2:/home/qlcptm2/ qlcchain/ptm:0.10.5 java -jar /tessera/tessera-app.jar -configfile "/home/qlcptm2/ptm.json" -o serverConfigs[0].serverAddress="http://127.0.0.1:9281" -o serverConfigs[0].bindingAddress="http://127.0.0.1:9281" -o serverConfigs[2].serverAddress="http://192.168.137.64:9283" -o serverConfigs[2].bindingAddress="http://192.168.137.64:9283" -o peer[0].url="http://192.168.137.64:9183" -o peer[1].url="http://192.168.137.64:9383"

start node3:
docker container run -p 9383:9383 -p 9381:9381 --name qlcptm3  -v /home/qlcptm3:/home/qlcptm3/ qlcchain/ptm:0.10.5 java -jar /tessera/tessera-app.jar -configfile "/home/qlcptm3/ptm.json" -o serverConfigs[0].serverAddress="http://127.0.0.1:9381" -o serverConfigs[0].bindingAddress="http://127.0.0.1:9381" -o serverConfigs[2].serverAddress="http://192.168.137.64:9383" -o serverConfigs[2].bindingAddress="http://192.168.137.64:9383" -o peer[0].url="http://192.168.137.64:9183" -o peer[1].url="http://192.168.137.64:9283"
```

Explanation of parameters:

serverConfigs

The possible server types are:

- `P2P` - ptm uses this server to communicate with other Transaction Managers (the URI for this server can be shared with other nodes to be used in their `peer` list - see below)
- `Q2T` - This server is used for communications between ptmand its corresponding Quorum node
- `ENCLAVE` - If using a remote enclave, this defines the connection details for the remote enclave server 
- `ThirdParty` - This server is used to expose certain Transaction Manager functionality to external services 

we use the serverconfig[0] as `ThirdParty` interface,and use the serverconfig[2] as `P2P` interface.

So we generally bind server[0] to internal and external addresses, and server[2] to bind addresses that can be accessed by external networks.

peer is configured to bind the p2p listening url of other nodes, so these ptm nodes can find each other through mutual discovery

## 3.verify

```
request:
curl -X GET "http://localhost:9183/partyinfo" -H "Content-Type: application/json" 

response:
{
    "url":"http://192.168.137.64:9183/",
    "peers":[
        {
            "url":"http://192.168.137.64:9383/",
            "lastContact":"2020-07-13T13:15:20.687191Z"
        },
        {
            "url":"http://192.168.137.64:9283/",
            "lastContact":"2020-07-13T13:15:23.084646Z"
        },
        {
            "url":"http://192.168.137.64:9183/",
            "lastContact":"2020-07-13T13:15:23.302752Z"
        }],
    "keys":[
        {
            "key":"frkDoxHPqS+WZ1tC+O+lQ6CngAmO+zS6I9OC+g4nURU=",
            "url":"http://192.168.137.64:9383/"
        },
        {
            "key":"NZYscFX2weM7whopyksBTWJ8drAyXa20F3hhxXk3+hA=",
            "url":"http://192.168.137.64:9183/"
        },
        {
            "key":"/BCUmbs1WeEhgkt6g4pLHMMBlwq0sR2vZmji4tMYICE=",
            "url":"http://192.168.137.64:9283/"
        }]
}
```

this response shows:

```
p2p-node1:
url : http://192.168.137.64:9183/
pubkey : "NZYscFX2weM7whopyksBTWJ8drAyXa20F3hhxXk3+hA="

p2p-node2:
url : http://192.168.137.64:9283/
pubkey : "BCUmbs1WeEhgkt6g4pLHMMBlwq0sR2vZmji4tMYICE="

p2p-node3:
url : http://192.168.137.64:9383/
pubkey : "frkDoxHPqS+WZ1tC+O+lQ6CngAmO+zS6I9OC+g4nURU="
```

## 4.qlc-node enable privacy

In qlc-node configure json

"privacy": {
                "enable": true,
                "ptmNode": "http://192.168.137.64:9383/"
        },

enable----false.    #disable the privacy module

​                 true.    #enable the privacy module

ptmNode--- the ptm-node url        #if the enable is true.