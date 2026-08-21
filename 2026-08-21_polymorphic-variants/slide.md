---
marp: true
theme: uncover
_class: lead
paginate: true
---

## 「多相バリアント」って知ってる？

yuki @lmdexpr
2026-08-21

---

<!-- header: "「多相バリアント」って知ってる？ @lmdexpr" --->
## 自己紹介

- Yuki Tajiri (@lmdexpr)
- M3 基盤開発チーム所属
- 明日は OCaml Meeting 2026 in Tokyo です！
- いま OCaml ってのがアツいらしい

---

「多相バリアント」

知ってる人〜 🙋

---

「多相な」 (Polymorphic)

「バリアント」 (Variant)

のことです

---

「多相性」 (Polymorphism)

知ってる人〜 🙋

---

「バリアント」 (Variant)

知ってる人〜 🙋

---

## 目次

1. 多相性とバリアントについておさらい
2. 「多相バリアント」を知る日
3. 実際どこで使えんねんって話

---

## 目次

1. **多相性とバリアントについておさらい**
2. 「多相バリアント」を知る日
3. 実際どこで使えんねんって話

---

まずはバリアント。

---

## バリアント (Variant)

> 多くのプログラムは**異種の値の混在した**集まりを扱う必要がある。
例えば、二分木のノードは葉もしくは二つの子を持った内部ノードである。
（中略）
この種のプログラミングをサポートする型理論的な機構が**バリアント型**である。

『型システム入門』より引用

---

## バリアント (Variant)

バリアント型は直和型（互いに素な合併）とも呼ばれます

例えば「A か B か C のどれか」を表す型です

---

## バリアントの例

```ocaml
type suit = Spade | Heart | Diamond | Club

type card = Num of int * suit | Jack of suit | Queen of suit | King of suit

let favorite = Num (1, Spade)
(* val favorite : card *)
```

- 宣言した型それぞれの値を持てる (合併)
- それぞれはラベル（型構築子）で区別される (互いに素)
- 多くの言語でそれっぽいものが使えるようになってきた

---

## 多相性 (Polymorphism)

> **多相性**という言葉は、プログラムの一部分を、異なる文脈では異なる型として用いることを可能にする各種の言語機能を指す

『型システム入門』より引用

---

## よく知られた多相性

- **パラメトリック多相**
  - `'a list -> int` みたいなやつ、ジェネリクス
- **アドホック多相**
  - 型ごとに実装を選ぶ、オーバーロードや型クラス
- **部分型多相**
  - `Dog` を `Animal` として使えるやつ
- 他にもいろいろ...

---

違うデータを同じ操作で扱えたり、

同じ操作のように見えて中身が変わったり、

一般化できる機能と思えば良い

---

ここまでがおさらいです。

---

## 目次

1. 多相性とバリアントについておさらい
2. **「多相バリアント」を知る日**
3. 実際どこで使えんねんって話

---

```ocaml
type suit = [ `Spade | `Heart | `Diamond | `Club ]
```

- 通常のバリアントのように大文字から始まる
- ただし、バッククオートがつく
- `[ ... ]` で囲む

---

## Q. これはコンパイルできる？

```ocaml
type suit = [ `Spade | `Heart | `Diamond | `Club ]

let favorite = `Num (1, `Spade)
```

`Num の型宣言がない 🤔

---

## A. 通ります。

```ocaml
type suit = [ `Spade | `Heart | `Diamond | `Club ]

let favorite = `Num (1, `Spade)
(* val favorite : [> `Num of int * [> `Spade ] ] *)
```

---

## こういうこともできる

```ocaml
type card = [ `Num of int | `Jack | `Queen | `King ]

type string_or_num = [ `Num of int | `String of string]

let get_num = function
  | `Num n -> n
  | _ -> failwith "error"
(* val get_num : [> `Num of 'a ] -> 'a = <fun> *)
```

- 構造でマッチするので `card`, `string_or_num` の両方の値に `get_num` が使える

---

## 多相バリアント

- バッククォート付きの型コンストラクタ `` `Spade ``
- 宣言なしで利用できる
- 型は「**どのタグを持ちうるか**」の集合で表現される
- 名前ではなく構造で型が決まる (structural typing)

---

## Q2. この型はどうなるでしょうか

```ocaml
let get_num = function
  | `Num n -> n
