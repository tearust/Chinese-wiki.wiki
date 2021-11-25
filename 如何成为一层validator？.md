# 概览
tea project 采用substrate开发，并使用Polkadot的npos共识。成为验证人的步骤有两步，和Poladot完全一致。

# 步骤一：获取session key 

运行命令：
```
curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933 
```

# 步骤二：将自己的账户与session key 绑定。


# 可参考资料

[Run a Validator (Polkadot)](https://wiki.polkadot.network/docs/maintain-guides-how-to-validate-polkadot)
