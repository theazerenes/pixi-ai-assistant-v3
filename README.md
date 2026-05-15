# PIKSEL AI Assistant v3

ESP32-S2 Mini tabanlı, ST7735 TFT ekran ve MAX4466 mikrofon ile çalışan çok fonksiyonlu bir masaüstü asistan.

## Donanım

| Bileşen | Açıklama |
|---------|----------|
| **ESP32-S2 Mini** | Ana kontrolcü |
| **ST7735** | 1.8" 160x128 SPI TFT ekran |
| **MAX4466** | Elektret mikrofon amplifikatör modülü |
| 4x Buton | AI, Yukarı, Aşağı, Menü |

## Pin Bağlantıları

| ESP32-S2 | ST7735     | MAX4466 | Butonlar     |
|----------|------------|---------|--------------|
| GPIO 1   | LED        |         |              |
| GPIO 2   | SCLK       |         |              |
| GPIO 4   | MOSI       |         |              |
| GPIO 6   | DC         |         |              |
| GPIO 8   | RST        |         |              |
| GPIO 10  | CS         |         |              |
| GPIO 7   |            | OUT    |              |
| GPIO 33  |            |         | AI           |
| GPIO 35  |            |         | UP           |
| GPIO 37  |            |         | DOWN         |
| GPIO 39  |            |         | MENU         |

## Özellikler

- **Dijital Saat** - NTP ile otomatik zaman, Türkçe gün isimleri
- **Dolar/Euro Kuru** - ExchangeRate API ile canlı veri
- **Bitcoin/Ethereum** - BTCTurk API ile anlık fiyat
- **Görev Listesi** - Google Apps Script üzerinden hatırlatıcılar
- **AI Sesli Asistan** - MAX4466 ile ses kaydı, Gemini API ile yanıt
- **Slayt Yönetimi** - Gösterilecek slaytları aç/kapa
- **Otomatik Geçiş** - 12 saniyede bir slayt değişimi

## API Anahtarları

Kodu yüklemeden önce aşağıdaki değişkenleri güncelleyin:

- `ssid` / `password` - WiFi bilgileriniz
- `apiKey` - Google Gemini API anahtarı
- `exKey` - ExchangeRate-API anahtarı
- `scriptURL` - Google Apps Script URL'si (görev listesi için)

## Kütüphaneler

- Adafruit GFX
- Adafruit ST7735
- ArduinoJson
- base64 (ESP32 built-in)
- WiFi / HTTPClient (ESP32 built-in)

## Lisans

MIT
