# Coulomb Kanunu Uygulamaları

## İçindekiler
1. [Coulomb Kanunu Teorisi](#coulomb-kanunu-teorisi)
2. [Temel Formüller](#temel-formüller)
3. [Uygulama Problemleri](#uygulama-problemleri)
4. [Pratik Uygulamalar](#pratik-uygulamalar)
5. [Çözümlü Örnekler](#çözümlü-örnekler)

---

## Coulomb Kanunu Teorisi

Coulomb Kanunu, elektriksel yüklü iki nokta parçacık arasındaki elektriksel kuvvetin büyüklüğünü tanımlayan temel fizik yasasıdır. Bu kanun, 1785 yılında Charles-Augustin de Coulomb tarafından keşfedilmiştir.

### Kanunun Tanımı
İki nokta yükü arasındaki elektriksel kuvvet:
- Yüklerin büyüklüklerinin çarpımı ile doğru orantılıdır
- Aralarındaki mesafenin karesi ile ters orantılıdır
- Yükleri birleştiren doğru üzerinde etkir

---

## Temel Formüller

### 1. Coulomb Kuvveti (Skaler Form)
```
F = k × |q₁| × |q₂| / r²
```

### 2. Coulomb Kuvveti (Vektörel Form)
```
F⃗ = k × q₁ × q₂ / r² × r̂
```

### 3. Coulomb Sabiti
```
k = 1/(4πε₀) = 8.99 × 10⁹ N⋅m²/C²
```

### 4. Elektrik Alanı
```
E⃗ = k × q / r² × r̂
```

### Semboller:
- **F**: Elektriksel kuvvet (Newton)
- **q₁, q₂**: Nokta yükleri (Coulomb)
- **r**: Yükler arası mesafe (metre)
- **k**: Coulomb sabiti
- **ε₀**: Boşluğun dielektrik sabiti (8.85 × 10⁻¹² F/m)
- **r̂**: Birim vektör

---

## Uygulama Problemleri

### Problem 1: İki Nokta Yükü Arası Kuvvet

**Soru:** 3.0 × 10⁻⁶ C ve -2.0 × 10⁻⁶ C yükleri arasında 0.3 m mesafe varken aralarındaki kuvveti hesaplayınız.

**Çözüm:**
```
Verilen:
q₁ = 3.0 × 10⁻⁶ C
q₂ = -2.0 × 10⁻⁶ C
r = 0.3 m
k = 8.99 × 10⁹ N⋅m²/C²

F = k × |q₁| × |q₂| / r²
F = (8.99 × 10⁹) × (3.0 × 10⁻⁶) × (2.0 × 10⁻⁶) / (0.3)²
F = (8.99 × 10⁹) × (6.0 × 10⁻¹²) / 0.09
F = 0.599 N
```

**Sonuç:** Kuvvet 0.599 N büyüklüğünde ve çekici yöndedir (zıt işaretli yükler).

### Problem 2: Üç Yük Sistemi

**Soru:** Bir eşkenar üçgenin köşelerinde +2μC, +3μC ve -4μC yükleri bulunmaktadır. Üçgenin kenar uzunluğu 10 cm ise, +2μC yüküne etki eden net kuvveti bulunuz.

**Çözüm Adımları:**
1. Her bir yük çiftinin arasındaki kuvvetleri hesaplayın
2. Kuvvetlerin yönlerini belirleyin
3. Vektörel toplamı alın

### Problem 3: Elektrik Alan Hesabı

**Soru:** +5.0 × 10⁻⁹ C yükünden 2.0 m uzaklıktaki elektrik alanını hesaplayınız.

**Çözüm:**
```
E = k × q / r²
E = (8.99 × 10⁹) × (5.0 × 10⁻⁹) / (2.0)²
E = 11.24 N/C
```

---

## Pratik Uygulamalar

### 1. Elektrostatik Yazıcılar
- Toner parçacıkları elektriksel yük ile yönlendirilir
- Coulomb kuvvetleri kağıt üzerinde toner dağılımını kontrol eder

### 2. Elektrostatik Boyama
- Boya parçacıkları yüklenerek metal yüzeylere çekilir
- Uniform kaplama için Coulomb kuvvetleri kullanılır

### 3. Kapasitörler
- Paralel plakalarda yük depolanması
- Elektrik alan ve kuvvet hesaplamaları

### 4. Van de Graaff Jeneratörü
- Yük birikimi ve elektrostatik potansiyel
- Yüksek voltaj üretimi

### 5. Elektron Mikroskopları
- Elektron demetlerinin yönlendirilmesi
- Coulomb kuvvetleri ile odaklama

---

## Çözümlü Örnekler

### Örnek 1: Denge Konumu

**Problem:** İki aynı işaretli yük (+q) x-ekseni üzerinde x = 0 ve x = 3a konumlarında bulunmaktadır. Üçüncü bir yük (+Q) nerede yerleştirilirse dengede kalır?

**Çözüm:**
```
Denge koşulu: F₁ + F₂ = 0

x konumundaki +Q yüküne etkiyen kuvvetler:
- Sol yükten: F₁ = kqQ/x² (sağa doğru)
- Sağ yükten: F₂ = kqQ/(3a-x)² (sola doğru)

Denge için: F₁ = F₂
kqQ/x² = kqQ/(3a-x)²
1/x² = 1/(3a-x)²
3a-x = x
x = 3a/2
```

### Örnek 2: Kuvvet Vektörü Hesabı

**Problem:** xy-düzleminde A(0,0), B(3,0), C(0,4) köşelerinde sırasıyla +2μC, -3μC, +4μC yükleri var. A'daki yüke etki eden net kuvveti bulunuz.

**Çözüm:**
```
F_AB = k × (2×10⁻⁶) × (3×10⁻⁶) / 3² = 6k×10⁻¹²/9 (x yönünde)
F_AC = k × (2×10⁻⁶) × (4×10⁻⁶) / 4² = 8k×10⁻¹²/16 (y yönünde)

Net kuvvet: F_net = F_AB î + F_AC ĵ
```

### Örnek 3: Elektrik Alan Çizgileri

**Problem:** +Q ve -Q yükleri için elektrik alan çizgilerinin özelliklerini açıklayınız.

**Özellikler:**
- Pozitif yükten başlar, negatif yükte sona erer
- Çizgiler hiçbir zaman kesişmez
- Çizgi yoğunluğu alan kuvvetini gösterir
- Simetrik dağılım gösterir

---

## Önemli Notlar

### Dikkat Edilmesi Gerekenler:
1. **İşaret Kuralı:** Aynı işaretli yükler itici, zıt işaretli yükler çekici kuvvet yapar
2. **Mesafe Bağımlılığı:** Kuvvet r² ile ters orantılıdır
3. **Vektörel Doğa:** Kuvvetler vektörel olarak toplanmalıdır
4. **Birimler:** SI birim sistemini tutarlı kullanın

### Sık Yapılan Hatalar:
- İşaret hatalarına dikkat edin
- Mesafe birimlerini kontrol edin
- Vektörel hesaplamalarda yön ihmal etmeyin
- Coulomb sabitinin değerini doğru kullanın

---

## Ek Kaynaklar

### Deneysel Doğrulama:
- Coulomb terazisi deneyleri
- Elektrostatik generatör uygulamaları
- Kapasitör ölçümleri

### İleri Seviye Konular:
- Sürekli yük dağılımları
- Gauss yasası ile ilişki
- Elektriksel potansiyel ve alan
- Dielektrik ortamlarda Coulomb yasası

---

**Not:** Bu doküman EMT I dersi kapsamında hazırlanmıştır. Problemlerin çözümünde her zaman birim kontrolü yapınız ve fiziksel anlamı değerlendiriniz.