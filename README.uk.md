# Awesome MCP Ukraine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Каталог серверів [Model Context Protocol](https://modelcontextprotocol.io) для українських сервісів, даних і мови.

[English](README.md) | Українська

Українські банки, магазини, реєстри й суди вже мають MCP-сервери, але у великих світових списках їх майже немає. Тут вони зібрані в одному місці, щоб Claude, ChatGPT, Cursor та інші MCP-клієнти могли працювати з Україною.

⭐ Якщо список став у пригоді, поставте репозиторію зірку: так його легше знайдуть інші.

**Позначки**

- 🏢 офіційний: сервер підтримує сам сервіс. Без 🏢 це проєкт спільноти, не пов'язаний із сервісом.
- ☁️ віддалений: публічна адреса, нічого встановлювати не треба
- 🏠 локальний: запускаєте або розгортаєте самі

Посилання востаннє перевірено у грудні 2026 року.

Список веде автор [zapit](#робота-і-карєра), одного із серверів у ньому.

## Зміст

- [Покупки та ритейл](#покупки-та-ритейл)
- [Банки, платежі та фінанси](#банки-платежі-та-фінанси)
- [Доставка, e-commerce і каси](#доставка-e-commerce-і-каси)
- [Робота і кар'єра](#робота-і-карєра)
- [Публічні закупівлі](#публічні-закупівлі)
- [Держава і відкриті дані](#держава-і-відкриті-дані)
- [Право і суди](#право-і-суди)
- [Компанії та страхування](#компанії-та-страхування)
- [Освіта](#освіта)
- [Українська мова і мовлення](#українська-мова-і-мовлення)
- [Транспорт](#транспорт)
- [Тривоги і відключення світла](#тривоги-і-відключення-світла)
- [Хостинг та інструменти розробника](#хостинг-та-інструменти-розробника)
- [Культура і побут](#культура-і-побут)
- [Яких серверів бракує](#яких-серверів-бракує)
- [Схожі списки](#схожі-списки)
- [Як додати сервер](#як-додати-сервер)
- [Ліцензія](#ліцензія)

## Покупки та ритейл

- [Сільпо](https://ai-factory.silpo.ua/) 🏢 ☁️ - Каталог, кошик, історія замовлень, бонуси та доставка для покупця Сільпо після входу (40 інструментів, OAuth). Адреса `https://mcp.silpo.ua/mcp`.
- [mono-ecom](https://dev.ua/news/monobank-zapustyv-vlasnyi-mcp-konektor-1792234620) 🏢 ☁️ - Конектор monobank для monomarket і monobazar: пошук і порівняння товарів, кошик, оголошення. Адреса `https://ai.monoecom.tech/mcp`.
- [Стейки Карпат](https://mcp.karpatysteaks.com/) 🏢 ☁️ - Магазин крафтового м'яса: каталог із цінами й наявністю, доставка, заявки на замовлення, які підтверджує менеджер. Акаунт не потрібен.
- [pereplata-mcp](https://github.com/tikhonovd1981/pereplata-mcp) 🏢 ☁️ - Щоденні ціни на продукти у 22 мережах супермаркетів. Адреса `https://pereplata.com.ua/mcp`.
- [atb-mcp](https://github.com/ArturLys/atb-mcp) 🏠 - АТБ: ціни й залишки в обраному магазині, порівняння ціни за одиницю, акції, список під бюджет, заміни, кошик, обране й самовивіз. Пошук і ціни працюють без акаунта.
- [silpo-mcp](https://github.com/imunproductive/silpo-mcp) 🏠 - Сервер спільноти для silpo.ua, з'явився раніше за офіційний.
- [rozetka-mcp](https://github.com/joshua-light/rozetka-mcp) 🏠 - Пошук у каталозі Rozetka, лише читання.
- [autoria-mcp](https://github.com/yevhen-kalyna/autoria-mcp) 🏠 - Маркетплейс вживаних авто AUTO.RIA: пошук, перегляд оголошень, середні ціни. Потрібен API-ключ.
- [olx-mcp (l-margiela)](https://github.com/l-margiela/olx-mcp) 🏠 - Пошук оголошень OLX і деталі оголошення з даними продавця, для olx.ua та ще чотирьох країн OLX.
- [OLX-MCP (Harsh-2002)](https://github.com/Harsh-2002/OLX-MCP) 🏠 - Пошук на OLX, деталі та фото оголошень для України та ще восьми країн, у вигляді Docker-образу. Без акаунта і ключа.

## Банки, платежі та фінанси

- [monobank-mcp-server](https://github.com/akutishevsky/monobank-mcp-server) 🏠 - Персональний API monobank: курси валют, рахунки, виписки. Потрібен ваш особистий токен.
- [monobank-mcp](https://github.com/serhiizghama/monobank-mcp) 🏠 - Open API monobank разом із вебхуками та корпоративним API.
- [monobank-mcp-server (narkov)](https://github.com/narkov/monobank-mcp-server) 🏠 - 46 інструментів для персонального, еквайрингового (Plata by Mono) і корпоративного API.
- [liqpay-mcp](https://github.com/serhiizghama/liqpay-mcp) 🏠 - Платежі LiqPay (ПриватБанк).
- [privat24-business-mcp-server](https://github.com/narkov/privat24-business-mcp-server) 🏠 - Приват24 для бізнесу (API Автоклієнт): залишки, виписки, створення платежів, курси ПриватБанку. Потрібен API-токен.
- [wayforpay-mcp](https://github.com/rmarinsky/wayforpay-mcp) 🏠 - WayForPay: транзакції, рахунки, повернення, регулярні платежі.
- [nbu-mcp-server](https://github.com/narkov/nbu-mcp-server) 🏠 - API Національного банку: курси валют, банківська статистика, макропоказники (38 інструментів).
- [mcp-nbu-ua](https://github.com/pipeworx-io/mcp-nbu-ua) ☁️ - Публічна статистика НБУ без ключа.
- [central-bank-mcp](https://github.com/AllRates-Today/central-bank-mcp) 🏠 ☁️ - Офіційні курси гривні НБУ з датою встановлення курсу, поряд з іншими центробанками для порівняння; остання таблиця доступна без ключа. Адреса `https://allratestoday.com/api/mcp`.
- [mfoxa-mcp](https://github.com/alexandrrzk-ctrl/mfoxa-mcp) 🏢 ☁️ - Каталог ліцензованих мікрофінансових організацій України, лише читання. Адреса `https://mfoxa.com.ua/api/mcp`.
- [podatky-ua-mcp](https://github.com/kraiwen23/podatky-ua-mcp) 🏢 ☁️ - Калькулятори Податки UA: єдиний податок, військовий збір і ЄСВ для ФОП 1–3 груп, зарплата брутто ↔ на руки, мінімальна зарплата та інші показники 2025–2027; без ключа. Адреса `https://podatky-mcp.kraiw.workers.dev/mcp`.

## Доставка, e-commerce і каси

- [Нова пошта](https://mcp.novapost.com/mcp) 🏢 ☁️ - Нова пошта для вашого акаунта клієнта: відділення й поштомати, вартість і терміни доставки, трекінг, наклейки та інші PDF, посилання на оплату, створення й видалення відправлень, в Україні та за кордон (15 інструментів, OAuth). Створення й видалення відправлень — лише після вашого підтвердження. Адреса `https://mcp.novapost.com/mcp`.
- [nova-poshta-mcp](https://github.com/semantykaAI/nova-poshta-mcp) 🏠 - API Нової пошти 2.0 за OAuth, розгортається на власному Cloudflare Workers: міста, відділення, трекінг.
- [novaposhta-mcp](https://github.com/myradostudio/novaposhta-mcp) 🏠 - Нова пошта, лише читання: трекінг, відділення, поштомати, терміни доставки.
- [carrier-api](https://github.com/shopanaio/carrier-api) 🏠 - Типізований клієнт API Нової пошти з MCP-сервером.
- [ukrposhta-mcp-server](https://github.com/narkov/ukrposhta-mcp-server) 🏠 - Укрпошта: трекінг, адреси, наклейки, відділення.
- [ua-mcp](https://github.com/btw-hash/ua-mcp) 🏠 - Нова пошта, Укрпошта і monobank у семи інструментах лише для читання.
- [OkShef](https://github.com/WinTende/okshef-mcp) 🏢 ☁️ - Раніше FOPilot. Нова пошта, Prom, Rozetka, Хорошоп, KeyCRM, Checkbox і monobank для ФОПів, які продають онлайн. Є безкоштовний план, потрібен вхід. Адреса `https://okshef.com/mcp`.
- [horoshop-mcp (ecomkit)](https://github.com/ecomkit-com-ua/horoshop-mcp) 🏠 - API магазину на Хорошопі: замовлення, каталог, покупці, вебхуки.
- [horoshop-mcp (IgorShutko)](https://github.com/IgorShutko/horoshop-mcp) 🏠 - API та адмінка Хорошопу для власників магазинів.
- [keycrm-mcp (IvanKlymenko)](https://github.com/IvanKlymenko/keycrm-mcp) 🏠 - KeyCRM: товари, залишки, замовлення, покупці, воронки.
- [keycrm-mcp (myradostudio)](https://github.com/myradostudio/keycrm-mcp) 🏠 - KeyCRM: читання замовлень, покупців і воронок; створення лідів вмикається окремо.
- [keycrm-mcp-go](https://github.com/grengojbo/keycrm-mcp-go) 🏠 - KeyCRM на Go: замовлення, покупці, товари, залишки, оплати.
- [keycrm-mcp (IgorShutko)](https://github.com/IgorShutko/keycrm-mcp) 🏠 - KeyCRM: ліди, воронки, замовлення.
- [checkbox-mcp](https://github.com/myradostudio/checkbox-mcp) 🏠 - ПРРО Checkbox: чеки, зміни, X/Z-звіти, товари.
- [smartkasa-mcp-server](https://github.com/1212bogdan/smartkasa-mcp-server) 🏠 - ПРРО SmartKasa: магазини, термінали, чеки (58 інструментів).

## Робота і кар'єра

- [zapit](https://zapit.work/agents) 🏢 ☁️ - Український ринок IT-вакансій (30 000+ активних): пошук вакансій, зарплати за стеком і рівнем, що вчити далі. Один інструмент, `ask_zapit`, OAuth. Адреса `https://zapit.work/mcp`.
- [Djinni](https://djinni.co/my/integrations/ai/) 🏢 ☁️ - Djinni для вашого акаунта кандидата: пошук вакансій і підбір під профіль, відгуки із супровідним листом і CV, адаптованим під вакансію, відповіді рекрутерам, зміни профілю й підписок, статистика зарплат. Відгуки, відповіді та зміни профілю — лише після вашого підтвердження. OAuth. Адреса `https://djinni.co/mcp`.
- [djinni-mcp-dev](https://github.com/Kiri7z/djinni-mcp-dev) 🏠 - Пошук вакансій на Djinni, зіставлення з профілем кандидата, чернетки відгуків.

## Публічні закупівлі

- [prozorro-mcp-server](https://github.com/VladyslavMykhailyshyn/prozorro-mcp-server) 🏠 - Тендери Prozorro за назвою організації або кодом ЄДРПОУ.
- [prozorro-mcp (kotiniiqq)](https://github.com/kotiniiqq/prozorro-mcp) 🏠 - Відкриті тендери, плани, конкуренти й ризики з локальної копії даних Prozorro. Також CLI.
- [prozorro-mcp (XSlaidx)](https://github.com/XSlaidx/prozorro-mcp) 🏠 - Пошук тендерів, дедлайни та статистика за галузями.
- [Torhy](https://github.com/WinTende/torhy-mcp) 🏢 ☁️ - Тендери Prozorro та європейського TED: оголошення, документи, ціни договорів, сповіщення. Є безкоштовний план, потрібен вхід. Адреса `https://torhy.com.ua/mcp`.
- [prozorro-sale-mcp-server](https://github.com/VladyslavMykhailyshyn/prozorro-sale-mcp-server) 🏠 - Прозорро.Продажі, лише читання: аукціони з продажу державного майна.
- [mcp-prozorro](https://github.com/pipeworx-io/mcp-prozorro) і [mcp-prozorro-sale](https://github.com/pipeworx-io/mcp-prozorro-sale) ☁️ - Prozorro та Прозорро.Продажі без ключа.

## Держава і відкриті дані

- [ukrainian-stats-mcp-server](https://github.com/VladyslavMykhailyshyn/ukrainian-stats-mcp-server) 🏠 - Набори даних Держстату (stat.gov.ua).
- [Open-Data-MCP](https://github.com/AnatoliiBalakiriev/Open-Data-MCP) 🏠 - Запити до data.gov.ua з перевірюваним джерелом кожної відповіді.
- [mcp-data-ua](https://github.com/pipeworx-io/mcp-data-ua) ☁️ - CKAN-каталог data.gov.ua.
- [mcp-ukraine-public-spending](https://github.com/pipeworx-io/mcp-ukraine-public-spending) ☁️ - Платіжні транзакції Державної казначейської служби.
- [ukraine-territorial-mcp](https://github.com/Ukraine-Territorial-MCP/ukraine-territorial-mcp) ☁️ - Адміністративно-територіальні одиниці (КАТОТТГ), місцеві ради та їхні відкриті дані.

## Право і суди

- [lex](https://github.com/tggo/lex) 🏠 - Українське законодавство як граф знань (RDF/ELI, SPARQL, повнотекстовий пошук).
- [Mitralex](https://www.mitralex.com/uk/mcp/) 🏢 ☁️ - Законодавство на дату, судові рішення, позиції Верховного Суду, податкові консультації (OAuth). Адреса `https://mcp.mitralex.com/mcp`.
- [yurko](https://github.com/prodelt/yurko) 🏠 - Право України та ЄС, практика ЄСПЛ і Суду ЄС; кожну цитату звіряє з офіційним текстом.
- [mcp-ukrainian-law](https://github.com/Merit-Legal/mcp-ukrainian-law) 🏢 ☁️ - Merit: законодавство на будь-яку дату, практика Верховного Суду, реєстри компаній, податкові та професійні реєстри. Адреса `https://law.merit.legal/mcp`.
- [ua-case-assistant](https://github.com/nycruslan/ua-case-assistant) 🏠 - Навички для Claude та MCP-сервер над data.rada і джерелами Верховного Суду.
- [court-decisions-mcp](https://github.com/Ukraine-Territorial-MCP/court-decisions-mcp) ☁️ 🏠 - Експериментальний: метадані свіжих судових рішень із відкритих даних ЄДРСР.
- [Motyv](https://motyv.ai/mcp-dlya-yurystiv/) 🏢 ☁️ - Позиції Верховного Суду й апеляції з дослівними цитатами, судові рішення всіх інстанцій, законодавство, практика ЄСПЛ, профілі суддів і перевірка контрагентів (OAuth). Адреса `https://mcp.motyv.ai/mcp`.

## Компанії та страхування

- [finzvitnist-mcp](https://github.com/tikhonovd1981/finzvitnist-mcp) 🏢 ☁️ - Фінансова звітність, власники та перевірка понад 500 000 українських компаній. Адреса `https://finzvitnist.com.ua/mcp`.
- [TEHET](https://tehet.com.ua/en/mcp) 🏢 ☁️ - Орієнтовні ціни на автоцивілку (ОСЦПВ), Зелену картку та пальне, без входу. Адреса `https://mcp.tehet.com.ua/mcp`.

## Освіта

- [eZVO](https://dev.ua/en/news/novyi-trend-vid-torhivli-do-osvity-ukrainska-systema-upravlinnia-osvitnim-protsesom-ezvo-takozh-zapustyla-vlasnyi-mcp-server-1788161723) 🏢 ☁️ - Інформаційна система університету: розклад, оцінки й борги для студентів, заняття для викладачів (22 операції лише для читання, OAuth).
- [ukraine-schools-mcp](https://github.com/Ukraine-Territorial-MCP/ukraine-schools-mcp) 🏠 - Школи, громади та освітні бюджети.

## Українська мова і мовлення

- [ukr-vitalinguist-mcp](https://github.com/vitalinguist/ukr-vitalinguist-mcp) 🏢 🏠 - Перевірка граматики, виявлення суржику, питомі відповідники (обгортка над API ukr.vitalinguist.com).
- [pravopys](https://github.com/skupriienko/pravopys) 🏠 - Лінтер і форматер за українським правописом 2026 року з MCP-сервером на 12 інструментів.
- [ua-slang-mcp](https://github.com/ChuprinaDaria/ua-slang-mcp) 🏠 - Сучасна українська інтернет-мова.
- [promin-tts](https://github.com/Karnemorkon/promin-tts) 🏠 - Синтез українського мовлення (Rust, ONNX), Wyoming і MCP.
- [dUAbby](https://github.com/potribsale/duabby-claude-plugins) 🏢 ☁️ - AI-дубляж і синтез мовлення українською та ще п'ятьма мовами, плагін для Claude Code. Платні кредити.

## Транспорт

- [timetable-api-node](https://github.com/vbhjckfd/timetable-api-node) 🏢 ☁️ 🏠 - Громадський транспорт Львова в реальному часі від lad.lviv.ua: зупинки, маршрути, рух транспорту. Адреса `https://api.lad.lviv.ua/mcp`.

## Тривоги і відключення світла

- [frontline-compass-mcp](https://github.com/thefrontlinecompass/frontline-compass-mcp) 🏢 🏠 - Frontline Compass: поточний стан повітряних тривог у кожній області України, а також новини про війну з джерелами і трекери. Без ключа.
- [kyiv-alerts](https://github.com/YoYoZ/kyiv-alerts) 🏠 - Запис історії повітряних тривог у Києві на власному сервері, з MCP-інтерфейсом лише для читання.
- [power-outage-api](https://github.com/antondziuin/power-outage-api) 🏠 - Графіки відключень світла від ДТЕК, Yasno та обленерго на власному сервері, з пошуком за адресою і MCP-ендпоінтом лише для читання.
- [blackout-tracker-mcp](https://github.com/AIckathon-2025-08/blackout-tracker-mcp) 🏠 - Графіки відключень ДТЕК і нагадування перед відключенням, лише Дніпропетровська область.

## Хостинг та інструменти розробника

- [admtools-mcp](https://github.com/hlebtkachenko/admtools-mcp) 🏠 - adm.tools (ukraine.com.ua / hosting.xyz): домени, DNS, пошта, білінг.
- [ukraine.com.ua-mcp](https://github.com/sanyo4ever/ukraine.com.ua-mcp) 🏠 - Той самий API хостингу: каталог із 679 задокументованих дій із пошуком, усе через один загальний інструмент.
- [rombik](https://github.com/OlexiyOdarchuk/rombik) 🏢 ☁️ 🏠 - Блок-схеми з коду за ДСТУ 19.701-90 / ISO 5807. Адреса `https://rombik.app/mcp` або локальний CLI.

## Культура і побут

- [mcp-ukrainian-calendar](https://github.com/ChuprinaDaria/mcp-ukrainian-calendar) 🏠 - Український язичницький народний календар: свята, божества, народна мудрість, обереги за датою народження.
- [ua-food-mcp](https://github.com/SaychukAndriy/ua-food-mcp) 🏠 - База українських продуктів і їхньої поживності (548 позицій) із калькулятором страв.

## Яких серверів бракує

Сервіси, для яких станом на грудень 2026 року не було публічного MCP-сервера ні на GitHub, ні в [офіційному реєстрі MCP](https://registry.modelcontextprotocol.io). Написали такий? Відкривайте pull request. Для кожного є [issue](https://github.com/eugene-kyrychenko/awesome-mcp-ukraine/issues) для обговорення.

- Укрзалізниця: розклад і квитки
- ПриватБанк і Приват24 для фізичних осіб
- Дія
- Work.ua і robota.ua
- Helsi і Tabletki.ua: лікарі та ліки

## Схожі списки

- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Найбільший світовий список.
- [punkpeye/awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) - Лише віддалені сервери.
- [chernivtsijs/made-in-ukraine](https://github.com/chernivtsijs/made-in-ukraine) - Open source від українських розробників.
- [grem11n/awesome-it-communities-ua](https://github.com/grem11n/awesome-it-communities-ua) - Українські IT-спільноти.

## Як додати сервер

Відкрийте pull request, який додає один рядок у відповідний розділ обох файлів, `README.md` і `README.uk.md`:

```
- [Назва](посилання) 🏢 ☁️ - Що він робить, одним реченням. Адреса `https://...` для віддалених серверів.
```

Сервер підходить, якщо він працює з українським сервісом, українськими даними або українською мовою, має README чи сторінку документації з інструкцією підключення і не є демо-застосунком поверх іншого сервера. Ставте 🏢 лише тоді, коли сервер підтримує сам сервіс, а ☁️ лише за наявності публічної адреси, до якої може підключитися будь-хто.

## Ліцензія

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Наскільки це дозволяє закон, автори відмовилися від усіх авторських і суміжних прав на цей список. Сервери зі списку мають власні ліцензії.
