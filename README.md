# image-search_streamlit

[PhotoFinder](https://github.com/on0se/PhotoFinder) の初期版。Streamlit で実装したもの。

DINOv2 で特徴量を抽出し、FAISS で類似画像を検索する。
索引・ベクトル・画像をディスクに保存し、起動をまたいで復元する。

現行版は FastAPI + React で作り直している。

## 起動

```bash
streamlit run app.py
```
