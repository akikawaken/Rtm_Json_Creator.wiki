# 列車JSON
列車のJSONを作成できます。  
対応しているデータ値は一部であり、これは完全なものではありません。  
## TrainName
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(0).png?raw=true )  
列車名を決めます。 競合しないような名前にしてね
## TrainType
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(1).png?raw=true )  
列車タイプを決めます。 書いてある奴から選んでね
## tags
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(2).png?raw=true)  
タグ検索をする時に必要です。  
とりあえず自分の名前と形式,ブランド名とかを入れとけば十分でしょう。  
(例: akikawa,E233,rtm_json_creator)
## 列車モデル設定
### modelfile
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(3).png?raw=true)  
手入力だとめっちゃめんどくさい部分です。  
3Dモデルファイル名を拡張子ありで書けばいいだけです  
この部分は今作り直してるのでもっと簡単で楽になります  
### 材質数
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(4).png?raw=true)  
3Dモデルで使用している材質の合計数を入力してください。  
20超えるようなものは対応してませんしそんな多く分けるならJSON理解してそう(適当)
### 材質名
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(5).png?raw=true)  
材質名を入れるだけです。  
今何個目の材質数かは意外と重要です
### 材質テクスチャ
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(6).png?raw=true)  
一個前で入力した材質のテクスチャパスを入力してください  
"mat1"になってる部分は一個前でいれた材質の名前になります
### 材質オプション
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(7).png?raw=true)
一個前で入力した材質のオプションを入力してください  
"mat1"になってる部分は一個前でいれた材(ry
### 列車モデル設定のループについて
列車モデル設定は20個まで設定できます。  
例えば20にした場合は20回材質名を入れる所からオプションまで設定することになります。
## ボギーモデル設定
ボギーのモデル設定です。  
ボギーにオプションはつけれなくなってるのでつけたい人は後で自分でちょこっといじってください。
### ボギーモデル前後別(bogiemodel2かbogiemodel3を使用するかの設定)
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(8).png?raw=true)  
画像の通り今はできません。  
モチベが上がるまでこれは保留です。  
ちなみに優先度的にはかなり低く、材質無限追加(モデル設定リワーク)->機能なし設置物->bogiemodel3の感じです
### 材質数
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(10).png?raw=true)  
3Dモデルで使用している材質の合計数を入力してください。  
10超えるようなものは対応してませんしそんな多く分けるならJSON理解してそう(適当)
### modelfile
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(9).png?raw=true)  
手入力だとめっちゃめんどくさい部分です。  
3Dモデルファイル名を拡張子ありで書けばいいだけです  
この部分は今作り直してるのでもっと簡単で楽になります  
### 材質名
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(11).png?raw=true)  
材質名を入れるだけです。  
今何個目の材質数かは意外と重要です
### 材質テクスチャ
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(12).png?raw=true)  
一個前で入力した材質のテクスチャパスを入力してください  
"mat1"になってる部分は一個前でいれた材質の名前になります
### これもるーぷします
## buttontexture
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(13).png?raw=true)  
車両選択画面のボタンテクスチャです。  
テクスチャだけ決めとけばjsなしで行けるのいいですよね。
## playerpos
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(14).png?raw=true)  
座席は面倒だからこっちでいっつも代用しちゃうんだけどどうしたらいい?  
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(15).png?raw=true)
もちろん2か所設定できます
## bogiepos
![a](https://github.com/akikawaken/images/blob/main/manual_image/manual%20(16).png?raw=true)
# 加筆中だからやる気起きたらやっとく