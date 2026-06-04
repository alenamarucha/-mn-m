# Продукти Bright Data — огляд

## Proxy Networks

Чотири типи проксі-серверів для різних задач.

| Продукт | Розмір мережі | Ціна від | Для чого |
|---------|--------------|---------|---------|
| Residential Proxies | 400M+ IP | $5.04/GB | Обхід блокувань, геотаргетинг |
| Datacenter Proxies | 770k+ IP | $0.066/GB | Масовий краулінг, швидкість |
| ISP Proxies | 1.3M+ IP | ~$1.3/IP/місяць | Висока довіра + швидкість DC |
| Mobile Proxies | 7M+ IP (3G/4G/5G) | $14.4/GB | Mobile-специфічні дані |

→ Детально: [proxy-networks.md](proxy-networks.md)

---

## Scraping Tools

Інструменти для автоматизованого збору даних.

| Продукт | Суть | Коли використовувати |
|---------|------|---------------------|
| **Web Scraper IDE** | Хмарне середовище + 70+ шаблонів | Готові скрапери без інфраструктури |
| **Scraping Browser** | Headless Chrome у хмарі | JS-важкі сайти, динамічний контент |
| **Web Unlocker API** | Автообхід CAPTCHA і блоків | Коли сайт блокує звичайні запити |

→ Детально: [scraping-tools.md](scraping-tools.md)

---

## Datasets

Готові структуровані дані без необхідності скрапити самому.

- **Dataset Marketplace** — 120+ доменів, від Amazon до LinkedIn.
- **Custom Datasets** — замовна збірка за конкретними параметрами.
- **Delivery Options** — чотири режими доставки (Full / Latest / New / New+Changed).

Ціни: від $0.001 до $0.10+ за запис; підписки від $500/місяць.

→ Детально: [datasets.md](datasets.md)

---

## SERP API

Структуровані результати пошукових систем (Google, Bing та ін.) без парсингу HTML.

- Підтримка 195 країн і таргетинг до рівня міста.
- Автоматичне парсення; bandwidth не тарифікується.
- Pay-as-you-go від $3/CPM; плани від $10/місяць.

→ Детально: [serp-api.md](serp-api.md)

---

## MCP Server (новинка 2025)

Bright Data MCP Server дозволяє LLM-агентам (Claude, GPT та ін.) безпосередньо викликати інструменти Bright Data (Web Unlocker, Scraping Browser, SERP API) через Model Context Protocol. Усуває потребу у кастомному клейовому коді між AI і веб-скрапінгом.
