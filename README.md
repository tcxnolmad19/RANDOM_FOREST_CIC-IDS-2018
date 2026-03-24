# RANDOM_FOREST_CIC-IDS-2018

Bu repo, CIC-IDS-2018 veri seti üzerinde ağ trafiği saldırı tespiti yapmak için hazırlanmış Jupyter Notebook'ları, eğitilmiş makine öğrenmesi modellerini ve canlı tahmin akışına yönelik deneme çalışmalarını içerir.

Projenin temel odak noktası, ağ trafiğinden üretilen akış özelliklerini kullanarak farklı saldırı türlerini ayırt etmek ve yeni gelen veriler üzerinde satır bazlı anlık tahmin yapmaktır.

## Ozellikler

CIC-IDS-2018 tabanlı veri analizi ve ön işleme

Random Forest (Rastgele Orman) algoritması ile saldırı bazlı model eğitimi

Özellik seçimi (Feature Selection) ve model performans değerlendirmesi

ROC eğrisi, Karmaşıklık Matrisi (Confusion Matrix) ve Sınıflandırma Raporu (Classification Report) üretimi

Kaydedilmiş modeller ile canlı tahmin altyapısı

data/attack.csv dosyasını izleyerek yeni akışları anlık sınıflandırma

## Desteklenen Sınıflar

- `Benign`
- `BOTNET`
- `GOLDENEYE`
- `LOIC`
- `HOIC`
- `HULK`
- `SLOWLORIS`
- `SSH Bruteforce`

## Proje Yapisi

analiz.ipynb: CIC-IDS-2018 ham CSV dosyalarını okuma, veri tipi düzeltme, veri temizliği ve temel veri analizi adımlarını içerir.

model_test.ipynb: Saldırı türlerine göre model eğitimi, hiperparametre denemeleri, özellik önemi hesaplama ve performans değerlendirme çalışmalarını içerir.

test.ipynb: Kayıtlı modelleri yükler, data/attack.csv dosyasını izler ve yeni gelen satırlar için tahmin üretir.

MODEL/: Kaydedilmiş model (.pkl) dosyaları ve seçili özellik listeleri.

MODEL1/: Alternatif model versiyonları ve seçili özellik dosyaları.

HOIC_tree_visualization.png: Örnek karar ağacı görselleştirmesi.



## Kurulum

Aşağıdaki adımlarla temiz bir ortam kurabilirsiniz:

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter pandas numpy matplotlib scikit-learn==1.5.0 joblib scipy graphviz
jupyter notebook
```



## Veri Gereksinimi

Bu repo, dosya boyutları nedeniyle ham veri dosyalarını içermez. Notebook'ların sorunsuz çalışabilmesi için CIC-IDS-2018 veri setinden türetilmiş CSV dosyalarını ve canlı test için aşağıdaki yapıyı bekler:

Günlük CIC-IDS-2018 CSV dosyaları.

Model eğitimi için üretilmiş ara veri dosyaları.

Canlı tahmin akışının çalışabilmesi için oluşturulmuş data/attack.csv dosyası.

(Önemli: test.ipynb içindeki canlı tahmin akışının çalışabilmesi için data/attack.csv dosyasının, modelin eğitimde gördüğü sütun yapısına birebir uygun olması gerekmektedir.)


