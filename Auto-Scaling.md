# General Info
* 負荷に応じて EC2 インスタンスを上げ下げするサービス。

## Terms
### 起動設定
* Auto Scaling で何を立ち上げるのか決める設定
* EC2 インスタンス立ち上げ時に指定する項目とほぼ同じ

### Auto Scaling グループ
* インスタンスをどのくらい立ち上げるか、どのような条件でスケールイン・アウトするかを決める設定
* VPC、サブネットの指定はこっち

## Reference
* [Auto Scaling とは](http://docs.aws.amazon.com/ja_jp/autoscaling/latest/userguide/WhatIsAutoScaling.html)