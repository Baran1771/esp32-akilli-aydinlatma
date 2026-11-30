
# ESP32 Akıllı Aydınlatma

Bu IoT projesi, ortam ışığını ve hareketi ölçerek bir LED’i kontrol eder. ESP32, BH1750’den lux değerini ve PIR sensöründen hareket durumunu okur. Arduino Cloud dashboard’u üzerinden sistem izlenebilir, LED parlaklığı ayarlanabilir ve manuel ile otomatik mod arasında geçiş yapılabilir.

## Çalışma mantığı

- **Manuel mod:** Dashboard’daki kaydırıcı LED parlaklığını %0–100 arasında ayarlar. %0 LED’i kapatır. ESP32 uyguladığı parlaklığı panele geri bildirir.
- **Otomatik mod:** Ortam karanlıksa ve PIR hareket algılarsa LED %75 parlaklıkta yanar. PIR çıkışı pasif olduktan yaklaşık 10 saniye sonra LED söner. Ölçüm 60 lux veya üstüne çıkarsa LED, sonraki lux okumasında söner.
- **Işık eşikleri:** 40 lux ve altı karanlık, 60 lux ve üstü aydınlık kabul edilir. İki eşik arasında önceki karar korunur.
- **Bağlantı kesintisi:** ESP32 güç almaya devam ettiği ve otomatik mod önceden etkinleştirildiği sürece yerel sensörlerle karar verebilir. Bağlantı geri geldiğinde canlı ölçümler dashboard’da yeniden güncellenir.

## Donanım ve bağlantılar

| Bileşen | Bağlantı |
| --- | --- |
| LED | GPIO25 → LED ve 220 Ω seri direnç → GND |
| BH1750 | VCC → 3V3, GND → GND, SDA → GPIO21, SCL → GPIO22, ADDR → GND (`0x23`) |
| PIR (HC-SR501) | OUT → GPIO27, GND → ortak GND, VCC → 5 V |

LED’in anodu GPIO25 tarafına, katodu GND tarafına bakar. Seri direnç LED’in iki tarafından birine yerleştirilebilir.

## Arduino Cloud değişkenleri

| Değişken | Tür | İzin | Dashboard’daki görevi |
| --- | --- | --- | --- |
| `manuelParlaklik` | Integer | Read & Write | Parlaklık kaydırıcısı, 0–100 |
| `uygulananParlaklik` | Integer | Read Only | ESP32’nin uyguladığı parlaklık |
| `ortamLux` | Float | Read Only | Anlık lux değeri ve geçmiş ölçüm grafiği |
| `hareketAlgilandi` | Boolean | Read Only | PIR hareket göstergesi |
| `otomatikMod` | Boolean | Read & Write | Manuel ve otomatik mod anahtarı |

`ortamLux` için güncelleme ayarı **Periodic, 2 saniye**, diğer değişkenler için **On Change** kullanılır.

## Kurulum

1. Depoyu klonlayın veya **Code → Download ZIP** ile indirin.
2. Arduino IDE’de Espressif’in **esp32** kart paketini ve **ArduinoIoTCloud**, **Arduino_ConnectionHandler** ile **BH1750 (Christopher Laws)** kütüphanelerini kurun.
3. Arduino Cloud’da ESP32’nizi cihaz olarak ekleyin. Bir **Thing** oluşturup cihazı bağlayın ve yukarıdaki beş değişkeni aynı ad, tür ve izinlerle oluşturun.
4. `AkilliAydinlatma` klasöründeki `arduino_secrets.example.h` dosyasını aynı klasöre `arduino_secrets.h` adıyla kopyalayın. Yerel kopyadaki `SECRET_DEVICE_ID`, `SECRET_SSID`, `SECRET_OPTIONAL_PASS` ve `SECRET_DEVICE_KEY` alanlarına kendi bilgilerinizi yazın. Wi-Fi parolanızı ve cihaz anahtarınızı GitHub’a yüklemeyin.
5. `AkilliAydinlatma/AkilliAydinlatma.ino` dosyasını açın. Kart olarak **ESP32 Dev Module** ve kartın bağlı olduğu USB portunu seçin. Kodu derleyip yükleyin.
6. Cihaz **Online** olduğunda dashboard öğelerini tablodaki değişkenlere bağlayın. İsterseniz lux grafiğinin geçmiş ölçümlerini CSV olarak dışa aktarabilirsiniz.

## Test yöntemi

| Test | Beklenen sonuç |
| --- | --- |
| Manuel modda `25 → 100 → 0` gönderin. | Fiziksel LED’in parlaklığı değişir ve uygulanan değer panele döner. |
| BH1750’yi gölgeleyip tekrar aydınlatın. | Lux değeri ve grafik düşüşü ve yükselişi gösterir. |
| Otomatik modda 60 lux veya üzerinde hareket algılatın. | PIR hareketi bildirir, LED sönük kalır. |
| Otomatik modda 40 lux veya altında hareket algılatın. | LED %75 yanar. PIR pasif olduktan yaklaşık 10 saniye sonra söner. |
| Otomatik mod etkin ve USB beslemesi takılıyken Wi-Fi bağlantısını kesin. LED söndükten sonra karanlıkta yeniden hareket algılatın. | LED yerelde tekrar yanar. Wi-Fi geri geldiğinde canlı lux ölçümü panele döner. |

## Hatalı giriş ve sensör verisi

Kod, 0–100 aralığının dışındaki parlaklık komutlarını uygulamaz ve son geçerli çıkış seviyesini korur. Bu davranışın demo testi planlanmıştır. Geçerli lux ölçümü alınamazsa kod otomatik modda LED’i kapalı tutar. Fiziksel sensör hatası ayrıca test edilmemiştir.
