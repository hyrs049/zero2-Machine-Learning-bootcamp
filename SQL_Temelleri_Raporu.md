# 🗄️ SQL Temelleri
## Dersten notlar: sorudan sorguya, tablodan analize

> **Dersin anlatım çizgisi**  
> “Önce hangi bilgiyi aradığımızı netleştirelim; sonra doğru tabloları bulup koşulları, bağlantıları ve hesaplamaları sırayla kuralım.”  
> *Bu rapor, Özge Usta’nın ders kaydı ve anahtar maddelerinden hareketle hazırlanmış bir özet; doğrudan alıntı değildir.*

| 🎯 Hedef | 🧰 Uygulama bağlamı | 🧪 Ders örnekleri |
|---|---|---|
| İlişkisel veriden güvenilir analiz çıkarmak | Klasik SQL mantığı, pratikte Google BigQuery | Online mağaza tabloları |

---

## 🗺️ Dersin sorgu yolculuğu

```mermaid
flowchart LR
    A["İhtiyacı tanımla"] --> B["SELECT · FROM"]
    B --> C["WHERE ile filtrele"]
    C --> D["Sırala · koşullu değer üret"]
    D --> E["GROUP BY · ölç"]
    E --> F["JOIN ile tabloları bağla"]
    F --> G["CTE / alt sorgu ile düzenle"]
    G --> H["Window function ile satır bağlamını koru"]
```

## 1. 🔎 Sorgunun temeli: neyi, nereden, hangi koşulla?

SQL, veritabanındaki veriyi okuma ve yönetme komutları kümesidir. Dersin uygulamalı odağı sorgu yazmaktır. Farklı sistemlerde (ör. BigQuery, MySQL, PostgreSQL) temel yaklaşım benzer olsa da bazı sözdizimi ve özellik farkları bulunur.

| Parça | Sorduğu soru | Örnek |
|---|---|---|
| `SELECT` | Hangi sütunlar? | `SELECT CustomerID, TotalPrice` |
| `FROM` | Hangi tablodan? | `FROM Orders` |
| `WHERE` | Hangi satırlar? | `WHERE TotalPrice >= 500` |
| `ORDER BY` | Hangi sırada? | `ORDER BY TotalPrice DESC` |
| `LIMIT` | Kaç sonuç? | `LIMIT 10` |

```sql
SELECT OrderID, CustomerID, TotalPrice
FROM Orders
WHERE TotalPrice BETWEEN 500 AND 1000
ORDER BY TotalPrice DESC
LIMIT 10;
```

Belirli sütunları açıkça seçmek, geniş tablolarda `SELECT *` kullanmaktan genellikle daha kontrollüdür. `DISTINCT` tekrar eden sonuçları tekilleştirir. Filtrelemede `AND` tüm koşulları, `OR` koşullardan en az birini sağlar; `IN`, `BETWEEN` ve `LIKE` yaygın kısa yollardır. Null değer kontrolü `= NULL` ile değil, `IS NULL` / `IS NOT NULL` ile yapılır.

## 2. 🧮 Koşullu dönüşüm ve özetleme

`IF` tek koşul için pratik olabilir; birden fazla durum tanımlanacaksa `CASE WHEN ... THEN ... ELSE ... END` sorguyu daha okunaklı tutar. Sonuç sütununa anlamlı bir ad vermek için `AS` kullanılır.

```sql
SELECT
  OrderID,
  CASE
    WHEN TotalPrice < 1000 THEN '<1000'
    WHEN TotalPrice < 3000 THEN '1000–2999'
    ELSE '3000+'
  END AS PriceSegment
FROM Orders;
```

| İhtiyaç | Araç | Örnek iş |
|---|---|---|
| Toplam | `SUM()` | Sipariş tutarlarını toplamak |
| Adet | `COUNT()` | Kayıt saymak |
| Tekil adet | `COUNT(DISTINCT ...)` | Farklı müşteri/tedarikçi saymak |
| Ortalama | `AVG()` | Kategori başına ortalama fiyat |
| En küçük / büyük | `MIN()` / `MAX()` | Aralık uçlarını bulmak |

`GROUP BY`, seçilen boyuta göre satırları gruplar; toplama fonksiyonları her grup için bir özet üretir. `WHERE` ham satırları gruplamadan önce filtreler; `HAVING` ise toplama sonrasında oluşan grupları filtreler.

```sql
SELECT CustomerID, SUM(TotalPrice) AS CustomerSpend
FROM Orders
GROUP BY CustomerID
HAVING SUM(TotalPrice) > 5000
ORDER BY CustomerSpend DESC;
```

> **Hızlı kontrol:** Toplama fonksiyonuna bağlı koşul gerekiyorsa `HAVING` düşün. Grup oluşturmadan önce tekil satırları seçiyorsan `WHERE` kullan.

## 3. 🔗 İlişkisel tabloları birleştirme

Ders, müşteri, sipariş, sipariş kalemi, ürün ve tedarikçi tablolarını kimlik sütunları üzerinden inceler. **Primary key** bir kaydı benzersiz tanımlar; tablolar arasındaki ortak kimlikler JOIN koşullarının temelidir.

| JOIN türü | Sonuçta ne korunur? | Kullanım sezgisi |
|---|---|---|
| `INNER JOIN` | Her iki tarafta eşleşenler | Yalnızca eşleşmiş kayıtlar |
| `LEFT JOIN` | Sol tablonun tümü, eşleşen sağ taraf | Ana listeyi koru; eşleşmeyenler sağda `NULL` olur |
| `RIGHT JOIN` | Sağ tablonun tümü | LEFT’in yönü tersine çevrilmiş biçimi |
| `FULL OUTER JOIN` | Her iki tablonun tümü | Eşleşen ve eşleşmeyen tüm kayıtlar |

