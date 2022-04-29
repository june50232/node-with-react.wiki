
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

if update the same code again:

```
    console.log("符合篩選條件的資料數量：", result.matchedCount);
    console.log("實際完成更新的資料數量：", result.modifiedCount);

// 符合篩選條件的資料數量： 1
// 實際完成更新的資料數量： 0
```

remove the update role:

```
    let result3 = await collection.updateOne({
        level: 1,    
    }, {
        $unset: {
            role: "reader"
        }
    })

    console.log("符合篩選條件的資料數量3：", result3.matchedCount);
    console.log("實際完成更新的資料數量3：", result3.modifiedCount);
```