```

---

## Q2. この型はどうなるでしょうか

```ocaml
let get_num = function
  | `Num n -> n
(* val get_num : [< `Num of int ] -> int *)
```

さっきの `[>` と記号が違いますね。

---

## `[>` と `[<` の読み方

- ``[ `A | `B ] `` : `A` と `B` を含み、**それしかない**
  - 普通のバリアントにも近い
- ``[> `A | `B ]`` : **少なくとも** `A`, `B` を含む (下限)
  - 値を**作る**側。「タグが増えても構わない」
- ``[< `A | `B ]`` : **多くとも** `A`, `B` まで (上限)
  - 値を**使う**側。「これ以外が来たら困る」

---

## 合成できる

```ocaml
let f () = if ... then Error `Too_short else Ok ()
let g () = if ... then Error `Not_found else Ok ()

let h () =
  let* () = f () in
  let* () = g () in
  Ok ()
(* val h : unit -> (unit, [> `Not_found | `Too_short ]) result *)
```

---

## 目次

1. 多相性とバリアントについておさらい
2. 「多相バリアント」を知る日
3. **実際どこで使えんねんって話**

---

レイヤードアーキテクチャ、してますか〜

---

## レイヤードアーキテクチャでの
## エラーハンドリング

- domain: Domain のエラー型を定義
- usecase: Usecase のエラー型を定義
- adapter: DB エラー、IO エラー、色々な現実のエラー

---

## Java なら

- domain: Domain のエラー型・例外を定義
- usecase: Usecase のエラー型・例外を定義
  - Domain のエラー → Usecase のエラーに変換
- adapter: 
  - Usecase のエラーを 400/500 に振り分け
  - RuntimeException 
  - 投げっぱなしにしてエントリポイントでキャッチ → 500

---

## Scala なら

- domain: `Either[DomainError, _]`
- usecase: 
  - `Either[UsecaseError, _]` + 例外？
  - `Try[Either[DomainError, _]]` or `Future[Either[DomainError, _]]`
  - `Try[_]` or `Future[_]`
  - `Eff` とか……
- adapter:
  - Java 由来だと例外が飛んでたり
  - Scala ネイティブだとモナドだったり

---

## 層ごとに変換する場合

- メリット
  - どの層のエラーか区別がつく
  - エラーハンドル忘れがないか確認できる
- デメリット
  - (いちいち変換を書くのが) めんどい
  - (例外なのか型なのか) めんどい
  - (もうとにかく) めんどい

---

そこで「多相バリアント」ですよ

---

## 例: ブラックジャック

「カードを 1 枚引く」API を作ります。

- **domain**: 点数計算とルール判定
- **usecase**: ゲームを取ってきて、引いて、保存する
- **adapter**: DB を読み書きして、HTTP で返す

---

## domain

```ocaml
let hit (hand : card list) = function
  | [] -> Error `Deck_empty
  | head :: deck -> Ok ((head :: hand), deck)

(* score : card list -> int は定義済みとして *)
let judge hand =
  if score hand > 21 then `Bust else `Hit hand
(* val judge : card list -> [> `Bust | `Hit of card list ] = <fun> *)
```

- 山札切れはエラー
- バーストは失敗ではなくゲームの**正常な結果**なので、
  戻り値に**即席の直和**を作る（これも宣言不要）

---

## usecase

```ocaml
let hit_action
    ~(find_game : game_id -> (game, [> `Game_not_found ]) result)
    ~(save_game : game -> (unit, [> `Version_conflict ]) result)
    game_id =
  ...
```

- 「探す」「保存する」という操作**だけ**を引数で受け取る
- エラーは `[>` で「**少なくとも**これが起きる」と宣言
- つまり、集合は**まだ開いたまま**

---

## usecase: ただ連結する

```ocaml
let hit_action ~find_game ~save_game game_id =
  let* game = find_game game_id in              (* injected *)
  let* hand, deck = hit game.hand game.deck in  (* domain *)
  let* () = save_game { hand; deck } in         (* injected *)
  Ok (judge hand)                               (* domain *)
```

---

## 推論された型

```ocaml
val hit_action :
  find_game:(game_id ->
             (game,
              [> `Deck_empty | `Game_not_found | `Version_conflict ] as 'e)
             result) ->
  save_game:(game -> (unit, 'e) result) ->
  game_id -> ([> `Bust | `Hit of card list ], 'e) result
```

- 宣言したエラーと domain のエラーが**勝手に合流**しています
- DB の都合（IO エラーとか）は**どこにもありません**
- そして `'e` は**まだ開いています**

---

詰め替えを**楽にする**のではなく、

そもそも**要らなくする**。

---

🤔「現実の DB のエラーはどこへ？」

---

## adapter: 現実の DB

```ocaml
module Db : sig
  val get : game_id -> (game option, [> `IO_error ]) result
  val put : game -> (unit, [> `Version_conflict | `IO_error ]) result
end
```

`` `IO_error `` が出てきました。

usecase には**一度も出てこなかった**タグです。

---

## adapter: 実装を注入する

```ocaml
let find_game id =
  match Db.get id with
  | Ok (Some game)  -> Ok game
  | Ok None         -> Error `Game_not_found
  | Error `IO_error -> Error `IO_error
(* val find_game :
  game_id -> (game, [> `Game_not_found | `IO_error ]) result *)
```

宣言された `` `Game_not_found `` に**加えて**、
DB の都合 `` `IO_error `` もそのまま返せます。

`[>` で開いているから、**足せる**。

---

## adapter で推論された型

```ocaml
let handle game_id = hit_action ~find_game ~save_game:Db.put game_id
(* val handle :
  game_id ->
  ([> `Bust | `Hit of card list ],
   [> `Deck_empty | `Game_not_found | `IO_error | `Version_conflict ])
  result *)
```

usecase は一行も変わっていないのに、
`` `IO_error `` が**合流**しています。

---

エラーは**発生源**で宣言し、

**開いたまま**レイヤを貫通し、

**境界で一度だけ**閉じる。

---

## 境界で閉じる (wire)

```ocaml
type outcome = [ `Bust | `Hit of card list ]
type error =
  [ `Deck_empty | `Game_not_found | `IO_error | `Version_conflict ]
[@@deriving yojson_of, jsonschema]

let handle game_id : (outcome, error) result =
  hit_action ~find_game ~save_game:Db.put game_id
```

---

## 境界で閉じる (app)

HTTP status への写像も、端の一箇所だけ。

```ocaml
let to_http : (outcome, error) result -> int = function
  | Ok _                    -> 200
  | Error `Game_not_found   -> 404
  | Error `Version_conflict -> 409
  | Error `IO_error         -> 503
  | Error `Deck_empty       -> 422
```

途中の層は、エラーの中身を何も知らなくていい。

---

## そして、網羅性チェックが効く

`Db.put` が `` `Table_closed `` も返すようになると、

```
Error: This expression has type
         (outcome,
          [> `Deck_empty | `Game_not_found
           | `IO_error | `Table_closed | `Version_conflict ]) result
       but an expression was expected of type (outcome, error) result
```

途中の層は一行も変えていないのに、
閉じた境界が「ハンドリングが足りない」と止めてくれます。

---

## 振り返ると

従来は、

- **例外**: レイヤを**素通し**できる。でも**検査が弱い**
  - 何が飛んでくるか型に現れない。ハンドル漏れにも気付けない
- **エラー型**: **検査は強い**。でもレイヤを**貫通できない**
  - 層ごとに詰め替えを書き続けるはめになる

---

## 多相バリアントの場合

- 例外のように、**素通しでレイヤを貫通する**
  - usecase は `` `IO_error `` の存在を知らないまま流せる
- エラー型のように、**何が起きうるかが型に現れる**
  - 各レイヤの型を見れば、そこで起きうるエラーがわかる
- そして境界では、**網羅性チェック**が漏れを止める

---

## 全部多相バリアントでいいのか？

- そうでもない
- 構造的なので typo とかに弱い
- 型推論的にも難しくなる
- 公式ドキュメントにも「混乱のもとになるのであんまり使わない方が」的なことが書かれてる

---

## まとめ

- 多相バリアントは「宣言不要・構造で型が決まる」バリアント
- エラー運びの二択には、どちらも問題があった
  - 例外は検査が弱い。エラー型はレイヤを貫通できない
- 多相バリアントなら**いいとこどり**できる
  - 素通しで貫通し、型に現れ、境界で網羅性チェック
- 強力な機能なので力には責任がつきまとう

---

## 今回のオチ

`let abc = `Abc` ← コードブロックと相性悪すぎ

---

## 参考資料

1. [OCaml Manual - Polymorphic variants](https://ocaml.org/manual/polyvariant.html)
2. [Real World OCaml - Variants](https://dev.realworldocaml.org/variants.html)
3. [Jacques Garrigue, Programming with Polymorphic Variants (1998)](https://caml.inria.fr/pub/papers/garrigue-polymorphic_variants-ml98.pdf)

