# 🔮 AIタロット占い（仕事・転職特化）

仕事や転職の悩みに特化した、78枚のタロットカードを使った占いアプリです。  
Streamlit を使用しており、ブラウザ上で簡単に動作します。

---

## ✨ 機能

- 仕事・転職の悩みを入力すると、タロットカードを1枚引く
- 正位置・逆位置をランダムで判定
- カードの意味（正位置 / 逆位置）を表示
- 画像があるカードはカード画像も表示
- シンプルで使いやすい UI（Streamlit）

---

## 🃏 使用技術

- Python 3.x  
- Streamlit  
- カードデータ（major / wands / cups / swords / pentacles）

---

## 📁 フォルダ構成

ai-tarot-career/
├ app.py
├ add_images.py
├ cards/
│   ├ major.py
│   ├ minor_wands.py
│   ├ minor_cups.py
│   ├ minor_swords.py
│   └ minor_pentacles.py
└ images/
├ major_00_愚者.png
├ major_01_魔術師.png
├ wands_01.png
├ cups_05.png
├ tarot_01.png
├ tarot_02.png
├ tarot_03.png
├ tarot_04.png
├ tarot_05.png
├ tarot_06.png
└ tarot_07.png

---

## 🚀 実行方法

### 1. リポジトリをクローン

git clone https://github.com/Junko-Takahashi-Cloud/ai-tarot-career.git (github.com in Bing)


### 2. 必要なライブラリをインストール

pip install streamlit


### 3. アプリを起動

streamlit run app.py

---

## 📌 注意点

- 画像があるカードのみ画像が表示されます  
- 画像がないカードはテキストのみで表示されます  
- 今後カード画像を追加することで、よりリッチな占い体験が可能になります

---

## 💡 今後のアップデート案

- 全78枚のカード画像対応  
- カードの意味をより詳細に  
- スプレッド（3枚引きなど）対応  
- Web デプロイ（Streamlit Cloud / HuggingFace）

---

## 👩‍💻 制作者

- **Junko Takahashi**

仕事・転職に悩む人の背中をそっと押せるアプリを目指しています。
