# Titanic Project

Bu proje, Titanic yolcu verisi uzerinden hayatta kalma (Survived) tahmini yapmaya yoneliktir. Analiz ve modelleme agirlikli olarak notebook icinde gelistirilir.

**Amac**
Klasik Titanic veri seti uzerinde veri kesfi (EDA), ozellik muhendisligi ve siniflandirma modelleri ile hayatta kalma tahmini yapmak.

**Veri Seti**
Beklenen dosyalar `data/raw/` altinda:

- `train.csv`
- `test.csv`
- `gender_submission.csv`

**Kolonlar**
Train kolonlari:

- `PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`

Test kolonlari:

- `PassengerId`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`

**Kurulum**
`python -m venv venv`
`source venv/bin/activate` (Windows: `venv\Scripts\activate`)
`pip install pandas numpy matplotlib scikit-learn jupyter`

**Kullanim**
Notebook calistirmak icin:
`jupyter lab` veya `jupyter notebook`

Ana notebook:
`notebooks/notebook1.ipynb`

**Proje Yapisi**
`data/raw/` ham veri
`data/processed/` islenmis veri ciktilari
`notebooks/` kesif ve modelleme
`src/` yardimci moduller (on isleme vb.)

**Onerilen Akis**

1. `notebooks/notebook1.ipynb` icinde veri kesfi ve on isleme.
2. Feature Engineering ve model denemeleri.
3. En iyi modeli secip sonuclari raporlama.
