普段使ってるテンプレです。コードの一番上にいつも貼ってます。

##### `using lint = long long;`
　使いやすい`long long`。君は`lint`派？それとも`ll`派？
##### `constexpr lint mod = ...;`
　いわゆる法。問題によって適宜書き換えるので、`998244353`と`1000000007`を行ったり来たりする。
##### `#define all(x)`
　最初と最後を指すイテレータをまとめたもの。`sort(all(arr));`などとして使う。<br>
　~~`cins(1 + all(arr) - 1)`~~
##### `#define bitcount(n)`
　立ってるビット数を返す。GCC特有のやつ。
##### `#define fcout`
　小数点以下15桁まで出力する`cout`。`fcout << num;`などとして使う。<br>
　そういえば`fcout`の`f`って何の略なんでしょうね。知らずに使ってた。
##### `#define highest(x)`
　立ってるビットのうち最も高い位のビットが2の何乗か。これもGCC特有。<br>
　0を入れた場合は未定義らしい、負の数を入れた場合はよく分かんない。
##### `#define rep...`
　みんな大好き`rep`関数。4種類置いてある。
* `rep(i, n)` : [0, n) を昇順に回す。
* `rep2(i, l, r)` : [l, r) を昇順に回す。
* `repr(i, n)` : [0, n) を**降順**に回す。
* `repr2(i, l, r)` : [l, r) を**降順**に回す。

　型が`size_t`とかでも、ちゃんと`int`にキャストして動かしてくれます。
##### `#define SZ(x)`
　各種STLコンテナのサイズを`int`型で返してくれる。正直殆ど使ってない。
##### `constexpr int inf9 = 1e9; constexpr lint inf18 = 1e18;`
　文字通り。`double`型の誤差とか考えなくてよくて、精神的に楽。
##### `void YES(bool), Yes(bool)`
　`bool `が`true`なら`YES`/`Yes`を、`false`なら`NO`/`No`を出力する。<br>
　ちなみに、昔は`yes(bool)`もありましたが、使わなさすぎて消えました。
##### `void assertNO(bool), assertNo(bool), assertm1(bool)`
　`bool `が`false`のときに、`NO`/`No`/`-1`を出力してプログラムを終了させる。<br>
　`assert`関数と似た働きをする。
##### `lint power(lint base, lint exponent, lint module)`
　`base`の`exponent`乗を`module`で割った余りを返す。バイナリ法を使っているので、計算量は`exponent`の対数時間。<br>
　数学問や数え上げ問で大活躍。`module = inf18`にしてやればただの累乗としても使えますが、オーバーフローは自己責任で。
##### `struct position{ int y, x; };`
　`y`座標と`x`座標が格納できます。グリッド上の座標などに。<br>
　大小関係は定義されてないので、`priority_queue`を使ったDijkstra等には使えません。
##### `position mv[4] = {{0, -1}, {1, 0}, {0, 1}, {-1, 0}};`
　`y`軸の正を下、`x`軸の正を右とすると、それぞれ上、右、下、左を指す。(時計盤で0時、3時、6時、9時)
　グリッド上の4近傍の探索が`for(auto vc: mv)`だけで書けるようになります。
##### `double euclidean(position first, position second)`
　2点間のユークリッド距離。殆ど使わないけど、たまにかなり便利。

_まだ書きかけ。_
