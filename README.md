# TIA Portal & Factory I/O — Konveyör, Transfer ve Asansör Otomasyon Projesi

Bu proje, **Siemens TIA Portal (S7-1200)** ve **Factory I/O** kullanılarak geliştirilmiş modüler bir endüstriyel otomasyon uygulamasıdır. Ürünlerin konveyör hatları üzerinden taşınması, sayılması, transfer hattına aktarılması, asansör ile seviye değişimi ve acil stop / reset senaryolarını kapsar.

## Kullanılan Teknolojiler ve Araçlar
- **PLC / Yazılım:** Siemens TIA Portal (LAD), S7-1200 / PLCSIM
- **Simülasyon:** Factory I/O (MHJ / S7-1200 arayüz fonksiyonu entegrasyonu)
- **Programlama Yaklaşımı:** Modüler blok yapısı (`OB1`, `FC`, `DB`)

---

## Factory I/O Sahne ve Fiziksel Hat Yapısı

3D simülasyon sahnesinde ürün akışı; başlangıç bant konveyörleri, ürün sayım/transfer hattı ve dikey asansör kulesi üzerinden kurgulanmıştır:

- **Bant Konveyör Hattı ve Sensörler:** Ürünler giriş hattından ilerleyerek sensörler üzerinden algılanır, sayılır ve transfer bölümüne aktarılır.
- **Transfer Bölgesi:** Ürünler döner/transfer konveyör ünitesi aracılığıyla yönlendirilir ve silindirli konveyör üzerinden asansör girişine taşınır.
- **Dikey Asansör Kulesi:** Asansör girişine gelen ürünler asansör konveyörü ile platforma alınır, yukarı seviyeye kaldırılır, bekleme süresinin ardından aşağı inerek çevrimi tamamlar.
- **Sahne Görseli:** ![Factory I/O Sahne Yapısı](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Factory%20IO.png)

---

## Blok ve Network Bazlı Çalışma Açıklamaları

### 1. Ana Program Blokları (`Main [OB1]`)

#### Network 1 — Factory I/O / PLC Arayüz Çağrısı (`FC9000`)
- **Açıklama:** Factory I/O ile S7-1200 arasındaki haberleşme/arayüz fonksiyonunu (`%FC9000` `"MHJ-PLC-Lab-Function-S71200"`) her tarama çevriminde (scan cycle) çalıştırır.
- **Görsel:**

  ![Main OB1 - Network 1](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/main1.png)

#### Network 2 — Sürücü ve Konveyörler Fonksiyonu (`FC1`)
- **Açıklama:** Konveyörler, sürücü hareketi, ürün sayma ve asansör giriş transferi mantığını içeren `%FC1` (`"Sürücü ve Konveyörler"`) bloğunu çağırır.
- **Görsel:**

  ![Main OB1 - Network 2](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/main2.png)

#### Network 3 — Asansör Fonksiyonu (`FC2`)
- **Açıklama:** Asansör konveyörü, yukarı/aşağı hareket, bekleme süreleri ve çevrim devam/sıfırlama mantığını içeren `%FC2` (`"Asansör"`) bloğunu çağırır.
- **Görsel:**
  
  ![Main OB1 - Network 3](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/main3.png)

#### Network 4 — Resetleme Fonksiyonu Çağrısı (`FC3`)
- **Açıklama:** `%I0.1` (`"Acil Stop But"`) NO kontak koşulu üzerinden `%FC3` (`"Resetleme"`) fonksiyonunu çağırır.
- **Görsel:**

  ![Main OB1 - Network 4](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/main4.png)

#### Network 5 — Acil Stop Fonksiyonu Çağrısı (`FC4`)
- **Açıklama:** Simülasyon mantığına göre `%I0.1` (`"Acil Stop But"`) NC kontak üzerinden `%FC4` (`"Acil Stop"`) fonksiyonunu çağırır.
- **Görsel:**

  ![Main OB1 - Network 5](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/main5.png)

---

### 2. Sürücü ve Konveyörler (`FC1`)

#### Network 1 — Sistemi Başlat
- **Açıklama:** `%I0.0` (`"Start But"`) sinyali geldiğinde `%M10.0` (`"Sistem Start Mem"`) hafıza bitini `SET` eder ve sistemin çalışma iznini başlatır.
- **Görsel:** 

![FC1 - Network 1](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%201.png)

#### Network 2 — Bant Konveyörü 1 Çalışma
- **Açıklama:** Sistem start aktifken (`%M10.0`), stop hafızası (`%M10.2`) ve sensör 1 hafızası (`%M12.0`) pasifken ve `"Veriler"."Kasadaki Ürün Sayısı" < 4` koşulu sağlanıyorsa `%Q0.0` (`"Bant Konveyörü 1"`) çıkışını çalıştırır. `%I0.3` (`"Sensör 1"`) düşen kenarında (`N`, `%M11.0`) `%M12.0` hafızasını `SET` eder.
- **Görsel:** 

![FC1 - Network 2](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%202.png)

