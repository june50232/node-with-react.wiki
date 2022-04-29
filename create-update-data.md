
### terminal

```
$ node file.js
```

### create data

```
await collection.insertOne({
        email: "aaa@aaa.com",
        password: "aaa",
        level: 1
    })
```

### update data

```
    let result = await collection.updateOne({
        email: "aaa@aaa.com",    
    }, {
        $set: {
            password: "abc"
        }
    })

    let result2 = await collection.updateOne({
        level: 1,    
    }, {
        $set: {
            role: "reader"
        }
    })
```