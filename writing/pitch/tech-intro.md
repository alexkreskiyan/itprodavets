# Рассказ о себе: созвон с техническими специалистами

## Какая нужна глубина

Сам рассказ занимает 3–4 минуты (≈530 слов EN). На каждый проект приходится задача, ключевое решение и как проверяли результат. Названия технологий звучат только там, где из них видно решение. Остальное раскрывается, если спросят: ниже есть подсказки, что можно уверенно рассказать на втором уровне, а где честно сказать «не помню» или «не знаю».

Почему такой порядок:

1. **Empire of Bloom** — самый «FDE-шный» кейс: пришли к проблеме клиента, предложили решение, сделали руками, человек контролирует изменения, ответы проверяли эксперты.
2. **eCommerce** показывает работу внутри клиентского продукта и техлидство.
3. **Xnata** — MCP и evals плюс осознанный компромисс с инфраструктурой.

Цифр, которые Денис убрал из резюме, в тексте нет. Если готов называть их вслух, вставить можно так: «about 70% of inquiries» в абзац про ассистента и «a team of twelve» в абзац про интеграции.

## EN

I'm a hands-on engineer, mostly .NET and Python, and for the last few years my work has been building AI systems inside client operations. Let me go through three projects.

**AI agents for grow containers.** The client builds smart containers for growing plants. Operators configured every device by hand: light, watering, climate. So testing an idea like "extend the light day by 20%" meant reconfiguring every lamp. We proposed agents, and I built two of them over six months in 2025. The first turns a growing hypothesis into proposed device settings, using the client's plant-growth data, the operations docs and the container's current state. Nothing is applied until an operator confirms it, and hard limits block dangerous values: you can't pour more water than the tank holds. The second agent does RAG over documentation and maintenance logs, pulls the container's readings as structured data, and returns an explanation with sources plus a draft incident report. It runs on Semantic Kernel with Azure OpenAI and locally hosted open-weight models, Qdrant refreshed by a scheduled indexing job, and Kubernetes on the company's own hardware. A big part of the work was outside the model: containers sit on unstable mobile networks, so after trying several devices I settled on an on-board MQTT client that translates commands to Modbus over RS-485. For quality, I built a dataset of real device and connectivity failures and ran an evaluation against it, and agronomists reviewed the answers. It was piloted on experimental containers at the client's test site.

**Cross-border marketplace.** I've been on this marketplace since 2019, moving between teams. As technical lead I ran the channel integrations with Facebook, Instagram and Shopify: catalog feeds, ads, orders and stock. Every channel had its own format, rate limits and auth, and stock drifted between systems. I designed a shared catalog model with an adapter per channel and API version, a RabbitMQ queue that respects each API's limits, and scheduled stock reconciliation. Now I'm in the marketing department. The company runs an AI assistant in chat and messenger bots on local open-weight models, chosen for cost. My part was the analytics: I linked every inquiry to its processing record in ClickHouse, so marketing and management see what shoppers ask, what the assistant handled and the real token usage. On the marketing platform I added chat and voice input for building audience segments, moved segments to a dedicated service with incremental recalculation, and prepared messaging for peak traffic.

**Xnata.** This is my own multi-tenant commerce platform: .NET microservices, and two B2B clients on paid pilots. The AI part is an MCP gateway. It turns agent tool calls into platform gRPC calls, with API keys and scopes, so an agent sees only what the caller is allowed to see within one tenant. I use it with agents to fill catalogs and set up storefronts. I evaluated semantic search and assistant answers with OpenEvals and traced them in Langfuse. It runs on Docker. Kubernetes is prepared, but at the current load it doesn't pay off yet.

The common thread: I work inside the client's process, build the system myself, and keep a human in control where a mistake is expensive.

## RU

Я hands-on инженер, в основном .NET и Python. Последние годы строю AI-системы внутри процессов клиента. Расскажу про три проекта.

**AI-агенты для контейнерных ферм.** Клиент делает умные контейнеры для выращивания растений. Операторы настраивали каждое устройство вручную: свет, полив, климат. Поэтому проверить идею вроде «продлить световой день на 20 %» значило перенастроить каждую лампу. Мы предложили агентов, и за полгода в 2025 году я сделал двух. Первый превращает гипотезу о выращивании в предлагаемые настройки устройств, опираясь на данные клиента о росте растений, эксплуатационную документацию и текущее состояние контейнера. Ничего не применяется без подтверждения оператора, а жёсткие пределы блокируют опасные значения: нельзя залить воды больше объёма бака. Второй агент делает RAG по документации и журналам обслуживания, берёт показания контейнера как структурированные данные и выдаёт объяснение со ссылками на источники и черновик отчёта об инциденте. Под капотом Semantic Kernel с Azure OpenAI и локально развёрнутыми open-weight моделями, Qdrant, который обновляет индексация по расписанию, и Kubernetes на собственном железе компании. Большая часть работы была вне модели: контейнеры работают через нестабильную мобильную связь, и после нескольких вариантов устройств я остановился на MQTT-клиенте на плате, который переводит команды в Modbus по RS-485. Для проверки качества я собрал датасет реальных сбоев устройств и связи, прогнал по нему агентов, а ответы проверили агрономы. Пилот прошёл на экспериментальных контейнерах на полигоне клиента.

