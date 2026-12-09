# Рассказ о себе: созвон с техническими специалистами

## Какая нужна глубина

Сам рассказ занимает 3–4 минуты (≈550 слов EN). На каждый проект приходится задача, ключевое решение и как проверяли результат. Названия технологий звучат только там, где из них видно решение. Остальное раскрывается, если спросят: ниже есть подсказки, что можно уверенно рассказать на втором уровне, а где честно сказать «не помню» или «не знаю».

Почему такой порядок:

1. **eCommerce** — основной блок, примерно половина рассказа. Одна площадка с 2019 года, три этапа: каталог, интеграции (техлид), маркетинг и AI. Это показывает, что ты знаешь домен изнутри и вырос на нём до лида.
2. **Empire of Bloom** — коротко, как пример FDE-цикла с AI-агентами: проблема клиента, решение, человек контролирует изменения, ответы проверяли эксперты.
3. **Xnata** — тоже commerce: MCP и evals на своей платформе с платными пилотами.

Цифр, которые Денис убрал из резюме, в тексте нет. Если готов называть их вслух, вставить можно так: «about 70% of inquiries» в абзац про ассистента и «a team of twelve» в абзац про интеграции.

## EN

I'm a hands-on engineer, mostly .NET and Python. Most of my recent work is e-commerce, and over the last couple of years it has shifted towards AI systems inside the client's operations.

**Cross-border marketplace, since 2019.** I've worked on one marketplace for about seven years, moving between teams, so I've seen it from the catalog to the customer.

I started on the catalog. I added SKU variants and bundles across materials and other attributes, and split packaging into its own service so another team could build a packaging generator on it.

Then, as technical lead, I ran the channel integrations: global marketplaces and social networks, including Facebook, Instagram and Shopify, so new products could be advertised and sold there. We synced catalog feeds, ads, orders and stock. Every channel had its own catalog format, rate limits and auth, and stock drifted between systems. I designed a shared catalog model with an adapter per channel and API version, a RabbitMQ queue that respects each API's limits, and scheduled stock reconciliation.

Now I'm with the marketing department. The marketplace runs an AI assistant in chat and messenger bots: it answers questions about products, orders, delivery and promotions, and hands off to an operator when it can't help. It runs on locally hosted open-weight models, chosen for cost. My part was the analytics: I linked every inquiry to its processing record in ClickHouse, so marketing, management and the company's clients see what shoppers ask, which inquiries the assistant handled and the real token usage.

On the marketing platform, brands reach their customers through automated workflows, SMS, email and push. I added chat and voice input for building audience segments and shadow-tested a recommender. I moved segments out of the retail database into a dedicated service and replaced full recalculations with incremental ones. I also prepared messaging for peak traffic: fixed deadlocks and out-of-memory failures, added batching for ClickHouse, tuned autoscaling and load-tested delivery. For deliverability, I set up a backup email provider with automatic failover from SendGrid.

**AI agents for grow containers.** In 2025 I spent six months on a separate client. Operators configured every device in a container by hand, so testing an idea like "extend the light day by 20%" meant reconfiguring every lamp. I built two agents: one turns a growing hypothesis into proposed device settings, and the other explains failures from documentation and the container's readings and drafts an incident report. Nothing is applied until an operator confirms it, and hard limits block dangerous values. Agronomists reviewed the answers, and it was piloted on experimental containers.

**Xnata.** This is my own multi-tenant commerce platform, with two B2B clients on paid pilots. The AI part is an MCP gateway: agents call platform tools with API keys and scopes, and see only what the caller is allowed to see within one tenant. I use it with agents to fill catalogs and set up storefronts, and I evaluated search and assistant answers with OpenEvals.

The common thread: I work inside the client's process, I know how commerce works from catalog to marketing, and I build the systems myself.

## RU

Я hands-on инженер, в основном .NET и Python. Большая часть моей недавней работы — e-commerce, и последние пару лет она сместилась в сторону AI-систем внутри процессов клиента.

**Трансграничная торговая площадка, с 2019 года.** Я работаю на одной площадке около семи лет и переходил между командами, так что видел её от каталога до покупателя.

