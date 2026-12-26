# 🐍 Python Temelleri
## Dersten notlar: dili anlamaktan veriyle çalışmaya

> **Dersin anlatım çizgisi**  
> “Önce dili okuyup küçük örneklerle deneyelim; sonra bu temeli veri araçlarıyla bir makine öğrenmesi akışına bağlayalım.”  
> *Aşağıdaki anlatım, Göker Güner’in ders kaydı ve öne çıkan maddelerinden hareketle hazırlanmış bir özettir; doğrudan alıntı değildir.*

| 🎯 Bu raporun amacı | 🧭 Dersin kapsamı | 🧪 Önerilen çalışma ortamı |
|---|---|---|
| Python temel yapılarını veri çalışmasına bağlamak | Temel dil → veri kütüphaneleri → mini ML akışı | Google Colab veya yerel Python |

---

## 🗺️ Dersin yol haritası

```mermaid
flowchart LR
    A["Değişkenler ve tipler"] --> B["Veri yapıları"]
    B --> C["Koşullar ve döngüler"]
    C --> D["Fonksiyonlar ve hata yönetimi"]
    D --> E["Dosya ve OOP temelleri"]
    E --> F["NumPy · Pandas"]
    F --> G["Görselleştirme"]
    G --> H["Scikit-learn ile mini ML"]
```

## 1. 🧱 Python’ı okuma: değişkenler, tipler ve operatörler

Hocanın başlangıç vurgusu, Python’ın **dinamik tipli** olması: değişkene ayrıca tip yazmadan değer atanır; Python tipi değerden çıkarır. Bu esneklik başlangıçta işi kolaylaştırır, ama verinin ne olduğunu takip etme sorumluluğunu ortadan kaldırmaz.

| Kavram | Ne işe yarar? | Küçük örnek |
|---|---|---|
| `int`, `float` | Tam ve ondalıklı sayılar | `adet = 4`, `oran = 0.75` |
| `str` | Metin | `ad = "Ada"` |
| `bool` | Doğru/yanlış koşulları | `aktif = True` |
| `None` | Henüz değer yok / boşluk | `sonuc = None` |
| f-string | Metin içine değer yerleştirme | `f"Merhaba, {ad}"` |

```python
urun_fiyati = 240
adet = 3
toplam = urun_fiyati * adet

print(f"{adet} ürünün toplam fiyatı: {toplam}")
```

> **Önemli ayrım:** `None`, `0` ile aynı anlama gelmez. Biri değerin olmadığını/boşluğu, diğeri sayısal sıfırı temsil eder. Veri setlerinde eksik değerlerle karşılaşınca bu ayrım özellikle önem kazanır.

Operatörlerde başlangıç için `+`, `-`, `*`, `/`, `//`, `%`, `**`; karşılaştırmalarda `==`, `!=`, `<`, `>=`; mantıksal ifadelerde `and`, `or`, `not` sık kullanılır. `==` değerleri karşılaştırır; `is` ise nesne kimliğini sorgular. Bunları birbirinin yerine kullanmamak gerekir.

## 2. 🧺 Veriyi taşıyan yapılar

| Yapı | Sıralı mı? | Değiştirilebilir mi? | Ne zaman kullanılır? |
|---|---:|---:|---|
| `list` | Evet | Evet | Sırası önemli, güncellenebilir öğe koleksiyonu |
| `tuple` | Evet | Hayır | Değişmemesi gereken kayıt veya koordinat |
| `set` | Hayır | Evet | Tekil öğeler ve küme işlemleri |
| `dict` | Anahtar-değer | Evet | Bir etiketi bir değere eşlemek |

```python
notlar = [82, 91, 76]
ogrenci = {"ad": "Ada", "not": 91}
koordinat = (41.01, 28.97)
tekil_notlar = set(notlar)

basarili_notlar = [not_ for not_ in notlar if not_ >= 80]
```

Listelerde indeksleme sıfırdan başlar; negatif indeksler sondan erişir. Dilimlemede bitiş indeksi **dahil değildir**. `append`, `insert`, `pop`, `remove`, `sort` gibi metotlarla listeler üzerinde işlem yapılır. Sözlüklerde `.keys()`, `.values()` ve `.items()` anahtarları, değerleri veya ikisini birlikte dolaşmaya yardımcı olur.

> **Öğretmenin pratik mesajı:** Her veri yapısının rolünü küçük örnekle deneyin. Bir listeyi başka bir değişkene atamanın her zaman bağımsız kopya oluşturmadığını da unutmayın; iki ad aynı nesneyi gösterebilir.

## 3. 🔀 Akışı kurma: koşullar, döngüler, fonksiyonlar

- **Koşullar:** `if / elif / else`, veriye göre farklı yol izletir. Python’da boş liste, boş metin, `0` ve `None` gibi değerler koşul bağlamında `False` kabul edilir.
- **Döngüler:** `for` öğeler üzerinde; `while` bir koşul doğru kaldığı sürece çalışır. `break` döngüyü bitirir, `continue` o adımı atlar.
- **Yardımcılar:** `range()` sayısal tekrar; `enumerate()` indeks ve öğe; `zip()` birden fazla koleksiyonun eş zamanlı dolaşımı için kullanılır.
- **Fonksiyonlar:** `def` ile tekrar kullanılabilir işler tanımlanır. Tanımdaki isimler parametre, çağrıda verilen değerler argümandır.
- **List comprehension:** Bir koleksiyondan yeni liste üretmenin kısa yoludur; okunaklı kalması için basit dönüşümlerde tercih edilir.

