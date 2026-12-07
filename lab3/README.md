# ІАД, Лабораторна робота №3: Знайомство з нейронними мережами

Виконав: ФБ-62мп Мартинюк Іван

Звіт: [`lab3.ipynb`](lab3.ipynb)

Частина 1: MLP на датасеті [RT-IoT2022](https://archive.ics.uci.edu/dataset/942/rt-iot2022) з ЛР1. Notebook читає його з `../lab1/rt-iot2022/RT_IOT2022`.

Частина 2: CNN з нуля і MobileNetV2 на датасеті Malimg (Nataraj et al., «Malware Images: Visualization and Automatic Classification», VizSec 2011), версія з [Kaggle](https://www.kaggle.com/datasets/manmandes/malimg) з папками train / val / test. Датасет у репозиторій не додано: його треба розпакувати в `lab3/malimg/` (`malimg/train/<сімейство>/*.png` і так само для `val`, `test`).

Частина 3: BiLSTM на датасеті MITRE TRAM з ЛР2 (`../lab2/tram_single_label.json`). Вектори GloVe 6B 100d notebook завантажує сам з релізу [gensim-data](https://github.com/RaRe-Technologies/gensim-data/releases/tag/glove-wiki-gigaword-100).

Залежності: `torch`, `torchvision`, `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `Pillow`.