Начинал с каталога. Добавил SKU-варианты и комплекты по материалам и другим атрибутам и вынес упаковки в отдельный сервис, чтобы другая команда строила на нём генератор упаковок.

Потом техлидом вёл интеграции с каналами: мировыми маркетплейсами и соцсетями, включая Facebook, Instagram и Shopify, чтобы новые товары можно было рекламировать и продавать там. Синхронизировали фиды каталога, рекламу, заказы и остатки. У каждого канала свой формат каталога, лимиты и авторизация, а остатки расходились между системами. Я спроектировал единую модель каталога с адаптером под каждый канал и версию API, очередь в RabbitMQ с учётом лимитов каждого API и сверку остатков по расписанию.

Сейчас я в маркетинговом отделе. У площадки есть AI-ассистент в чат- и мессенджер-ботах: он отвечает на вопросы о товарах, заказах, доставке и акциях и передаёт разговор оператору, когда не может помочь. Работает на локально развёрнутых open-weight моделях, выбранных ради стоимости. Моя часть — аналитика: я связал каждое обращение с записью о его обработке в ClickHouse, и маркетинг, руководство и клиенты компании видят, о чём спрашивают покупатели, какие обращения закрыл ассистент и реальный расход токенов.

Через маркетинговую платформу бренды общаются со своими клиентами: автоматические сценарии, SMS, email и push. Я добавил чат и голосовой ввод для построения сегментов аудитории и прогнал рекомендер в shadow-режиме. Вынес сегменты из розничной базы в отдельный сервис и заменил полные пересчёты инкрементальными. Подготовил рассылки к пиковым нагрузкам: убрал deadlock'и и падения по памяти, добавил батчинг для ClickHouse, настроил автомасштабирование и провёл нагрузочные тесты доставки. Для доставляемости подключил резервного email-провайдера с автопереключением с SendGrid.

**AI-агенты для контейнерных ферм.** В 2025 году я полгода работал на отдельного клиента. Операторы настраивали каждое устройство в контейнере вручную, поэтому проверить идею вроде «продлить световой день на 20 %» значило перенастроить каждую лампу. Я сделал двух агентов: первый превращает гипотезу о выращивании в предлагаемые настройки устройств, второй объясняет сбои по документации и показаниям контейнера и готовит черновик отчёта об инциденте. Ничего не применяется без подтверждения оператора, а жёсткие пределы блокируют опасные значения. Ответы проверили агрономы, пилот прошёл на экспериментальных контейнерах.

**Xnata.** Это моя мультитенантная commerce-платформа, на ней два B2B-клиента на платных пилотах. AI-часть — MCP-шлюз: агенты вызывают инструменты платформы с API-ключами и scope'ами и видят только то, что разрешено вызывающему, в пределах одного клиента. Я использую его с агентами для заполнения каталогов и настройки витрин, а поиск и ответы ассистента оценивал в OpenEvals.

Общее у этих проектов: я работаю внутри процесса клиента, знаю, как устроена коммерция от каталога до маркетинга, и строю системы сам.

## Если спросят глубже

Тут то, что подтверждено и что можно уверенно раскрыть на втором уровне. Ответы короткие, по 2–3 фразы.

### eCommerce