```python
def ortalama_hesapla(degerler):
    if not degerler:
        return None
    return sum(degerler) / len(degerler)

for sira, not_ in enumerate(notlar, start=1):
    print(f"{sira}. not: {not_}")
```

## 4. 🧯 Hata ve dosya yönetimi; OOP’ye kısa bakış

`try / except`, beklenen hataları ele alıp programın kontrolsüz biçimde sonlanmasını önleyebilir. Ders; hatanın türünü (`ValueError`, `ZeroDivisionError` gibi) mümkün olduğunca belirgin yakalamayı ve geçersiz girdilerde gerektiğinde `raise` ile açık hata üretmeyi vurgular.

Dosyalar `with open(...)` kullanılarak açıldığında iş bitince kapatılır. Türkçe karakter içeren metinlerde `encoding="utf-8"` belirtmek yararlıdır. `w` mevcut içeriği sıfırlayabildiğinden, yazma modunu seçerken dikkat edilmelidir.

```python
with open("notlar.txt", "r", encoding="utf-8") as dosya:
    icerik = dosya.read()
```

Sınıflar (`class`), nesneler ve kalıtım derste kodu daha düzenli kurmaya giriş olarak yer alır. Hocanın çerçevesi nettir: her notebook’ta sınıf yazmak gerekmez; ancak daha büyük uygulamalarda ortak özellikleri ve davranışları bir arada tutmak için OOP yararlı olabilir.

## 5. 📊 Veri bilimi araç seti

| Araç | Dersteki rolü | Hatırlanacak başlangıç noktası |
|---|---|---|
| **NumPy** | Sayısal diziler ve vektörel hesaplama | `import numpy as np`, `array`, `shape`, `ndim`, `dtype` |
| **Pandas** | Etiketli, tablo biçimli veri üzerinde çalışma | `import pandas as pd`, `Series`, `DataFrame` |
| **Matplotlib / Seaborn** | Veriyi görsel olarak inceleme | Sırasıyla sık kullanılan adlar `plt` ve `sns` |
| **Scikit-learn** | Makine öğrenmesi modelleri ve iş akışı | Veriyi böl, modeli eğit, tahmin et ve değerlendir |

Pandas’ta ilk bakış için `.head()` satırları gösterir, `.info()` sütun ve tip özetini verir, `.describe()` sayısal sütunların temel istatistiklerini çıkarır. Eksik değerleri bulmada `.isna().sum()`; ele almada `fillna()` veya ihtiyaca göre `dropna()` kullanılabilir. **Eksik satırları silmek otomatik olarak doğru çözüm değildir**; karar, verinin bağlamına göre verilmelidir.

```python
import pandas as pd

df = pd.read_csv("veri.csv")
print(df.head())
print(df.info())
print(df.isna().sum())
```

### Mini makine öğrenmesi akışı

```mermaid
flowchart LR
    A["Veriyi tanı ve hazırla"] --> B["Eğitim / test böl"]
    B --> C["Modeli seç"]
    C --> D["fit: eğit"]
    D --> E["predict: tahmin et"]
    E --> F["Test verisiyle değerlendir"]
```

Dersin uygulama örneği, oylama kayıtlarından sınıf tahmini fikrini kullanarak bu bileşenleri bir araya getirir. Temel mesaj, kütüphane adlarını ezberlemekten ziyade **veriyi anlama → hazırlama → modelleme → değerlendirme** sırasını kavramaktır. Örnek akışta `train_test_split`, `model.fit()` ve `model.predict()` bu geçişi görünür kılar.

## ✅ Kendini dene

1. Küçük bir liste oluştur; tekil öğeleri `set` ile bul ve belirli koşulu sağlayan öğeleri comprehension ile seç.
2. Bir CSV’yi Pandas ile aç; ilk satırları, sütun tiplerini ve eksik değer sayılarını incele.
3. Bir sayısal sütunu görselleştir; grafikten çıkardığın gözlemi iki cümleyle yaz.
4. Bir eğitim/test ayrımı yapıp basit bir sınıflandırıcı dene; başarı ölçüsünü tek başına yeterli kabul etmeden veri dağılımını da kontrol et.

> **Dersin kapanış fikri:** Kalıcı öğrenme, örneği yalnızca izlemekle değil; kodu çalıştırıp ufak değişiklikler yaparak ve kendi mini projeni kurarak gelir.

---

### Kaynak notu
Bu rapor, klasördeki **“Python’a Giriş ve Temel Veri Kütüphaneleri”** ders dökümü ve **“Öne Çıkan Maddeler - Özet”** PDF’si temel alınarak yeniden anlatılmıştır. Ders içeriğinin kapsamı başlangıç/temel-orta düzey olarak sunulmuştur; bu belge transkriptin birebir kopyası değildir.
