# ha-addons

Репозиторий Home Assistant add-ons. Каждый каталог — отдельный add-on с
`config.yaml`, `Dockerfile` и entrypoint-скриптом, если он нужен. Подробная
карта каталогов и ключевых файлов — в [AGENTS.md](AGENTS.md).

| Add-on | Назначение | Версия | Каталог |
| --- | --- | --- | --- |
| frp | Проброс сервисов через FRP | 0.0.4 | [`frp/`](frp/) |
| minidlna | DLNA-сервер MiniDLNA | 0.0.23 | [`minidlna/`](minidlna/) |
| minio | S3-совместимое хранилище MinIO | 0.0.1 | [`minio/`](minio/) |
| transmission | BitTorrent-клиент Transmission | 0.0.8 | [`transmission/`](transmission/) |
| webdav | WebDAV-сервер | 0.0.11 | [`webdav/`](webdav/) |
