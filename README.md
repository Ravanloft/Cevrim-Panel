# Çevrim Panel ayarı

Panel, her hesaplamadan önce `ayar.json` dosyasına bakar.

| Ayar | Anlamı |
|---|---|
| `acik` | `true`: açık, `false`: herkese kapalı |
| `mesaj` | Kapalıyken gösterilecek yazı |
| `izinli` | Kullanabilecek personel numaraları, örnek: `[1234, 5678]`. `[]` ise herkes kullanabilir |
| `en_az_surum` | Bundan eski sürümler çalışmaz |

## Değiştirmek için
1. `ayar.json` dosyasını açın, kalem simgesine basın.
2. Değeri değiştirin. Tırnak ve virgüllere dokunmayın.
3. **Commit changes** düğmesine basın.

Değişikliğin herkese ulaşması 5 dakikayı bulabilir. Dosya okunamazsa veya yazım hatası varsa panel kapalı kalır.

Bu depo herkese açıktır. İçine müşteri bilgisi, şifre veya isim yazmayın.