```sql
SELECT
  o.OrderID,
  c.CustomerID,
  o.TotalPrice
FROM Orders AS o
INNER JOIN Customer AS c
  ON o.CustomerID = c.CustomerID;
```

Birden fazla tablodan metrik üretirken önce **sorunun istediği tane/birim nedir** diye sorun: sipariş mi, sipariş kalemi mi, müşteri mi? Yanlış seviyede JOIN yapmak satırları çoğaltıp toplamları şişirebilir. Dersin online mağaza alıştırmaları, bu bağlantı zincirini (müşteri → sipariş → kalem → ürün → tedarikçi) takip ettirir.

`LEFT JOIN` sonrasında sağ tablonun anahtarının `NULL` olduğu satırları filtrelemek, sol tarafta olup sağ tarafta karşılığı olmayan kayıtları (ör. hiç satılmamış ürünleri) bulmaya yarar.

## 4. 🧩 Alt sorgu ve CTE: karmaşık sorguyu bölümlere ayır

Alt sorgu, bir sorgunun sonucunu başka bir sorguda kullanır. `WITH ... AS (...)` biçimindeki CTE ise ara sonucu isimlendirerek daha büyük sorguyu okunabilir adımlara böler. Derste örneklenen yaklaşım, önce ara kümeyi üretip sonra ana sorguya katmaktır.

```sql
WITH CustomerTotals AS (
  SELECT CustomerID, SUM(TotalPrice) AS TotalSpend
  FROM Orders
  GROUP BY CustomerID
)
SELECT CustomerID, TotalSpend
FROM CustomerTotals
WHERE TotalSpend > 5000
ORDER BY TotalSpend DESC;
```

CTE, sorgunun mantığını görünür kılar; otomatik olarak kalıcı tablo oluşturduğu anlamına gelmez. Her CTE’yi küçük parçalara ayırıp ara sonucu düşünmek, hem hata bulmayı hem de iş gereksinimini sorguya çevirmeyi kolaylaştırır.

## 5. 🪟 Window functions: satırları silmeden hesaplama

`GROUP BY` genellikle her grup için daha az satırlı bir özet üretir. Pencere fonksiyonları ise satırları korurken satırın ait olduğu grup üzerinde sıra, toplam veya benzeri hesaplar yapar. `PARTITION BY` grupları; `ORDER BY` her grup içindeki hesaplama sırasını belirler.

```sql
SELECT
  SupplierID,
  ProductID,
  TotalQuantity,
  ROW_NUMBER() OVER (
    PARTITION BY SupplierID
    ORDER BY TotalQuantity DESC
  ) AS product_rank
FROM SupplierProductTotals
QUALIFY product_rank <= 5;
```

Bu örnek her tedarikçinin ürünlerini kendi içinde sıralar. `LIMIT 5` tüm sonuç kümesini beş satıra indireceği için **her tedarikçiden ilk beş** ürün ihtiyacını karşılamaz. BigQuery’de `QUALIFY`, pencere fonksiyonu sonucuna göre filtreleme yapar; başka SQL sistemlerinde eşdeğer çözüm için alt sorgu/CTE gerekebilir.

## 🧠 Hocanın çözüm yaklaşımı: sorgudan önce soruyu parçala

1. **Çıktıyı tarif et:** Hangi ölçü, hangi boyut, hangi satır seviyesi?
2. **Kaynak tabloyu bul:** İstenen alan hangi tabloda?
3. **Bağlantı yolunu çiz:** Tablolar hangi anahtarlarla ilişiyor?
4. **Ham veriyi filtrele:** Tarih, kategori veya metin koşulları `WHERE` ile.
5. **Hesabı yap:** Tekil sayım gerekiyorsa `DISTINCT`; gruplama gerekiyorsa `GROUP BY`.
6. **Sonucu doğrula:** Satır sayısı, tekrarlar, NULL’lar ve toplamların beklenen seviyede olup olmadığını kontrol et.

## ✅ Kendini dene

- Fiyatı belli aralıkta olan siparişleri bul; en pahalıdan başlayarak sırala.
- Kategori başına ürün sayısı ve ortalama fiyatı çıkar.
- Hiç sipariş kalemi olmayan ürünleri `LEFT JOIN` ile tespit et.
- Her tedarikçinin en çok satan ürünlerini `ROW_NUMBER()` ile sırala.
- Bir sorguda `WHERE` ve `HAVING` koşullarının hangi aşamada uygulanması gerektiğini açıklayarak seç.

> **Dersin kapanış fikri:** SQL’i yalnızca komut ezberleyerek değil; veri modelini okuyup soruyu küçük, doğrulanabilir parçalara ayırarak öğrenin. Alıştırma için ders özeti W3Schools, HackerRank ve Kaggle’ı öneriyor.

---

### Kaynak notu
Bu rapor, klasördeki **“SQL Temelleri Özge Usta”** ders dökümü ve **“SQL Temelleri Özge Usta Özet ve Anahtar Kelimeler”** PDF’si temel alınarak yeniden anlatılmıştır. Örnek SQL parçaları kavramları göstermek için sadeleştirilmiştir; gerçek tabloların sütun adları veri setine göre değişebilir.
