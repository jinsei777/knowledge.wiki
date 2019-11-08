# ベストプラクティス

* 可能な限り、**1分間隔**で EC2インスタンスのメトリクスをスケールする
  * 5分間隔だと応答時間が低速になる
  * 1分間隔だと追加料金が発生する
    * 詳細モニタリングを有効にする

# 参考URL
### Auto ScalingのTermination Policyを使いこなそう  
https://dev.classmethod.jp/cloud/aws/auto-scaling-termination-policy/