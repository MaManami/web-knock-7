# 71. 最初の部品（コンポーネント）の作成
自己紹介を表示する部品を作成し，メイン画面に組み込んで表示せよ．\
A：関数コンポーネント <Profile /> を作成し，App に組み込む．\
<ins>B：st.header，st.write，st.image などを使って自己紹介を表示する関数 show_profile() を作成し，app.py から呼び出す．</ins>

### 使用したトラック：Streamlit

## 部品のソースコード
profile.py
```
import streamlit as st


def show_profile() -> None:
    st.header("自己紹介")
    st.write("名前：松本真美")
    st.write("出身：福岡県福岡市")
    st.write("誕生日：6月18日")
    st.write("血液型：B型")
    st.write("最近の出来事：免許を取れたので母と弟とドライブに行きました")
    st.image("drive.png", caption="ドライブ写真", width=250)
```
| 関数 | 役割 |  |
| ---- | ---- |---- |
| `st.header` | 見出しを表示 | |
| `st.write` | テキストやデータなどを汎用表示 | Markdownも解釈可能 |
| `st.image` | 画像を表示 | ローカル画像パスやURLを指定（キャプションやサイズ指定も可能） |



app.py
```
import streamlit as st
from profile import show_profile

st.title("Hello, Streamlit!")
show_profile()
```


## 表示結果
<img src="kekka_71.png" width="1000" alt="結果スクショ">

## （補足）他によく使う関数
| カテゴリ | 関数 |  |
| ---- | ---- |---- |
| テキスト・見出し | `st.title` / `st.subheader` / `st.markdown` | ページタイトル、小見出し、Markdown記法での整形表示 |
| データ・結果表示 | `st.dataframe` / `st.table` / `st.metric` | 表データのスクロール表示、固定表、KPIやスコアのカード表示 |
| レイアウト | `st.columns` / `st.sidebar` / `st.expander` | 横並び配置、サイドバーへのメニュー集約、折りたたみ表示 |
| 入力ウィジェット | `st.button` / `st.selectbox` / `st.slider` | 実行ボタン、プルダウン選択、数値・パラメータ調整 |
| 状態・高速化 | `st.session_state` / `st.cache_data` | 再実行をまたいだ状態保持、重い処理やデータ読み込みのキャッシュ|
