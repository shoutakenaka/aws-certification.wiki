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

# スタックポリシー
* スタックの更新保護機能。
* 意図しない更新で、リソースの中断や置き換えが発生するのを防ぐ。
* 特定のユーザーのみ更新を制限することはできない (Principal 自体は指定可能だが `*` しかサポートしていない)。
* スタック更新時、一時的にスタックポリシーを上書きして、保護対象のリソースを更新することが可能。
  * スタックポリシー自体は更新されない。あくまでも対象の更新処理の際に一時的にスタックポリシーが上書きされるだけ。
* スタックポリシーの更新は今のところマネージメントコンソールからはできない。CLI からは可能。
* スタックポリシーの削除は不可。制限をかけたくないなら全て Allow にするスタックポリシーを設定する。

## Syntax
```
{
  "Statement" : [
    {
      "Effect" : "Deny_or_Allow",
      "Action" : "update_actions",
      "Principal" : "*",
      "Resource" : "LogicalResourceId/resource_logical_ID",
      "Condition" : {
        "StringEquals_or_StringLike" : {
          "ResourceType" : [resource_type, ...]
        }
      }
    }  
  ]
}
```

## Reference
* [My sample template](https://github.com/shoutakenaka/aws-certification/tree/master/cfn/stack_policy)
* [スタックポリシーを使用する](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/best-practices.html#stackpolicy)
* [スタックのリソースが更新されないようにする](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/protect-stack-resources.html)
* [set-stack-policy](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/set-stack-policy.html)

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

# DependsOn
* 特定のリソースが作成されるまで、リソースの作成をブロックすることができる。
* スタックの更新時に、更新されたリソースに依存するリソースは自動的に更新される。
  * *自動的に更新* とは具体的に何が起こるのか？
  * 依存されている方のリソースが Replace で更新されても、後続のリソースが Replace されることはなかった
  * *AWS CloudFormation は自動更新されたリソースを一切変更しませんが、リソースにスタックポリシーが関連付けられている場合は、リソースの更新を許可される必要があります。*
  * 何もしないがスタックポリシーで更新が許可されている必要はあるということか？
  * 検証したが、そういうことでもない (更新されたリソースに依存するリソースの更新が Deny されていても、スタックの更新は成功した）
  * ドキュメントの間違いか？
* 削除は DependsOn の逆順になる (他のリソースに依存しているリソースから順に削除される)。

## Syntax
```
"DependsOn": 論理リソース ID | [論理リソース ID, ...]
```

## Reference
* [DependsOn 属性](http://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-attribute-dependson.html)