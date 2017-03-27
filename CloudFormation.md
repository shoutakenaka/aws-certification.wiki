# Mapping
* Key-Value ペアを定義して、Fn::FindInMap で値を取得することができる
* ユースケースとしては、リージョン名をキーにして、リージョンごとに挙動を分けるような場合 (AMI とか)。

```
Mappings: 
  Mapping01: 
    Key01: 
      Name: Value01
    Key02: 
      Name: Value02
    Key03: 
      Name: Value03
```

## Reference
* http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html