# Power BI'da DAX Ölçüsü

## Nerede karşılaştım?

Okulda seçmeli Power BI dersi aldım. Konuları BTK Akademi ve PDF'lerinden sırayla öğrendim.

## Ne öğrendim?

Önce "Veri al" butonuyla Excel verilerini Power BI'a getirmeyi öğrendim. Power Query ile veriyi temizlemeyi; boş satır silmek, başlık düzeltmek, tabloları birleştirmeyi öğrendim. Excel formülü gibi çalışan DAX ölçüleri yazmayı öğrendim.

DAX'te CALCULATE ve FILTER ile HR_Fayda değeri 0 veya daha büyük olan satırları ayırmayı öğrendim. DISTINCTCOUNT ile Denek_No sayısını bir kez saymayı öğrendim. Böylece güvenli çalışan sayısını hesapladım.

## Örnek

Tezimin veri setinde "HR_Fayda" (nabız değişimi) değeri 0 veya daha büyük olan çalışanları sayan bir DAX ölçüsü yazdım:

```
Güvenli Çalışan Sayısı = 
CALCULATE(
    DISTINCTCOUNT('veri'[Denek_No]),
    FILTER(
        'veri',
        'veri'[HR_Fayda] >= 0
    )
)
```

## Kaynak

[BTK Akademi: Uygulamalı Microsoft Power BI](https://www.btkakademi.gov.tr/portal/course/uygulamali-microsoft-power-bi-13323)
