# TE0790-03 ↔ Xilinx 14-pin JTAG adaptörü: araştırma notları

Durum: şema ve PCB v1.1-CNC çizildi (KiCad 10.0.3), freze dosyaları `cnc/` klasöründe. Kutu tasarımı sonraki iş.

## 1. TE0790-03, J2 (2x6, 2.54 mm, dişi soket, kartın altında)

Kaynak: `docs/SCH-TE0790-03.PDF` s.1. Sinyal adları varsayılan (DEFAULT) CPLD firmware'i içindir.

| Pin | Ad | Sinyal | Yön (TE0790'a göre) | | Pin | Ad | Sinyal | Yön |
|---|---|---|---|---|---|---|---|---|
| 1 | GND | GND | - | | 2 | GND | GND | - |
| 3 | A | UART RXD | giriş | | 4 | C | **TCK** | çıkış |
| 5 | 3.3V | 3.3 V | S2-4'e bağlı | | 6 | VIO | **VIO** (10 Ω seri, R13) | S2-3'e bağlı |
| 7 | B | UART TXD | çıkış | | 8 | D | **TDO** | giriş |
| 9 | E | LED kontrol | giriş | | 10 | F | **TDI** | çıkış |
| 11 | G | Buton S1 | - | | 12 | H | **TMS** | çıkış |

### DIP anahtar S2

| Anahtar | ON | OFF |
|---|---|---|
| S2-1 | Normal mod, JTAG J2'ye gider | CPLD güncelleme modu |
| S2-2 | Kullanma | **Her zaman OFF** |
| S2-3 | VIO, 3.3 V'a kısa devre | VIO, J2 pin 6'dan gelir |
| S2-4 | 3.3 V USB'den (J2 pin 5 çıkış olur) | 3.3 V, J2 pin 5'ten gelir |

USB'den 3.3 V alınırsa harici yük için en fazla ~100 mA (TRM).

### VIO aralığı: Trenz dokümanları çelişiyor

| Kaynak | VIO |
|---|---|
| `TRM-TE0790-03.pdf` (v.38), Tablo 13 | 1.14 - 3.6 V |
| Ürün sayfası / TRM özellik listesi | 1.8 - 3.3 V |
| Wiki TRM (v.49, 2025-08) | 2.97 - 3.60 V |
| Mutlak maksimum (iki TRM'de de) | **3.75 V** |

3.3 V hedefte sorun yok. 1.8 / 2.5 V hedefte Trenz'den teyit almak gerekir. 5 V VREF kartı bozar.

## 2. Xilinx Platform Cable USB II, 14-pin (2x7, 2.00 mm)

Kaynak: `docs/DS593_Platform_Cable_USB_II_v1.5.1.pdf` s.15 (Şekil 14) ve s.30-32 (Tablo 6).

| Pin | Sinyal | | Pin | Sinyal |
|---|---|---|---|---|
| 1 | NC | | 2 | **VREF** (hedef besler) |
| 3 | GND | | 4 | **TMS** |
| 5 | GND | | 6 | **TCK** |
| 7 | GND | | 8 | **TDO** |
| 9 | GND | | 10 | **TDI** |
| 11 | GND | | 12 | NC |
| 13 | PGND (open-drain) | | 14 | HALT / INIT / WP |

- Hedef karttaki konnektör: Molex 87832-1420 (SMT), 87831-1420 (THT), 87833-1420 (THT, açılı).
- Platform Cable VREF aralığı 1.5 - 5.0 V. TE0790 bunun üst kısmını kaldırmaz.

## 3. Bağlantı tablosu

| Sinyal | TE0790 J2 | Xilinx 14-pin |
|---|---|---|
| TMS | 12 | 4 |
| TCK | 4 | 6 |
| TDO | 8 | 8 |
| TDI | 10 | 10 |
| VIO / VREF | 6 | 2 |
| GND | 1, 2 | 3, 5, 7, 9, 11 |
| PGND, HALT | karşılığı yok | 13, 14 |

## 4. Tasarım tuzakları

1. **2x6 header aynalı.** TE0790 kartın üstüne takılınca, USB yukarıdayken üstten bakışta
   sol sütun 2-4-6-8-10-12, sağ sütun 1-3-5-7-9-11'dir. KiCad'in standart `PinHeader_2x06`
   footprint'inde tek numaralar soldadır. Olduğu gibi kullanılırsa TCK↔UART ve VIO↔3.3 V yer değiştirir.
   Trenz montaj çizimi ve kart fotoğrafıyla doğrulandı.
2. **Besleme çakışması.** Enerjili hedefte S2-3 ON olursa hedefin VREF'i ile TE0790'ın 3.3 V'u yalnızca 10 Ω (R13) üzerinden birbirine bağlanır.
   Hedeften VREF alınırken doğru ayar: S2-1 ON, S2-2 OFF, S2-3 OFF, S2-4 ON. J2 pin 5 hedefe bağlanmamalı.
3. **EEPROM.** FT_PROG ile TE0790'a yazmak Xilinx lisansını siler.

## 5. Mekanik

Üstten bakış, USB yukarıda, M3 delik merkezi (0, 0), +y aşağı (`docs/AD-TE0790-03.PDF`):

- Kart 20.02 x 24.65 mm. Delik sol kenardan 4.78 mm, alt kenardan 20.18 mm.
- 2x6 header merkezi (0, +12.70) mm. Pin 1 (+1.27, +6.35), pin 2 (-1.27, +6.35).
- Standart header ile kartlar arası yükseklik 9.5 mm.

## 6. Tasarım v1.1-CNC

Karar: çıkış konnektörü Platform Cable USB II'nin üzerindekiyle aynı (14-pin 2 mm erkek, kılıflı; DS593 s.12-15).
Kutudan çıkan gri şerit kablo ve telli (flying wire) adaptör olduğu gibi takılır. Kart boyutu TE0790 ile aynı.
Kart CNC frezede 2 katmanlı üretilecek. Delik içi kaplama olmadığı varsayıldı.
Fabrika üretimine göre çizilen v1.0 `_yedek_v1.0_fabrika` klasöründe.

| Ref | Parça | Yüz | Görev |
|---|---|---|---|
| J1 | 2x6 2.54 mm erkek header | üst (lehim altta) | TE0790 buraya takılır |
| J2 | Molex 87832-1420 (SMT) | alt | Platform Cable ile aynı 14-pin çıkış |
| J3 | 1x3 2.54 mm açılı header | üst, sağ üst köşe | UART: GND, RX (TE0790 girişi), TX (TE0790 çıkışı) |
| R1, R3 | 33 Ω 0805 | alt | TCK, TDI'ye seri (Platform Cable içinde 30.1 Ω var) |
| R2 | 33 Ω 1206 | üst | TMS'e seri; UART_TX hattı bacaklarının arasından geçer |
| C1 | 100 nF 0805 | alt | VREF - GND |
| H1 | M3 delik, GND | - | TE0790 deliğiyle aynı hizada |

- J1.5 (3.3 V) bilerek bağlı değil. J1.9, J1.11, J2.1, J2.12, J2.13 (PGND), J2.14 boş. HALT (J2.14) TE0790'da olmadığı için yok.
- v1.0'daki JP1 (PGND-GND köprüsü) kaldırıldı.
- J1 için özel footprint: `TE0790_Adapter:XMOD_2x06_P2.54mm_Carrier` (bkz. tuzak 1).
- J2 footprint'i `..._MountingPegs`: distribütör kayıtlarında 87832-1420 "PCB locator" pimli. Molex çizimi indirilemedi.

### v1.0 ile fark

| | v1.0 | v1.1-CNC |
|---|---|---|
| Sinyal hattı | 0.25 mm (9.8 mil) | 0.40 mm (15.7 mil) |
| VREF hattı | 0.30 mm (11.8 mil) | 0.50 mm (19.7 mil) |
| En dar bakır boşluğu | 0.2 mm kuralı | 0.31 mm (12.2 mil) üstü, ölçüldü |
| GND dolgu boşluğu | 0.25 mm | 0.40 mm |
| Via | 17 adet, 0.6 / 0.3 mm | 7 adet, 1.6 / 0.8 mm, konnektör gövdelerinin dışında |
| J1 hatları | 5 tanesi üst yüzden | hepsi alt yüzden |
| J2 merkezi (sol üst köşeden) | 12.0, 15.25 | 15.0, 15.9 |
| J3 pad 1 | 16.9, 11.06 | 18.3, 1.3 |

### CNC üretimi

Dosyalar `cnc/` klasöründe: F_Cu, B_Cu, Edge_Cuts (Gerber) ve `.drl` (Excellon, mm). Hepsinin sıfırı kartın sol alt köşesi.

- İzolasyon ucu: bakırda kestiği genişlik **en fazla 0.30 mm** olmalı (V uçta genişlik derinlikle artar).
- Matkaplar: 0.8 mm (7 via), 1.0 mm (15 bacak + 2 J2 pim deliği), 3.2 mm (M3; freze ucuyla da açılabilir).
- Alt yüz CAM programında aynalanmalı. İki yüzü hizalamak için en az 2 referans pimi kullan.
- `.drl` dosyası delikleri "plated" diye işaretler; frezede bunun etkisi yok.

### Montaj sırası

1. 7 via deliğinden tel geçir, **iki yüzden** lehimle, kısa kes.
2. R1, R3, C1 (alt), R2 (üst).
3. J2 (alt).
4. J1'i üstten tak, alttan lehimle. J3'ün RX ve TX bacaklarını **üst yüzden** lehimle.
5. TE0790'ı takmadan önce ölç: VREF-GND ve komşu J2 bacakları arasında kısa devre olmamalı.

Lehim maskesi olmayacağı için lehim köprüsü riski yüksek; özellikle J2 (bacak araları 1.0 mm) ve J1.

### Kontroller

- ERC 0; DRC 0 hata, 8 serigrafi uyarısı (CNC'de serigrafi yok, etkisiz); bağlanmamış hat 0; şema/PCB farkı 0.
- Kaplamasız delik varsayımıyla ayrı bağlantı kontrolü: 11 hattın hepsi tamam.
- Pin eşlemesi Trenz şeması ve DS593 ile karşılaştırıldı: doğru.
- Henüz fiziksel olarak denenmedi.

Kutu için ölçüler: kart 20.02 x 24.65 x 1.6 mm; kartlar arası 9.5 mm (standart header ile, TRM);
J2 kılıfı alttan 7.59 mm (DS593); J3 sağ kenardan gövde yaklaşık 2.3 mm, pinler yaklaşık 8.3 mm taşar.

## Kaynaklar

- https://wiki.trenz-electronic.de/display/PD/TE0790+TRM
- https://wiki.trenz-electronic.de/display/PD/TE0790+CPLD
- https://wiki.trenz-electronic.de/display/PD/TE0791+TRM
- https://www.trenz-electronic.de/Downloads/?path=Trenz_Electronic/JTAG_Programmer/TE0790/REV03
- https://docs.amd.com/v/u/en-US/ds593
