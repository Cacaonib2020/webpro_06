# webpro_06のページ遷移図

### じゃんけん関係
#### ページ遷移図
```mermaid
stateDiagram-v2
[*] --> /public/janken.html
/public/janken.html --> /janken:手を選択(1)
/janken --> /janken:手を選択(2)
```

#### (1)のパラメータ

パラメータ名 | 属性 | 内容 | 値
-|-|-|-
hand | text | ユーザの手 | グー/チョキ/パー
win | hidden | 勝利数 | 0
total | hidden | 対戦数 | 0

#### (2)のパラメータ

パラメータ名 | 属性 | 内容 | 値
-|-|-|-
hand | text | ユーザの手 | グー/チョキ/パー
win | hidden | 勝利数 | これまでの勝利数
total | hidden | 対戦数 | これまでの対戦数

## keiyo2 遷移図
```mermaid
stateDiagram-v2
  state "/keiyo2" as p1
  state "/keiyo2/:number" as p2
  state "/keiyo2/create" as p3
  state "/keiyo2/:number/edit" as p4
  state "/keiyo2/update/:number" as p5
  state "post /keiyo2" as p6
  state "/keiyo2/delete/:number" as p7
  p1 --> p2 : 詳細表示
  p1 --> p3 : 追加
  p3 --> p6
  p2 --> p1 : 駅一覧に戻る
  p2 --> p4 : 編集
  p2 --> p7 : 削除
  p4 --> p5
  p5 --> p1 : 送信
  p6 --> p1 : 送信
  p7 --> p1

```
