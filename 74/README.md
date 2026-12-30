# 74. リストの動的描画
配列（リスト）データ（例：TODOリストや果物リスト）を繰り返し処理で画面に表示せよ．\
A：map で描画し，各要素に適切な key を付けること．key が必要な理由を一言まとめること．\
<ins>B：for 文で st.write 等を使って表示すること．あわせて，辞書のリストを st.dataframe で表として表示すること．</ins>

### 使用したトラック：Streamlit

## 部品のソースコード
todo_list.py
```
import streamlit as st


def show_todo_list() -> None:
    st.header("TODOリスト")

    tasks = [
        "机の片付け",
        "算数の宿題",
        "借りてきた本を読む",
    ]

    for i, task in enumerate(tasks, start=1):
        st.write(f"{i}. {task}")

    st.subheader("タスク一覧")

    task_rows = [
        {"id": 1, "task": "机の片付け", "status": "完了"},
        {"id": 2, "task": "算数の宿題", "status": "進行中"},
        {"id": 3, "task": "借りてきた本を読む", "status": "未着手"},
    ]

    st.dataframe(task_rows, use_container_width=True)
```
| 要素 | 役割 |
| ---- | ---- |
| `for` 文（＋ `st.write`） | リストの要素を順番に取り出して1件ずつ描画する（今回は番号付き） |
| `st.dataframe` | 辞書のリストなどをスクロール・並び替え可能な表にして表示する関数 |



app.py
```
import streamlit as st
from todo_list import show_todo_list

st.title("Hello, Streamlit!")
show_todo_list()
```



## 表示結果
<img src="kekka_74.png" width="1000" alt="結果スクショ">
