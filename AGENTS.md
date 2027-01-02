# Карта аддонов ha-addons

Репозиторий `ha-addons` содержит Home Assistant add-ons. Каждый каталог —
отдельный add-on с `config.yaml`, `Dockerfile` и entrypoint-скриптом, если
он нужен. Порты и опции указаны по `config.yaml`; подробности схемы — там.

## frp

- Каталог: `frp/`
- Назначение: add-on для FRP.
- Версия: 0.0.4
- Ключевые файлы: `config.yaml`, `Dockerfile`, `build.sh`.
- Конфиг: [config.yaml](frp/config.yaml).
- Архитектуры: aarch64, amd64, armhf, armv7, i386.
- init: false.
- Порты/webui: нет (клиентский аддон).
- Опции/схема: нет пользовательских опций в `config.yaml`.

## minidlna

- Каталог: `minidlna/`
- Назначение: add-on для MiniDLNA.
- Версия: 0.0.23
- Ключевые файлы: `config.yaml`, `Dockerfile`, `entrypoint.sh`.
- Конфиг: [config.yaml](minidlna/config.yaml).
- Архитектуры: aarch64, amd64, armhf, armv7, i386.
- init: false.
- Порты/webui: нет отдельных портов в `config.yaml` (host_network: true).
- Опции/схема: нет пользовательских опций в `config.yaml`.

## minio

- Каталог: `minio/`
- Назначение: add-on для MinIO.
- Версия: 0.0.1
- Ключевые файлы: `config.yaml`, `Dockerfile`, `entrypoint.sh`.
- Конфиг: [config.yaml](minio/config.yaml).
- Архитектуры: aarch64, amd64.
- init: false.
- Порты/webui: `9000/tcp` — S3 API, `9001/tcp` — MinIO Console; webui `http://[HOST]:[PORT:9001]`.
- Опции/схема: `root_user` (str), `root_password` (password).

## transmission

- Каталог: `transmission/`
- Назначение: add-on для Transmission.
- Версия: 0.0.8
- Ключевые файлы: `config.yaml`, `Dockerfile`, `entrypoint.sh`.
- Конфиг: [config.yaml](transmission/config.yaml).
- Архитектуры: aarch64, amd64, armhf, armv7, i386.
- init: false.
- Порты/webui: `9091/tcp` — веб-интерфейс Transmission.
- Опции/схема: `proxy_enabled` (bool), `proxy_url` (str?), `no_proxy` (str?).

## webdav

- Каталог: `webdav/`
- Назначение: add-on для WebDAV.
- Версия: 0.0.11
- Ключевые файлы: `config.yaml`, `Dockerfile`, `default.conf`.
- Конфиг: [config.yaml](webdav/config.yaml).
- Архитектуры: aarch64, amd64, armhf, armv7, i386.
- init: false.
- Порты/webui: `80/tcp` — WebDAV.
- Опции/схема: нет пользовательских опций в `config.yaml`.
