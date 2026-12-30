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
| st.header | 見出しを表示 | |
| st.write | テキストやデータなどを汎用表示 | Markdownも解釈可能 |
| st.image | 画像を表示 | ローカル画像パスやURLを指定（キャプションやサイズ指定も可能） |



app.py
```
import streamlit as st
from profile import show_profile

st.title("Hello, Streamlit!")
show_profile()
```


## 表示結果
<img src="kekka_71.png" width="1000" alt="結果スクショ">
