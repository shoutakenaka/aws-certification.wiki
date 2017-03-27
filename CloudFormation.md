# Mapping
* Key-Value ペアを定義して、Fn::FindInMap で値を取得することができる
* ユースケースとしては、リージョン名をキーにして、リージョンごとに挙動を分けるような場合 (AMI とか)。

```
Mappings:
  RegionMap:
    ap-northeast-1:
      Name: ami-56d4ad31
    us-west-2:
      Name: ami-a58d0dc5
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap ["RegionMap", !Ref "AWS::Region", "Name"]
```

## Reference
* [My sample template](https://github.com/shoutakenaka/aws-certification/blob/master/cfn/mapping/template.yml)
* [AWS Document > CloudFormation > Mappings](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html)

# DeletionPolicy
* スタック削除時にリソースをどうするのか制御するための属性。
* Retain を指定すればリソースが保持される。こちらはあらゆるリソースタイプに設定可。
* スナップショットをサポートしているリソース (RDS や EC2 Volume) では、Snapshot を指定してスナップショットを取ることもできる。

```
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-56d4ad31
      InstanceType: t2.micro
      SecurityGroups:
        - default
      KeyName: default
    DeletionPolicy: Retain
```

## Reference
* [My sample template](https://github.com/shoutakenaka/aws-certification/blob/master/cfn/deletion_policy/template.yml)
* [AWS Document > CloudFormation > DeletionPolicy 属性](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html)