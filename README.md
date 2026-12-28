# Awesome MCP Ukraine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of [Model Context Protocol](https://modelcontextprotocol.io) servers for Ukrainian services, data and language.

Ukrainian banks, shops, registries and courts now have MCP servers, but the big global lists carry almost none of them. This list collects them in one place, so Claude, ChatGPT, Cursor and other MCP clients can work with Ukraine.

⭐ If the list saved you a search, star the repo: it helps others find it.

English | [Українська](README.uk.md)

**Legend**

- 🏢 official: run by the service itself. No 🏢 means a community project, not affiliated with the service.
- ☁️ remote: public hosted endpoint, nothing to install
- 🏠 local: you run or deploy it yourself

Links last checked in December 2026.

Disclosure: this list is maintained by the author of [zapit](#jobs-and-career), one of the listed servers.

## Contents

- [Shopping and retail](#shopping-and-retail)
- [Banking, payments and finance](#banking-payments-and-finance)
- [Delivery, e-commerce and cash registers](#delivery-e-commerce-and-cash-registers)
- [Jobs and career](#jobs-and-career)
- [Public procurement](#public-procurement)
- [Government and open data](#government-and-open-data)
- [Law and courts](#law-and-courts)
- [Companies and insurance](#companies-and-insurance)
- [Education](#education)
- [Ukrainian language and speech](#ukrainian-language-and-speech)
- [Transport](#transport)
- [Alerts and power outages](#alerts-and-power-outages)
- [Hosting and developer tools](#hosting-and-developer-tools)
- [Culture and lifestyle](#culture-and-lifestyle)
- [Wanted servers](#wanted-servers)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Shopping and retail

- [Silpo](https://ai-factory.silpo.ua/) 🏢 ☁️ - Catalog, cart, order history, loyalty bonuses and delivery for the signed-in Silpo customer (40 tools, OAuth). Endpoint `https://mcp.silpo.ua/mcp`.
- [mono-ecom](https://dev.ua/news/monobank-zapustyv-vlasnyi-mcp-konektor-1792234620) 🏢 ☁️ - monobank's connector for monomarket and monobazar: search and compare products, manage the cart and listings. Endpoint `https://ai.monoecom.tech/mcp`.
- [Karpaty Steaks](https://mcp.karpatysteaks.com/) 🏢 ☁️ - Craft-meat shop: catalog with prices and stock, delivery info, order requests confirmed by a manager. No account needed.
- [pereplata-mcp](https://github.com/tikhonovd1981/pereplata-mcp) 🏢 ☁️ - Daily grocery prices across 22 Ukrainian supermarket chains. Endpoint `https://pereplata.com.ua/mcp`.
- [atb-mcp](https://github.com/ArturLys/atb-mcp) 🏠 - ATB Market: prices and stock in a chosen shop, unit-price comparison, promos, shopping lists fitted to a budget, substitutes, cart, favourites and pickup orders. Search and prices need no account.
- [silpo-mcp](https://github.com/imunproductive/silpo-mcp) 🏠 - Community silpo.ua server, predates the official one.
- [rozetka-mcp](https://github.com/joshua-light/rozetka-mcp) 🏠 - Read-only Rozetka catalog search.
- [autoria-mcp](https://github.com/yevhen-kalyna/autoria-mcp) 🏠 - AUTO.RIA used-car marketplace: search, listing lookup, average prices. Needs an API key.
- [olx-mcp (l-margiela)](https://github.com/l-margiela/olx-mcp) 🏠 - OLX listing search and listing details with seller info, for olx.ua and four other OLX countries.
- [OLX-MCP (Harsh-2002)](https://github.com/Harsh-2002/OLX-MCP) 🏠 - OLX search, listing details and photos for Ukraine and eight other countries, shipped as a Docker image. No account or key.

## Banking, payments and finance

- [monobank-mcp-server](https://github.com/akutishevsky/monobank-mcp-server) 🏠 - monobank personal API: exchange rates, accounts, statements. Needs your personal token.
- [monobank-mcp](https://github.com/serhiizghama/monobank-mcp) 🏠 - monobank Open API including webhooks and the Corporate API.
- [monobank-mcp-server (narkov)](https://github.com/narkov/monobank-mcp-server) 🏠 - 46 tools across Personal, Acquiring (Plata by Mono) and Corporate APIs.
- [liqpay-mcp](https://github.com/serhiizghama/liqpay-mcp) 🏠 - LiqPay (PrivatBank) payments.
- [privat24-business-mcp-server](https://github.com/narkov/privat24-business-mcp-server) 🏠 - Privat24 for Business (Autoclient API): balances, statements, payment creation, PrivatBank exchange rates. Needs an API token.
- [wayforpay-mcp](https://github.com/rmarinsky/wayforpay-mcp) 🏠 - WayForPay: transactions, invoices, refunds, recurring payments.
- [nbu-mcp-server](https://github.com/narkov/nbu-mcp-server) 🏠 - National Bank of Ukraine API: exchange rates, banking statistics, macro indicators (38 tools).
- [mcp-nbu-ua](https://github.com/pipeworx-io/mcp-nbu-ua) ☁️ - Keyless NBU public statistics.
- [central-bank-mcp](https://github.com/AllRates-Today/central-bank-mcp) 🏠 ☁️ - Official NBU hryvnia rates with the NBU's own rate date, alongside other central banks for comparison; the latest table needs no key. Endpoint `https://allratestoday.com/api/mcp`.
- [mfoxa-mcp](https://github.com/alexandrrzk-ctrl/mfoxa-mcp) 🏢 ☁️ - Read-only catalog of Ukraine's licensed microfinance organisations. Endpoint `https://mfoxa.com.ua/api/mcp`.
- [podatky-ua-mcp](https://github.com/kraiwen23/podatky-ua-mcp) 🏢 ☁️ - Podatky UA tax calculators: FOP single tax, military levy and ESV for groups 1–3, salary gross ↔ net, minimum wage and other 2025–2027 indicators; no key. Endpoint `https://podatky-mcp.kraiw.workers.dev/mcp`.

## Delivery, e-commerce and cash registers

- [Nova Poshta](https://mcp.novapost.com/mcp) 🏢 ☁️ - Nova Poshta for the signed-in customer: branches and parcel lockers, delivery cost and timing, tracking, labels and other PDFs, payment links, creating and deleting shipments, in Ukraine and abroad (15 tools, OAuth). Creating and deleting shipments waits for your confirmation. Endpoint `https://mcp.novapost.com/mcp`.
- [nova-poshta-mcp](https://github.com/semantykaAI/nova-poshta-mcp) 🏠 - Nova Poshta API 2.0 behind OAuth, self-deployed to Cloudflare Workers: cities, branches, tracking.
- [novaposhta-mcp](https://github.com/myradostudio/novaposhta-mcp) 🏠 - Read-only Nova Poshta: tracking, branches, lockers, delivery estimates.
- [carrier-api](https://github.com/shopanaio/carrier-api) 🏠 - Typed Nova Poshta API client with an MCP server.
- [ukrposhta-mcp-server](https://github.com/narkov/ukrposhta-mcp-server) 🏠 - Ukrposhta: tracking, addresses, labels, post offices.
- [ua-mcp](https://github.com/btw-hash/ua-mcp) 🏠 - Nova Poshta, Ukrposhta and monobank in seven read-only, task-level tools.
- [OkShef](https://github.com/WinTende/okshef-mcp) 🏢 ☁️ - Formerly FOPilot. Nova Poshta, Prom, Rozetka, Horoshop, KeyCRM, Checkbox and monobank for Ukrainian online sellers (FOP). Free plan, sign-in required. Endpoint `https://okshef.com/mcp`.
- [horoshop-mcp (ecomkit)](https://github.com/ecomkit-com-ua/horoshop-mcp) 🏠 - Horoshop store API: orders, catalog, customers, webhooks.
- [horoshop-mcp (IgorShutko)](https://github.com/IgorShutko/horoshop-mcp) 🏠 - Horoshop API and admin panel for store owners.
- [keycrm-mcp (IvanKlymenko)](https://github.com/IvanKlymenko/keycrm-mcp) 🏠 - KeyCRM: products, stock, orders, customers, pipelines.
- [keycrm-mcp (myradostudio)](https://github.com/myradostudio/keycrm-mcp) 🏠 - KeyCRM: read orders, buyers and pipelines; lead creation is opt-in.
- [keycrm-mcp-go](https://github.com/grengojbo/keycrm-mcp-go) 🏠 - KeyCRM in Go: orders, buyers, products, stock, payments.
- [keycrm-mcp (IgorShutko)](https://github.com/IgorShutko/keycrm-mcp) 🏠 - KeyCRM: leads, pipelines, orders.
- [checkbox-mcp](https://github.com/myradostudio/checkbox-mcp) 🏠 - Checkbox PRRO (software cash register): receipts, shifts, X/Z reports, goods.
- [smartkasa-mcp-server](https://github.com/1212bogdan/smartkasa-mcp-server) 🏠 - SmartKasa PRRO: shops, terminals, receipts (58 tools).

## Jobs and career

- [zapit](https://zapit.work/agents) 🏢 ☁️ - Ukrainian IT job market (30,000+ active vacancies): search vacancies, salaries by stack and level, what to learn next. One tool, `ask_zapit`, OAuth. Endpoint `https://zapit.work/mcp`.
- [Djinni](https://djinni.co/my/integrations/ai/) 🏢 ☁️ - Djinni for the signed-in candidate: vacancy search and matching to your profile, applications with a cover letter and a CV tailored to the vacancy, replies to recruiters, profile and job-alert edits, salary stats. Applications, replies and profile changes wait for your confirmation. OAuth. Endpoint `https://djinni.co/mcp`.
- [djinni-mcp-dev](https://github.com/Kiri7z/djinni-mcp-dev) 🏠 - Djinni job discovery, matching against your candidate profile, application drafts.

## Public procurement

- [prozorro-mcp-server](https://github.com/VladyslavMykhailyshyn/prozorro-mcp-server) 🏠 - Prozorro tenders by organisation name or EDRPOU code.
- [prozorro-mcp (kotiniiqq)](https://github.com/kotiniiqq/prozorro-mcp) 🏠 - Open tenders, plans, competitors and red flags from a local copy of Prozorro data. Also a CLI.
- [prozorro-mcp (XSlaidx)](https://github.com/XSlaidx/prozorro-mcp) 🏠 - Tender search, deadlines and sector stats.
- [Torhy](https://github.com/WinTende/torhy-mcp) 🏢 ☁️ - Prozorro and EU TED tenders: notices, documents, award prices, alerts. Free plan, sign-in required. Endpoint `https://torhy.com.ua/mcp`.
- [prozorro-sale-mcp-server](https://github.com/VladyslavMykhailyshyn/prozorro-sale-mcp-server) 🏠 - Read-only Prozorro.Sale: state asset auctions.
- [mcp-prozorro](https://github.com/pipeworx-io/mcp-prozorro) and [mcp-prozorro-sale](https://github.com/pipeworx-io/mcp-prozorro-sale) ☁️ - Keyless Prozorro and Prozorro.Sale.

## Government and open data

- [ukrainian-stats-mcp-server](https://github.com/VladyslavMykhailyshyn/ukrainian-stats-mcp-server) 🏠 - State Statistics Service (stat.gov.ua) datasets.
- [Open-Data-MCP](https://github.com/AnatoliiBalakiriev/Open-Data-MCP) 🏠 - data.gov.ua queries with verifiable provenance.
- [mcp-data-ua](https://github.com/pipeworx-io/mcp-data-ua) ☁️ - data.gov.ua CKAN catalog.
- [mcp-ukraine-public-spending](https://github.com/pipeworx-io/mcp-ukraine-public-spending) ☁️ - State Treasury payment transactions.
- [ukraine-territorial-mcp](https://github.com/Ukraine-Territorial-MCP/ukraine-territorial-mcp) ☁️ - Administrative territories (KATOTTG), local councils and their open data.

## Law and courts

- [lex](https://github.com/tggo/lex) 🏠 - Ukrainian legislation as a knowledge graph (RDF/ELI, SPARQL, full-text search).
- [Mitralex](https://www.mitralex.com/uk/mcp/) 🏢 ☁️ - Legislation by date, court decisions, Supreme Court positions, tax rulings (OAuth). Endpoint `https://mcp.mitralex.com/mcp`.
- [yurko](https://github.com/prodelt/yurko) 🏠 - Ukrainian and EU law, ECHR and CJEU case law; checks every quote against the official text.
- [mcp-ukrainian-law](https://github.com/Merit-Legal/mcp-ukrainian-law) 🏢 ☁️ - Merit: legislation as of any date, Supreme Court practice, company, tax and professional registers. Endpoint `https://law.merit.legal/mcp`.
- [ua-case-assistant](https://github.com/nycruslan/ua-case-assistant) 🏠 - Claude skills plus an MCP server over data.rada and Supreme Court sources.
- [court-decisions-mcp](https://github.com/Ukraine-Territorial-MCP/court-decisions-mcp) ☁️ 🏠 - Experimental: metadata of recent court decisions from the EDRSR open data.
- [Motyv](https://motyv.ai/en/mcp/) 🏢 ☁️ - Supreme Court and appellate positions with verbatim quotes, court decisions of all instances, legislation, ECHR case law, judge profiles and company checks (OAuth). Endpoint `https://mcp.motyv.ai/mcp`.

## Companies and insurance

- [finzvitnist-mcp](https://github.com/tikhonovd1981/finzvitnist-mcp) 🏢 ☁️ - Financial statements, owners and due diligence for 500,000+ Ukrainian companies. Endpoint `https://finzvitnist.com.ua/mcp`.
- [TEHET](https://tehet.com.ua/en/mcp) 🏢 ☁️ - Indicative car insurance (OSCPV, Green Card) and fuel prices, no sign-in. Endpoint `https://mcp.tehet.com.ua/mcp`.

## Education

- [eZVO](https://dev.ua/en/news/novyi-trend-vid-torhivli-do-osvity-ukrainska-systema-upravlinnia-osvitnim-protsesom-ezvo-takozh-zapustyla-vlasnyi-mcp-server-1788161723) 🏢 ☁️ - University information system: schedules, grades and debts for students, classes for teachers (22 read-only operations, OAuth).
- [ukraine-schools-mcp](https://github.com/Ukraine-Territorial-MCP/ukraine-schools-mcp) 🏠 - Schools, territories and education budgets.

## Ukrainian language and speech

- [ukr-vitalinguist-mcp](https://github.com/vitalinguist/ukr-vitalinguist-mcp) 🏢 🏠 - Grammar check, surzhyk detection, authentic phrasing (wraps the ukr.vitalinguist.com API).
- [pravopys](https://github.com/skupriienko/pravopys) 🏠 - Ukrainian orthography 2026 linter and formatter with a 12-tool MCP server.
- [ua-slang-mcp](https://github.com/ChuprinaDaria/ua-slang-mcp) 🏠 - Modern Ukrainian internet language.
- [promin-tts](https://github.com/Karnemorkon/promin-tts) 🏠 - Native Ukrainian text-to-speech (Rust, ONNX), Wyoming and MCP.
- [dUAbby](https://github.com/potribsale/duabby-claude-plugins) 🏢 ☁️ - AI dubbing and text-to-speech in Ukrainian and five other languages, as a Claude Code plugin. Paid credits.

## Transport

- [timetable-api-node](https://github.com/vbhjckfd/timetable-api-node) 🏢 ☁️ 🏠 - Real-time Lviv public transport from lad.lviv.ua: stops, routes, live vehicles. Endpoint `https://api.lad.lviv.ua/mcp`.

## Alerts and power outages

- [frontline-compass-mcp](https://github.com/thefrontlinecompass/frontline-compass-mcp) 🏢 🏠 - Frontline Compass: current air raid alert status for every region of Ukraine, plus sourced war news and trackers. No key.
- [kyiv-alerts](https://github.com/YoYoZ/kyiv-alerts) 🏠 - Self-hosted recorder of Kyiv air raid alert history with a read-only MCP query surface.
- [power-outage-api](https://github.com/antondziuin/power-outage-api) 🏠 - Self-hosted power outage schedules from DTEK, Yasno and regional operators, with address lookup and a read-only MCP endpoint.
- [blackout-tracker-mcp](https://github.com/AIckathon-2025-08/blackout-tracker-mcp) 🏠 - DTEK outage schedules and reminders before an outage, Dnipropetrovsk region only.

## Hosting and developer tools

- [admtools-mcp](https://github.com/hlebtkachenko/admtools-mcp) 🏠 - adm.tools (ukraine.com.ua / hosting.xyz): domains, DNS, email, billing.
- [ukraine.com.ua-mcp](https://github.com/sanyo4ever/ukraine.com.ua-mcp) 🏠 - The same hosting API: a searchable catalog of 679 documented actions behind one generic tool.
- [rombik](https://github.com/OlexiyOdarchuk/rombik) 🏢 ☁️ 🏠 - Code to DSTU 19.701-90 / ISO 5807 flowcharts. Endpoint `https://rombik.app/mcp`, or the local CLI.

## Culture and lifestyle

- [mcp-ukrainian-calendar](https://github.com/ChuprinaDaria/mcp-ukrainian-calendar) 🏠 - Ukrainian pagan folk calendar: holidays, deities, folk wisdom, birth charms.
- [ua-food-mcp](https://github.com/SaychukAndriy/ua-food-mcp) 🏠 - Ukrainian food and nutrition database (548 foods) with a meal calculator.

## Wanted servers

Services that had no public MCP server on GitHub or in the [official MCP Registry](https://registry.modelcontextprotocol.io) as of December 2026. Built one? Open a pull request. Each has an [issue](https://github.com/eugene-kyrychenko/awesome-mcp-ukraine/issues) for discussion.

- Ukrzaliznytsia: train schedules and tickets
- PrivatBank and Privat24 for personal customers
- Diia
- Work.ua and robota.ua
- Helsi and Tabletki.ua: doctors and medicines

## Related lists

- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - The largest global list.
- [punkpeye/awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) - Hosted servers only.
- [chernivtsijs/made-in-ukraine](https://github.com/chernivtsijs/made-in-ukraine) - Open source made by Ukrainian developers.
- [grem11n/awesome-it-communities-ua](https://github.com/grem11n/awesome-it-communities-ua) - Ukrainian IT communities.

## Contributing

Open a pull request that adds one line to the right section of both `README.md` and `README.uk.md`:

```
- [Name](link) 🏢 ☁️ - What it does, in one sentence. Endpoint `https://...` for remote servers.
```

A server belongs here when it works with a Ukrainian service, Ukrainian data or the Ukrainian language, has a README or docs page that says how to connect it, and is not a demo app built on top of another server. Mark 🏢 only when the service runs it itself, ☁️ only when there is a public endpoint anyone can connect to.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the authors have waived all copyright and related rights to this list. The listed servers keep their own licenses.