**Трансграничная торговая площадка.** На этой площадке я с 2019 года, переходил между командами. Техлидом вёл интеграции с Facebook, Instagram и Shopify: фиды каталога, реклама, заказы и остатки. У каждого канала свой формат, лимиты и авторизация, а остатки расходились между системами. Я спроектировал единую модель каталога с адаптером под каждый канал и версию API, очередь в RabbitMQ с учётом лимитов каждого API и сверку остатков по расписанию. Сейчас я в маркетинговом отделе. У компании есть AI-ассистент в чат- и мессенджер-ботах на локальных open-weight моделях, выбранных ради стоимости. Моя часть — аналитика: я связал каждое обращение с записью о его обработке в ClickHouse, и маркетинг с руководством видят, о чём спрашивают покупатели, что закрыл ассистент и реальный расход токенов. В маркетинговой платформе добавил чат и голосовой ввод для построения сегментов аудитории, вынес сегменты в отдельный сервис с инкрементальным пересчётом и подготовил рассылки к пиковым нагрузкам.

**Xnata.** Это моя мультитенантная commerce-платформа: микросервисы на .NET и два B2B-клиента на платных пилотах. AI-часть — MCP-шлюз. Он превращает вызовы инструментов агентом в gRPC-вызовы платформы с API-ключами и scope'ами, так что агент видит только то, что разрешено вызывающему, в пределах одного клиента. Я использую его с агентами для заполнения каталогов и настройки витрин. Семантический поиск и ответы ассистента оценивал в OpenEvals и трассировал в Langfuse. Платформа работает в Docker. Kubernetes подготовлен, но при текущей нагрузке пока не окупается.

Общее у этих проектов: я работаю внутри процесса клиента, строю систему сам и оставляю контроль за человеком там, где ошибка стоит дорого.

## Если спросят глубже

Тут то, что подтверждено и что можно уверенно раскрыть на втором уровне. Ответы короткие, по 2–3 фразы.

| Вопрос | О чём рассказать |
|---|---|
| Почему человек подтверждает каждое изменение? | Агент управляет физическими устройствами. Ошибка стоит урожая или оборудования, поэтому модель только предлагает, а применение — после подтверждения и в жёстких пределах, которые модель не может обойти |
| Откуда знания у агентов? | PDF, wiki, тикеты, база растений. Данные о растениях собрали специалисты клиента. Индексация по расписанию: документы → текст → фрагменты → эмбеддинги → Qdrant. Состояние контейнеров — из PostgreSQL |
| Почему локальные модели? | Стоимость инференса; ресурсы у компании были. На площадке использовали Qwen, DeepSeek, Llama и меняли их по мере выхода более сильных |
| Как устроена связь с контейнерами? | Нестабильная мобильная сеть. MQTT-клиент на плате переводит команды в Modbus по RS-485, брокер принимает данные устройств и синхронизирует их с базой |
| Fleet tracking и диагностика (2022–23) | Телеметрию и отчёты оставил в Go-бэкенде, а удалённую диагностику, оповещения о сбоях и OTA-обновления прошивок вынес в отдельный .NET-сервис. Вёл команду до релиза |
| Как защищён MCP-шлюз? | API-ключи и scope'ы; шлюз ходит в платформу через gRPC, агент видит только права вызывающего и данные своего клиента |
| Пример оптимизации в Xnata | Рендерер витрины отдельно запрашивал детали товаров, уже пришедших в листинге, потому что в ответе не было галереи. Добавил галерею в ответ сервиса каталога, сначала выкатил сервис, потом переключил рендерер, проверил трейсы в проде |
| Конкурентные правки | Сохранение темы проверяет ожидаемую ревизию и `xmin` в PostgreSQL; на `409 Conflict` редактор показывает диалог: загрузить серверную версию или сохранить свои правки отдельным черновиком. Интеграционные тесты на одновременную запись |
| Как работаешь с AI-агентами в разработке? | Codex по нескольким репозиториям, общие правила и контекст в Git, хуки проверяют правила поставки; задача → спецификация → отдельные MR → ревью диффов и тестов → проверка пайплайна и витрин после merge |
| Маркетинговая платформа: что было с нагрузкой? | Ускорил запуск сценариев и статистику, убрал deadlock'и и OOM, добавил батчинг и буферы для ClickHouse, настроил HPA, провёл нагрузочные тесты. Резервный email-провайдер Resend с автопереключением с SendGrid |

## Где честно сказать «не помню» или «не делал»

Здесь лучше сразу обозначить границу, чем импровизировать:

- **Устройство RAG ассистента площадки** (источники, переиндексация, векторная БД). Опирайся на резюме: твоя часть — аналитика. Про сам ассистент подтверждено только это: RAG по каталогу и справочным материалам, качество ответов проверяла отдельная команда.
- **Какая модель эмбеддингов в Empire of Bloom.** Название сейчас не вспомнишь, так и скажи. Не стоит угадывать.
- **Оценка агентов Empire of Bloom** была одним прогоном, регрессионного набора не было. Если спросят, как бы сделал сейчас: держал бы этот датасет как регрессионный набор и прогонял на каждом изменении промптов и моделей.
- **Метрики эффекта** интеграций, PPC Entourage и пилотов Xnata. Цифр нет или они под NDA, так и сказать.
- **Чат для покупателей в Xnata** в тестировании, живая модель к нему не подключена.
- **Kubernetes и Terraform в Xnata** не используются. Kubernetes был в Empire of Bloom и на маркетинговой платформе, Terraform — в Empire of Bloom.
