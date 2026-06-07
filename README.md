# xBarterHouse

**xBarterHouse**, Paper/Spigot 1.20–1.21+ için premium bir takas tipi market eklentisidir.  
Oyuncular ellerindeki eşyayı listeleyip başka materyaller karşılığında takas edebilir — ekonomiye ihtiyaç yoktur.

---

## Özellikler

- **Eşya-eşyaya takas** — herhangi bir eşyayı listeleyin ve materyal cinsinden fiyat belirleyin (ör. 16 elmas). Sanal ekonomi gerektirmez.
- **GUI pazarı** — 54 slotluk ana menü, otomatik ilan slotları, kenar dekorasyonu ve gezinme butonları.
- **İlanlarım & Süresi Dolanlar** — alt menüler sayesinde aktif ilanlarınızı yönetin veya satılmayan eşyalarınızı geri alın.
- **Dosya tabanlı depolama** — tüm veriler `data.yml` dosyasına kaydedilir. MySQL veya veritabanı kurulumu gerektirmez.
- **Çevrimdışı teslimat** — satıcı çevrimdışıyken takas tamamlanırsa, eşyalar bir sonraki girişte `PlayerJoinEvent` ile teslim edilir.
- **Tamamen çevrilebilir** — her mesaj, başlık, buton ismi ve lore satırı `config.yml` dosyasından yüklenir. Kaynak kodda sabit yazı bulunmaz.
- **Akıllı sekme tamamlama** — `/ah` komutu alt komutları, geçerli miktarları (1, 16, 32, 64) ve tüm `Material` isimlerini önerir.
- **Hex renk desteği** — config dosyasında `&#RRGGBB` notasyonu ile özel RGB renkleri kullanın.
- **İtalik sorunu yok** — tüm item lore ve display name'lerde `ITALIC: false` zorlanır, böylece yazılar düz ve temiz görünür.
- **Harici bağımlılık yok** — Adventure kütüphanesi shaded olarak gömülüdür. At-çalıştır.

---

## Kurulum

1. Son sürüm `xBarterHouse-1.0.0.jar` dosyasını indirin.
2. JAR dosyasını sunucunuzun `plugins/` klasörüne atın.
3. Sunucuyu yeniden başlatın veya `/reload` yapın (yeniden başlatma önerilir).
4. Varsayılan `config.yml` ve boş `data.yml` otomatik olarak oluşturulur.
5. `plugins/xBarterHouse/config.yml` dosyasını düzenleyerek mesajları, renkleri ve GUI ayarlarını özelleştirin.
6. Oyunda `/ah` yazarak marketi açın.

---

## Gereksinimler

- **Java 17+**
- **Paper 1.20+** (veya Adventure API'ye sahip uyumlu bir Spigot çatalı)
- **Başka eklenti gerekmez**

---

## Yapılandırma

Tüm mesajlar, GUI başlıkları, buton isimleri, lore satırları ve market etiketleri `config.yml` içinde tanımlanır.  
Legacy renk kodları için `&`, hex/RGB renkler için `&#RRGGBB` kullanın.  
`%prefix%` yer tutucusu otomatik olarak yapılandırılan prefix ile değiştirilir.

### Örnek `config.yml`

```yaml
prefix: "&b&lxBarterHouse &8» "

messages:
  item-listed: "%prefix%&7Eşyanız başarıyla listelendi! İstenen: &e%amount%x %material%"
  trade-success: "%prefix%&aTAKAS TAMAMLANDI! &7İstediğiniz eşyayı aldınız."
  trade-received: "%prefix%&aTamamlanan bir takastan eşya aldınız!"
  no-permission: "%prefix%&cBu marketi kullanma yetkiniz yok!"
  invalid-price: "%prefix%&cGeçersiz kullanım! Doğrusu: &e/ah sat <miktar> <materyal>"
  invalid-material: "%prefix%&cBelirtilen materyal bulunamadı!"
  air-hand: "%prefix%&cHava satamazsınız! Elinize bir eşya alın."
  not-enough-items: "%prefix%&cYeterli eşyanız yok! &e%amount%x %material% &cgerekli."
  listing-cancelled: "%prefix%&7İlanınız iptal edildi, eşyanız iade edildi."
  item-returned: "%prefix%&7Eşyanız size iade edildi."
  listings-title: "     &8» TAKAS PAZARI «"
  my-listings-title: "     &8» İLANLARIM «"
  expired-title: "     &8» EŞYALARIM «"
  no-listings: "&7Hiç aktif ilanınız yok."
  no-expired: "&7Alınacak eşyanız yok."
  full-inventory: "%prefix%&cEnvanteriniz dolu! Eşyalar yere düştü."
  help-menu:
    - "&8&m----------------------------------------"
    - "  &b&lKOMUTLAR"
    - ""
    - "  &b/ah &8- &7Pazar arayüzünü açar."
    - "  &b/ah sat <miktar> <materyal> &8- &7Eldeki eşyayı listeler."
    - "  &b/ah yardim &8- &7Yardım menüsünü gösterir."
    - "&8&m----------------------------------------"

gui-settings:
  border-item: "GRAY_STAINED_GLASS_PANE"

  expired-orders:
    material: "POISONOUS_POTATO"
    name: "&c&lSÜRESİ DOLANLAR"
    lore:
      - "&7Satılmayan veya süresi"
      - "&7dolan eşyalarınızı alın."
    slot: 48

  my-listings:
    material: "BOOK"
    name: "&b&lAKTİF İLANLARIM"
    lore:
      - "&7Şu anda takasta olan"
      - "&7eşyalarınızı yönetin."
    slot: 50

  author-info:
    material: "PLAYER_HEAD"
    name: "&#FF6B9D&lEKLENTI &f&lby &#00D4FF&lEMIRLQQ1"
    lore:
      - "&#2A2A2A&m------------------------------"
      - "  &#FF5555&lSÜRÜM 1.0.0"
      - "&#2A2A2A&m------------------------------"
    slot: 49

market-tags:
  separator: "&8--------------------------------"
  info-title: "&e&lTAKAS BİLGİSİ:"
  seller: "&7▶ Satıcı: &f%seller%"
  demanded-price-format: "&7▶ İstenen: &b%amount%x &e%material%"
  separator-2: "&8--------------------------------"
  click-to-trade: "&a&l[!] TAKASI KABUL ET"
  click-to-cancel: "&c&l[!] İLANI İPTAL ET"
```

---

## Dosya yapısı

```
plugins/xBarterHouse/
  ├── config.yml          # Tüm mesajlar, GUI ayarları, market etiketleri
  ├── data.yml            # Otomatik oluşturulur: aktif ilanlar, süresi dolanlar, bekleyen teslimatlar
  └── xBarterHouse.jar    # Eklentinin kendisi
```

---

## Veri depolama

Tüm veriler `data.yml` dosyasına YAML formatında kaydedilir.  
Bölümler:

- `active-listings` — satıcı bilgisi, istenen materyal/miktar ve eşya verisi (Base64) ile birlikte mevcut ilanlar.
- `expired-items` — satıcılara iade edilmiş ancak henüz alınmamış eşyalar.
- `pending-deliveries` — çevrimdışı oyunculara bir sonraki girişlerinde teslim edilmeyi bekleyen eşyalar.

Veriler sunucu kapanışında (`onDisable`) otomatik kaydedilir.

---

## Lisans

MIT — varsa [LICENSE](LICENSE) dosyasına bakın.

---

## Yazar

**EMIRLQQ1**