#### Network 3 — Sürücü Çalışma
- **Açıklama:** `%M10.0` ve `%M12.0` (`"Sensör 1 Memory"`) aktifken ve `%I1.3` (`"Sür. Ger. Sensörü"`) ile `%I1.4` (`"Sür. İler. Sensörü"`) koşulları sağlandığında `%Q1.0` (`"Sürücü"`) çıkışını mühürleyerek çalıştırır ve ardından `%M12.0` bitini `RESET` eder.
- **Görsel:** 

![FC1 - Network 3](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%203.png)

#### Network 4 — Bant Konveyörü 2 Çalışma
- **Açıklama:** `%M10.0` aktif ve `%M10.2` pasifken `%I0.4` (`"Sensör 2"`) üzerinden `%Q0.1` (`"Bant Konveyörü 2"`) çıkışını başlatır ve mühürler (`"Veriler"."Kasadaki Ürün Sayısı" < 4` koşulu altında). Paralel hatta `%Q0.1` ve `%M10.3` (`"Acil Stop Mem"`) kontakları bulunur.
- **Görsel:** 

![FC1 - Network 4](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%204.png)

#### Network 5 — Transfer Olan Ürünü Sayma
- **Açıklama:** `%M10.0` aktifken `%I0.5` (`"Sensör 3"`) yükselen kenarında (`P`, `%M11.1`) `"Veriler"."Kasadaki Ürün Sayısı"` ve `"Veriler"."Toplam Ürün Sayısı"` değerlerini `INC` ile birer artırır; `MOVE` bloğu ile toplam ürün sayısını `%QW30` (`"Sayıcı Ekranı"`) çıkışına aktarır.
- **Görsel:** 

![FC1 - Network 5](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%205.png)

#### Network 6 — Silindirli Konveyör 1 Çalışma
- **Açıklama:** `%M10.0` aktif ve `%M12.1` (`"Sil. Kon. 1 Mem"`) pasifken `%Q0.2` (`"Silindirli Konveyör 1"`) çıkışını çalıştırır. `%I0.7` (`"Trans. Kon. Gir. Sensörü"`) düşen kenarında (`N`, `%M11.2`) `%M12.1` hafızasını `SET` eder.
- **Görsel:** 

![FC1 - Network 6](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%206.png)

#### Network 7 — Transfer Konveyörü Çalışma
- **Açıklama:** `%M10.0` aktifken `%M12.1` NC kontağı üzerinden `%Q0.4` (`"Trans. Konveyör İleri"`) çıkışını sürer; `%I1.0` (`"Trans. Kon. Dön. Sensörü"`) aktif olduğunda ise `%Q0.5` (`"Trans. Konveyör Geri"`) çıkışını devreye alır.
- **Görsel:**

![FC1 - Network 7](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%207.png)

#### Network 8 — Transfer Konveyörü Döndürme
- **Açıklama:** `%M10.0` aktifken `"Veriler"."Kasadaki Ürün Sayısı" > 3` koşulu sağlandığında ve `%M12.2` (`"Trans. Kon. Mem"`) pasifken `%Q0.6` (`"Trans. Konveyör Döndür"`) çıkışını çalıştırır. `%I0.6` (`"Sensör 4"`) düşen kenarında (`N`, `%M11.3`) `%M12.2` hafızasını `SET` eder.
- **Görsel:** 

![FC1 - Network 8](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%208.png)

#### Network 9 — Silindirli Konveyör 2 Çalışma
- **Açıklama:** `%M10.0` aktifken `%I0.6` (`"Sensör 4"`) üzerinden `%Q0.3` (`"Silindirli Konveyör 2"`) çıkışını başlatır ve mühürler; `%M11.6` (`"Konveyör Gecikmeli Durma"`) NC kontağı açıldığında konveyör çıkışını keser.
- **Görsel:** 

![FC1 - Network 9](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%209.png)

#### Network 10 — Asansöre Taşıma ve Konveyörün Gecikmeli Durması
- **Açıklama:** Ürünün asansör geçişi sırasında erken durma nedeniyle asansöre tam taşınamaması sorununu çözmek için `%M10.0` aktif ve `%I1.1` (`"Asan. Gir. Sensörü"`) NC kontağı üzerinden `TON` (`%DB3`, `"Timer 2"`, `T#1S`) zamanlayıcıyı çalıştırır ve çıkışında `%M11.6` (`"Konveyör Gecikmeli Durma"`) bayrağını üretir.
- **Görsel:** 

![FC1 - Network 10](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%2010.png)

#### Network 11 — İstenilen Ürün Sayısına Ulaşıldığında Sistemi Durdurma
- **Açıklama:** `%M10.0` aktifken `"Veriler"."Toplam Ürün Sayısı" == 13` olduğunda `%M10.2` (`"Sistem Stop Mem"`) hafıza bitini `SET` ederek sistemi durdurma koşulunu oluşturur.
- **Görsel:** 

![FC1 - Network 11](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/S%C3%BCr%C3%BCc%C3%BC%2011.png)

---

### 3. Asansör (`FC2`)

#### Network 1 — Asansör Genel Start
- **Açıklama:** `%I0.0` (`"Start But"`) sinyali ile `%M10.1` (`"Asansör Start Mem"`) hafıza bitini `SET` eder.
- **Görsel:**