| Вопрос | О чём рассказать |
|---|---|
| Зачем отдельный сервис упаковок? | Чтобы другая команда могла построить на нём генератор упаковок, не завязываясь на каталог |
| Как не упереться в лимиты API каналов? | Все исходящие запросы идут через очередь в RabbitMQ, которая соблюдает лимиты каждого API. Адаптер под каждый канал и версию API поверх единой модели каталога |
| Как боролись с расхождением остатков? | Сверка остатков по расписанию между площадкой и каналами |
| Что в аналитике ассистента? | Каждое обращение связано с записью о его обработке: о чём спрашивали, что закрыл ассистент, что обработала локальная модель, фактический расход токенов. Отчёты — веб-страницы, на почту приходит уведомление со ссылкой. Читатели: маркетологи, руководство, клиенты компании |
| Почему локальные модели? | Стоимость инференса; ресурсы у компании были. Использовали Qwen, DeepSeek, Llama и меняли их по мере выхода более сильных. Качество ответов проверяла отдельная команда |
| Что дал отдельный сервис сегментов? | Сегменты вынесены из розничной базы в своё хранилище; от них отвязаны финансовые расчёты, акции, карусели и баннеры. Теневые динамические сегменты, инкрементальные пересчёты вместо полных, проверка правил, пресеты, read-only сегменты для стандартных сценариев |
| AI в маркетинговой платформе | Чат и голосовой ввод для построения сегментов, shadow-тесты рекомендера, отдельный ML batch endpoint |
| Подготовка к пикам | Ускорил запуск сценариев и статистику, убрал deadlock'и и OOM, батчинг и буферы для ClickHouse, HPA, нагрузочные тесты доставки |
| Доставляемость сообщений | SMS переведены на кампании 10DLC, двойной opt-in, расширенный список стоп-слов. Resend как резервный email-провайдер с автопереключением с SendGrid, проверки здоровья домена отправителя |
| Мониторинг | Grafana-дашборды по эффективности маркетинга, алерты на низкий объём отправок по каналу, повторы push и watchdog, сокращение ложных алертов |
| Инфраструктура платформы | Переход на .NET 10, секреты в Vault, Redis Sentinel, отдельный кластер RabbitMQ для уведомлений, консолидация RDS, начат переезд на CloudNativePG, партиционирование таблиц исходящих сообщений |

### Empire of Bloom и Xnata

| Вопрос | О чём рассказать |
|---|---|
| Почему человек подтверждает каждое изменение? | Агент управляет физическими устройствами. Ошибка стоит урожая или оборудования, поэтому модель только предлагает, а применение — после подтверждения и в жёстких пределах, которые модель не может обойти |
| Архитектура агентов | Semantic Kernel с Azure OpenAI и локальными open-weight моделями. Индексация по расписанию: документы → текст → фрагменты → эмбеддинги → Qdrant. Состояние контейнеров из PostgreSQL. Kubernetes на собственной инфраструктуре компании |
| Связь с контейнерами | Нестабильная мобильная сеть. MQTT-клиент на плате переводит команды в Modbus по RS-485, брокер принимает данные устройств и синхронизирует их с базой |
| Как защищён MCP-шлюз Xnata? | API-ключи и scope'ы; шлюз ходит в платформу через gRPC, агент видит только права вызывающего и данные своего клиента |
| Пример оптимизации в Xnata | Рендерер витрины отдельно запрашивал детали товаров, уже пришедших в листинге, потому что в ответе не было галереи. Добавил галерею в ответ сервиса каталога, сначала выкатил сервис, потом переключил рендерер, проверил трейсы в проде |
| Как работаешь с AI-агентами в разработке? | Codex по нескольким репозиториям, общие правила и контекст в Git, хуки проверяют правила поставки; спецификация → отдельные MR → ревью диффов и тестов → проверка пайплайна и витрин после merge |

## Где честно сказать «не помню» или «не делал»

Здесь лучше сразу обозначить границу, чем импровизировать:

- **Устройство RAG ассистента площадки** (источники, переиндексация, векторная БД). Опирайся на резюме: твоя часть — аналитика. Про сам ассистент подтверждено только это: RAG по каталогу и справочным материалам, качество ответов проверяла отдельная команда.
- **Метрики эффекта** интеграций, маркетинговой платформы, PPC Entourage и пилотов Xnata. Цифр нет или они под NDA, так и сказать.
- **Название и детали клиента площадки** под NDA: «трансграничная торговая площадка».
- **Какая модель эмбеддингов в Empire of Bloom.** Название сейчас не вспомнишь, так и скажи. Не стоит угадывать.
- **Оценка агентов Empire of Bloom** была одним прогоном, регрессионного набора не было. Если спросят, как бы сделал сейчас: держал бы этот датасет как регрессионный набор и прогонял на каждом изменении промптов и моделей.
- **Чат для покупателей в Xnata** в тестировании, живая модель к нему не подключена.
- **Kubernetes и Terraform в Xnata** не используются. Kubernetes был в Empire of Bloom, интеграциях и маркетинговой платформе, Terraform — в Empire of Bloom.
