# コーディングルール
1. 変数
1. 定数
1. クラス
1. 関数
1. コルーチン
1. unityオブジェクト名
## 変数
1. ### 命名規則
数値型、文字列は単語の頭を大文字にする

```int Speed```

```string EnemyName```

bool型は頭にisを付ける

```bool isJump```

unityオブジェクトを変数として保持する場合は、名前を同じものにする

```GameObject Scoretext```

public,privateは明示する。publicは変更必須、privateで変更したいときは[Serializefield]を付ける

```
//割り当て必須
public Gameobject Player

//デバッグ時のみ数値変更
[Serializefield] private int Faze 
```

## 定数
1. ### 命名規則
型にかかわらず、すべて大文字にする。ただし、単語の間には_を入れる

```
const int ID

const string TITLE_TEXT
```

## クラス
3. ### 命名規則
クラス名は変数の時と同じく、単語の頭を大文字にする。その後ろにBaseを付ける
ただし、派生する予定のないクラスはつけなくてもよい

```
class EnemyBase

EnemyBase Enemy
```
## 列挙体
1. ### 命名規則
定数と同じくすべて大文字にする。最後にSを付ける

```
enum WEAPONS
```

## 関数
1. ### 命名規則
基本は変数名と同じ。やりたいこと＋その対象

引数名、戻り値はすべて小文字

```
void AddScore(int score)

void StopPlayer(bool isMove)
```
2. ### コメント、サマリー
関数にはサマリーで、関数の働き・引数・戻り値
```
///<summary>
///概要:ゲームを開始する関数。一度しか呼ばない
///引数:1,プレイヤー1でスタート
///     2,2でスタート
///戻り値:bool>成功の可否
///</summary>
bool GameStart(int Mode)
```

## コルーチン
1. ### 命名規則
関数と同じ

## unityオブジェクト名
1. ### 命名規則
用途＋型で書く。Canvasだけ例外で型＋用途で作る

```
Scoretext

CanvasUI
```