![FC2 - Network 1](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%201.png)

#### Network 2 — Asansör Konveyörünü Çalıştırma
- **Açıklama:** `%M10.1` aktifken `%I1.1` (`"Asan. Gir. Sensörü"`) NC kontağı ve `%I1.2` (`"Asan. Çık. Sensörü"`) üzerinden `%Q0.7` (`"Asan. Konveyör İleri"`) çıkışını çalıştırır ve mühürler; çıkış aktifleştiğinde `%M10.3` (`"Acil Stop Mem"`) bitini `RESET` eder.
- **Görsel:**

![FC2 - Network 2](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%202.png)

#### Network 3 — Asansör Yukarı
- **Açıklama:** `%M10.1` aktifken `%I1.2` (`"Asan. Çık. Sensörü"`) NC kontağı ve `"Timer 1".Q` NC kontağı üzerinden `%Q1.1` (`"Asansör Yukarı"`) çıkışını çalıştırır ve mühürler; eşzamanlı olarak `%M12.3` (`"Asansör Yukarı Mem"`) bitini `SET` eder.
- **Görsel:**

![FC2 - Network 3](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%203.png)

#### Network 4 — Asansör Yukarı Çıktığında 3 Saniye Bekleme
- **Açıklama:** `%M10.1`, `%I1.2` ve `%M12.3` (`"Asansör Yukarı Mem"`) aktif olduğunda `TON` (`%DB2`, `"Timer 1"`, `T#3S`) zamanlayıcıyı başlatarak 3 saniyelik bekleme süresini sayar.
- **Görsel:** 

![FC2 - Network 4](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%204.png)

#### Network 5 — Asansör Aşağı
- **Açıklama:** `%M10.1`, `%M12.3` (`"Asansör Yukarı Mem"`) ve `"Timer 1".Q` aktif olduğunda `%Q1.2` (`"Asansör Aşağı"`) çıkışını çalıştırır.
- **Görsel:** 

![FC2 - Network 5](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%205.png)

#### Network 6 — Asansör Yukarıda Hafızasını Resetleme
- **Açıklama:** `%M10.1` ve `%Q1.2` (`"Asansör Aşağı"`) aktifken `TON` (`%DB4`, `"Timer 3"`, `T#10S`) sayar; süre dolduğunda `%M12.3` (`"Asansör Yukarı Mem"`) bitini `RESET` eder ve `TP` (`%DB5`, `"Timer 4"`, `T#5S`) darbe zamanlayıcısını tetikler.
- **Görsel:** 

![FC2 - Network 6](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%206.png)

#### Network 7 — Sistemin Çalışmasını Kaldığı Yerden Devam Ettirme
- **Açıklama:** `%M10.1` aktifken `"Timer 4".Q` yükselen kenarında (`P`, `%M11.7`) `%M12.1` (`"Sil. Kon. 1 Mem"`) bitini `RESET` eder; `"Timer 4".ET >= T#3S` olduğunda `"Veriler"."Kasadaki Ürün Sayısı"` değişkenine `MOVE` ile `1` yazar ve `"Timer 4".ET >= T#5S` olduğunda `%M12.2` (`"Trans. Kon. Mem"`) bitini `RESET` eder.
- **Görsel:** 

![FC2 - Network 7](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Asans%C3%B6r%207.png)

---

### 4. Resetleme (`FC3`)

#### Network 1 — Sistemi En Başa Döndürme
- **Açıklama:** `%I0.2` (`"Reset But"`) aktif olduğunda `%M10.2` (`"Sistem Stop Mem"`) hafıza bitini `RESET` eder ve `MOVE` bloğu ile `"Veriler"."Toplam Ürün Sayısı"` değişkenine `1` değerini aktarır.
- **Görsel:** 

![FC3 - Network 1](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Resetleme.png)

---

### 5. Acil Stop (`FC4`)

#### Network 1 — Acil Stopa Basıldığında Sistemi Durdurma
- **Açıklama:** Simülasyon NC kontak mantığına göre `%I0.1` (`"Acil Stop But"`) aktif olduğunda `%M10.0` (`"Sistem Start Mem"`) ve `%M10.1` (`"Asansör Start Mem"`) hafıza bitlerini `RESET` eder, `%M10.3` (`"Acil Stop Mem"`) bitini `SET` eder.
- **Görsel:** 

![FC4 - Network 1](https://github.com/FurkanCsk/Yapisal-Programlama-ile-Konveyor-ve-Asansor-Otomasyonu/blob/main/Acil%20Stop.png)

---

## Çalıştırma ve Test Adımları
1. TIA Portal projesini açın ve `PLC_1` donanım/tag yapılandırmasını kontrol edin.
2. Programı derleyin (**Compile**) ve **PLCSIM** (veya fiziksel S7-1200) üzerine yükleyin.
3. **Factory I/O** sahnesini açıp Driver ayarlarından PLC bağlantısını kurun.
4. Start butonu (`%I0.0`) ile sistemi başlatarak konveyör akışını, asansör çevrimini, acil stop (`%I0.1`) ve reset (`%I0.2`) fonksiyonlarını test edin.
