# Scraping Tools

Три інструменти для автоматизованого збору даних — від простих запитів до повноцінного браузерного рендерингу.

---

## Web Scraper IDE

**Що це:** хмарне середовище розробки (IDE) для написання, тестування і запуску скраперів без власної інфраструктури.

### Ключові можливості
- 70+ готових шаблонів для популярних сайтів (Amazon, LinkedIn, Google Maps та ін.).
- Вбудований Chrome DevTools для дебагу.
- CI/CD інтеграція для регулярних запусків.
- Автоматичний retry, proxy rotation, обробка помилок.
- Виходи: JSON, CSV, Webhook, S3, BigQuery.

### Коли використовувати
Якщо потрібно зібрати структуровані дані з конкретного сайту і немає бажання розгортати власні сервери.

---

## Scraping Browser

**Що це:** повноцінний Headless Chrome, запущений у хмарі Bright Data з вбудованою проксі-ротацією та обходом захисту.

### Ключові можливості
- Підтримує Playwright, Puppeteer, Selenium без змін у коді.
- Автоматично вирішує CAPTCHA.
- Рендеринг JavaScript, клік, скрол, заповнення форм.
- Масштабування: тисячі паралельних сесій.
- Billing — по успішних запитах, без bandwidth-fees.

### Коли використовувати
- Сайти з важким JS (React/Vue SPA, infinite scroll).
- Сайти що блокують headless-браузери (Cloudflare тощо).
- Потрібна взаємодія: логін, навігація, скрол.

### Приклад (Playwright)
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(
        "wss://brd-customer-...:...@brd.superproxy.io:9222"
    )
    page = browser.new_page()
    page.goto("https://example.com")
    print(page.content())
```

---

## Web Unlocker API

**Що це:** API-прошарок, який автоматично обходить блокування, CAPTCHA, fingerprinting і rate limits — і повертає чистий HTML.

### Ключові можливості
- Не потрібен headless browser — відповідь приходить як звичайний HTTP-response.
- Автоматичний вибір оптимального IP і стратегії обходу.
- Підтримка JavaScript rendering за запитом.
- Просте підключення: один endpoint, без зміни логіки скрапера.

### Коли використовувати
- Швидкий збір статичного контенту з захищених сайтів.
- Замінити ручну роботу з proxy + CAPTCHA-solver.

---

## MCP Server (2025)

Bright Data MCP Server — це адаптер між LLM-агентами і продуктами Bright Data через [Model Context Protocol](https://modelcontextprotocol.io/).

### Що дозволяє
- LLM (Claude, GPT) сам вирішує, який інструмент викликати: Web Unlocker, Scraping Browser або SERP API.
- Вся логіка обходу і парсингу — на стороні Bright Data.
- ReAct-паттерн: агент скрапить сторінку → витягує дані → перекладає → зберігає.

### Приклад use case
Мультиагентна система перевірки фактів: один агент шукає через SERP API, другий рендерить через Scraping Browser, третій порівнює результати — і все це без кастомного клейового коду.
