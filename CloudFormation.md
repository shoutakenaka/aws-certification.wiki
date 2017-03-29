# スタックの更新
* スタックの削除→作成を行わず、設定やリソースを変更する機能。
* 更新の方式として、**直接更新** と **変更セットの作成と実行** がある。
* 直接更新
  * すぐにデプロイされる。
* 変更セット
  * CloudFormation によってスタックに加えられる変更を事前に確認し、変更を適用するかどうかを判断できる。
* 直接更新でも内部的には変更セットが作られている。なぜ方式が２つに別れているのか謎。
* スタックのステータスが `UPDATE_IN_PROGRESS` の間はキャンセルできる（ロールバックされる）

## 更新動作
* 中断を伴わない更新
* 一時的な中断を伴う更新 (物理リソース ID は変わらない)
* 置換 (物理リソース ID が変わる)
* リソースのプロパティ毎に、これを変えたらどの更新動作になる、と定義されている

## Reference
* [AWS CloudFormation スタックの更新](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks.html)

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