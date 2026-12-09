# ІАД, Лабораторна робота №4: Advanced Net

Виконав: ФБ-62мп Мартинюк Іван

Звіт: [`lab4.ipynb`](lab4.ipynb)

Частина 1: трансформер encoder-decoder з нуля для перекладу EN→UK. Пари речень з [manythings.org/anki](https://www.manythings.org/anki/) (`ukr-eng.zip`, Tatoeba). Архів у репозиторій не додано: його треба скачати і розпакувати `ukr.txt` у папку `lab4`.

Частина 2: pipeline Hugging Face для української (`MoritzLaurer/mDeBERTa-v3-base-mnli-xnli`, `csebuetnlp/mT5_multilingual_XLSum`, `Helsinki-NLP/opus-mt-en-uk`) і повне донавчання `distilbert-base-uncased` на датасеті MITRE TRAM з ЛР2 (`../lab2/tram_single_label.json`).

Частина 3: Text-to-Image через `stabilityai/sd-turbo` (Diffusers) і порівняння 10 зображень Malimg (з ЛР3, папка `images`) за ознаками `facebook/dinov2-base`.

Залежності: `torch`, `transformers==4.57.6`, `diffusers==0.36.0`, `accelerate`, `sentencepiece`, `protobuf`, `scikit-learn`, `pandas`, `matplotlib`.
