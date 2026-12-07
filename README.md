# Zabbix + Grafana Ağ İzleme ve Alarm Laboratuvarı

Docker Compose ile tek komutla ayağa kalkan bir **ağ trafiği izleme ve alarm** ortamı.
Zabbix, izlenen makinenin ağ arayüzü metriklerini (`net.if.in` / `net.if.out`) toplar;
Grafana bu metrikleri panolarda görselleştirir ve trafik belirlenen eşiği aştığında
**otomatik e-posta bildirimi** gönderir.

> Bu proje, staj döneminde güvenlik izleme üzerine yaptığım çalışmanın deneyimiyle,
> **kendi kişisel laboratuvar ortamım** olarak sıfırdan hazırlanmıştır. Herhangi bir
> kuruma ait yapılandırma veya veri içermez.

![Grafana panosu](docs/grafana-pano.png)

## Mimari

```mermaid
flowchart LR
    A[zabbix-agent2<br/>izlenen makine] -- metrikler --> S[Zabbix Server]
    S --> DB[(PostgreSQL)]
    W[Zabbix Web / API] --> DB
    G[Grafana] -- Zabbix API --> W
    G -- eşik aşıldı --> M[E-posta bildirimi]
    T[iperf3 trafik testi] -. yük .-> A
```

| Bileşen | Görev | Adres |
|---|---|---|
| Zabbix Server 7.0 | Metrik toplama, trigger'lar | `:10051` |
| Zabbix Web | Yönetim arayüzü ve API | http://localhost:8080 |
| Zabbix Agent 2 | İzlenen makine (eth0 arayüzü) | – |
| PostgreSQL 16 | Zabbix veritabanı | – |
| Grafana 11 + Zabbix eklentisi | Panolar ve alarmlar | http://localhost:3000 |
| iperf3 (test profili) | Kontrollü trafik üretimi | – |

## Özellikler

- **Tek komutla kurulum:** Tüm servisler `docker compose up -d` ile başlar.
- **Kod olarak yapılandırma (provisioning):** Zabbix veri kaynağı, pano ve alarm kuralı
  Grafana açıldığında otomatik yüklenir; elle ayar gerekmez.
- **Ağ trafiği panosu:** eth0 gelen/giden trafik (bit/s), anlık değerler, CPU ve bellek kullanımı.
- **Alarm:** Gelen trafik 30 saniye boyunca **50 Mbit/s** üzerinde kalırsa Grafana Alerting
  e-posta gönderir (SMTP – Gmail uygulama şifresi ile).
- **Tekrarlanabilir test:** iperf3 ile kontrollü trafik artışı oluşturup alarmın
  tetiklendiği uçtan uca doğrulanabilir.

## Kurulum

Gereksinim: [Docker Desktop](https://www.docker.com/products/docker-desktop/)

```bash
git clone https://github.com/Sedanruzun0/zabbix-grafana-monitoring-lab.git
cd zabbix-grafana-monitoring-lab
cp .env.example .env      # Windows: copy .env.example .env
# .env içindeki şifreleri ve e-posta ayarlarını düzenleyin
docker compose up -d
```

İlk açılışta Zabbix veritabanı oluşturulduğu için 1–2 dakika bekleyin.

### Zabbix'te izlenen makineyi bağlama (tek seferlik)

Zabbix'teki hazır **"Zabbix server"** host'u varsayılan olarak `127.0.0.1` adresindeki
ajana bakar. Docker ortamında bunu ajan konteynerine yönlendirin:

1. http://localhost:8080 → kullanıcı `Admin`, şifre `zabbix`
2. **Data collection → Hosts → Zabbix server**
3. Agent arayüzünde **Connect to: DNS**, DNS adı: `zabbix-agent`, port `10050` → **Update**

Birkaç dakika içinde host'un **ZBX** simgesi yeşile döner ve
"Linux by Zabbix agent" şablonu eth0 arayüzünü otomatik keşfeder.

### Grafana

http://localhost:3000 → `.env` içindeki yönetici bilgileriyle giriş yapın.
**Dashboards → Izleme → Ağ Trafiği ve Sistem İzleme** panosu hazır gelir.

## Test senaryosu: trafik artışı ve alarm

```bash
# 1) İzlenen makinede iperf3 sunucusunu başlat (ajanla aynı ağ arayüzünü paylaşır)
docker compose --profile test up -d iperf-server

# 2) 2 dakika boyunca ~200 Mbit/s trafik gönder
docker compose --profile test run --rm iperf-client -c zabbix-agent -t 120 -b 200M
```

Beklenen sonuç:

1. Grafana panosunda gelen trafik grafiği belirgin şekilde yükselir.
2. **Alerting → Alert rules** altında "Yüksek gelen ağ trafiği" kuralı `Firing` durumuna geçer.
3. `.env` içindeki `ALERT_EMAIL` adresine bildirim e-postası gelir.

![Alarm e-postası](docs/alarm-eposta.png)

> **Not:** Orijinal çalışmada trafik artışı, izole bir test ağında ARP spoofing ile
> gerçekleştirilen bir Man-in-the-Middle (MITM) senaryosuyla oluşturulmuştu. Bu depoda
> aynı izleme ve alarm mekanizması, herkesin güvenle tekrarlayabileceği iperf3 trafik
> testiyle gösterilmektedir.

## Dosya yapısı

```
.
├── docker-compose.yml
├── .env.example
└── grafana
    ├── dashboards/ag-trafigi.json          # Pano tanımı
    └── provisioning
        ├── plugins/zabbix.yml              # Zabbix eklentisini etkinleştirir
        ├── datasources/zabbix.yml          # Zabbix API veri kaynağı
        ├── dashboards/dashboards.yml       # Pano sağlayıcısı
        └── alerting/alerting.yml           # E-posta iletişim noktası + alarm kuralı
```

## Gmail ile e-posta bildirimi

1. Google hesabında **2 adımlı doğrulamayı** açın.
2. **Google Hesabı → Güvenlik → Uygulama şifreleri** bölümünden yeni bir şifre oluşturun.
3. `.env` içinde `GF_SMTP_ENABLED=true` yapın, `GF_SMTP_USER` ve `GF_SMTP_PASSWORD`
   alanlarına Gmail adresinizi ve uygulama şifresini yazın.
4. `docker compose up -d grafana` ile Grafana'yı yeniden başlatın.

## Kapatma

```bash
docker compose --profile test down       # servisleri durdur
docker compose --profile test down -v    # verilerle birlikte sil
```

## Kullanılan teknolojiler

Zabbix 7.0 · Grafana 11 · Grafana Zabbix Plugin · PostgreSQL 16 · Docker Compose · iperf3
