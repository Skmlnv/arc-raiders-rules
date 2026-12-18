# ARC Raiders Voice Chat — Mihomo / Clash Meta Rulesets (.mrs)

Набор правил (`.mrs`) для ядра **Mihomo** (Clash Meta), позволяющий пускать через прокси **только голосовой чат ARC Raiders** (Epic Online Services), оставляя саму игру на прямом соединении (`DIRECT`).

<img width="521" height="205" alt="Снимок экрана — 2026-12-18 в 16 39 35" src="https://github.com/user-attachments/assets/6b3fa972-0e27-4121-ab76-ca6e88bd63c2" />

## Состав

- `arc-domain.mrs` — домены сигналинга голосового чата (behavior: `domain`).
- `arc-ip.mrs` — IP-адреса голосовых серверов (behavior: `ipcidr`).

## Подключение в `config.yaml`

### 1. Провайдеры правил (`rule-providers`)

```yaml
rule-providers:
  arc-voice@domain: { <<: *domain, url: [https://raw.githubusercontent.com/Skmlnv/arc-raiders-rules/main/arc-domain.mrs](https://raw.githubusercontent.com/Skmlnv/arc-raiders-rules/main/arc-domain.mrs) }
  arc-voice@ipcidr: { <<: *ipcidr, url: [https://raw.githubusercontent.com/Skmlnv/arc-raiders-rules/main/arc-ip.mrs](https://raw.githubusercontent.com/Skmlnv/arc-raiders-rules/main/arc-ip.mrs) }
```

*(Предполагается, что в конфиге уже объявлены якоря `*domain` и `*ipcidr`.)*

### 2. Группа прокси (`proxy-groups`)

Убедитесь, что у выбранного прокси-сервера (в proxy-providers) включена поддержка **UDP** (`udp: true`).

```yaml
proxy-groups:
  - name: ARC Raiders 🎙️
    type: select
    icon: https://arcraiders.com/favicon.ico
    proxies: [Fallback, DIRECT]
```

### 3. Правила маршрутизации (`rules`)

Добавьте в **самый верх** блока `rules` (выше блокировки QUIC и общих списков CDN/AWS):

**Вариант для консоли / отдельного устройства (например, PS5):**

```yaml
rules:
  - AND,((SRC-IP-CIDR,IP_КОНСОЛИ/32),(OR,((RULE-SET,arc-voice@domain),(RULE-SET,arc-voice@ipcidr,no-resolve)))),ARC Raiders 🎙️
  - SRC-IP-CIDR,IP_КОНСОЛИ/32,DIRECT # Добавляйте строку, если нужно весь остальной трафик этого устройства пустить в DIRECT
```

*(Замените `IP_КОНСОЛИ/32` на статический IP вашей консоли с маской `/32`.)*

**Вариант для всей сети:**

```yaml
rules:
  - OR,((RULE-SET,arc-voice@domain),(RULE-SET,arc-voice@ipcidr,no-resolve)),ARC Raiders 🎙️
```
