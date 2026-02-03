# AnattaVM Walrus Site

Minimalist, terminal-style decentralized website for the AnattaVM ecosystem, hosted on **Walrus Protocol** via **Sui Mainnet**.

[RU] [Инструкция на русском языке прилагается ниже](#инструкция-на-русском-языке-ru)

---

## 🚀 Features
- **Decentralized Hosting**: Fully hosted on Walrus Protocol.
- **Terminal Aesthetic**: Cyberpunk "cold terminal" UI.
- **Sui Integration**: Ready for Sui Mainnet and SuiNS mapping.

## 🛠 Deployment Guide (Mainnet)

### 1. Prerequisites
- [Walrus CLI](https://docs.wal.app/usage/setup.html) installed and configured.
- [Sui CLI](https://docs.sui.io/devnet/build/install-sui) installed.
- **site-builder** tool installed (`cargo install site-builder`).

### 2. Configuration
The project is pre-configured for Mainnet in `site_config.yaml`.
- Ensure your Sui CLI is set to Mainnet: `sui client switch --env mainnet`
- Update `site_config.yaml` if your wallet path differs (default is `~/.sui/sui_config/client.yaml`).

### 3. Publish
Run the following command from the project root:
```bash
site-builder --config site_config.yaml publish --epochs 1 .
```

After publication, you will receive a **Site Object ID**.
- **Important**: Point your SuiNS name to this Object ID at [suins.io](https://suins.io).

---

## 🔒 Security Notice
**NEVER** commit your `client.yaml`, private keys, or seed phrases. The `.gitignore` included in this repo is configured to prevent accidental uploads of `ws-resources.json` (your unique Site IDs).

---

## Инструкция на русском языке (RU)

### 🚀 О проекте
Минималистичный децентрализованный сайт-визитка в терминальном стиле для экосистемы AnattaVM. Работает на протоколе **Walrus** через **Sui Mainnet**.

### 🛠 Как развернуть в Mainnet

#### 1. Подготовка
- Установите [Walrus CLI](https://docs.wal.app/usage/setup.html).
- Установите [Sui CLI](https://docs.sui.io/devnet/build/install-sui).
- Установите утилиту **site-builder** (`cargo install site-builder`).

#### 2. Настройка
Проект уже содержит конфигурацию для Mainnet в `site_config.yaml`.
- Убедитесь, что ваш Sui CLI переключен на Mainnet: `sui client switch --env mainnet`
- Если ваш путь к кошельку отличается от стандартного, поправьте его в `site_config.yaml` (параметр `wallet`).

#### 3. Публикация
Выполните команду из корня проекта:
```bash
site-builder --config site_config.yaml publish --epochs 1 .
```

После завершения вы получите **Site Object ID**.
- **Важно**: Привяжите это ID к вашему домену в SuiNS на сайте [suins.io](https://suins.io).

### 🔒 Безопасность
**НИКОГДА** не выкладывайте файлы `client.yaml`, приватные ключи или сид-фразы. Текущий `.gitignore` настроен на пропуск файлов `ws-resources.json`, содержащих уникальные ID ваших объектов.
