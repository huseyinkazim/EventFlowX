# EventFlowX

Outbox/Inbox akışını yerel ortamda çalıştırmak için:

Gereksinimler: Docker Desktop ve .NET 10 SDK.

## 1. Altyapıyı başlat

Docker Desktop açıkken proje klasöründe çalıştır:

```powershell
docker compose up -d
```

Bu komut SQL Server ve RabbitMQ'yu başlatır. İlk açılışta servislerin hazır olması biraz sürebilir. Uygulamaları başlattığında `EventFlowX_Outbox` ve `EventFlowX_Inbox` veritabanları migration'larla otomatik oluşturulur.

- RabbitMQ yönetim ekranı: http://localhost:15672 — `admin` / `admin`
- SQL Server: `localhost,1433` — `sa` / `Admin1234!`

## 2. Host uygulamalarını başlat

Her komutu ayrı bir PowerShell terminalinde çalıştır. İki host örneği farklı portlarda çalışır:

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"; $env:INSTANCE_ID="host-1"; dotnet run --project .\EventFlowX.Host --no-launch-profile -- --urls http://localhost:5216
```

## 3. Consumer'ı başlat

Üçüncü bir PowerShell terminalinde:

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"; $env:INSTANCE_ID="consumer-1"; dotnet run --project .\EventFlowX.Consumer
```

Birden fazla consumer çalıştırmak için aynı komutu başka terminalde farklı `INSTANCE_ID` ile tekrarla.

## 4. Sipariş event'i gönder

İki host'a da `POST /orders` isteği gönder. Endpoint istek gövdesi beklemez:

```powershell
curl.exe -X POST http://localhost:5216/orders
```

Host terminalinde event'in yayınlandığını, consumer terminalinde işlendiğini görebilirsin. Outbox kayıtlarını görmek için:

```powershell
curl.exe http://localhost:5216/events
```

## Durdurma

Uygulamaları çalıştırdığın terminallerde `Ctrl+C`, altyapıyı durdurmak için:

```powershell
docker compose down
```