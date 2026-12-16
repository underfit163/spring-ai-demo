# Spring AI Demo

Локальный веб-чат с Gemma. Ответ появляется по частям, история диалога хранится в PostgreSQL, а перед генерацией приложение ищет подходящий фрагмент в собственной базе знаний.

**Java 25 · Spring Boot 3.5.16 · Spring AI 1.1.2 · Ollama · PostgreSQL + pgvector**

## Быстрый старт

Из корня проекта запусти PostgreSQL и Ollama через Docker Compose.

```powershell
docker compose up -d postgres ollama
docker compose exec ollama ollama list
```

При первом запуске Ollama скачивает две модели. Дождись, пока в списке появятся `gemma3:4b-it-q4_K_M` для диалога и `mxbai-embed-large` для векторизации. Ход загрузки виден в `docker compose logs -f ollama`.

Запусти приложение на JDK 25 через Maven Wrapper.

```powershell
.\mvnw.cmd spring-boot:run
```

Открой [чат](http://localhost:8080), создай диалог и задай вопрос по одному из [текстов базы знаний](src/main/resources/knowledgebase/). Затем задай уточняющий вопрос в том же чате, чтобы проверить память.

## Как проходит запрос

![Цепочка обработки запроса в порядке выполнения Spring AI Advisors](images/advisors.svg)

Порядок задан в [AIConfig](src/main/java/ru/t1/springaidemo/config/AIConfig.java). Расширенная формулировка используется для поиска. Модель получает исходный вопрос вместе с найденным контекстом. Если поиск ничего не дал, приложение продолжает без вставки документа.

## Что реализовали по этапам

### 1. Локальная модель и потоковый чат

Сначала отправляли вопрос через `POST /chat/{chatId}/entry` и ждали весь ответ перед перезагрузкой страницы. Теперь [браузерный клиент](src/main/resources/static/js/chat.js) открывает поток SSE и показывает текст по мере генерации.

<details>
<summary>Путь сообщения от браузера до модели и обратно</summary>

![Потоковый ответ через EventSource и SseEmitter](images/chat.svg)

</details>

### 2. Память и база знаний

[PostgresChatMemory](src/main/java/ru/t1/springaidemo/service/PostgresChatMemory.java) выбирает до восьми последних сообщений конкретного диалога. Для поиска по документам [загрузчик](src/main/java/ru/t1/springaidemo/service/impl/LoadedDocumentServiceImpl.java) при старте читает `.txt` из `src/main/resources/knowledgebase/`, делит их на фрагменты и сохраняет в векторное хранилище. Схему БД создаёт Liquibase.

### 3. Качество поиска

[ExpansionQueryAdvisor](src/main/java/ru/t1/springaidemo/advisors/expansion/ExpansionQueryAdvisor.java) расширяет вопрос перед поиском. [RagAdvisor](src/main/java/ru/t1/springaidemo/advisors/rag/RagAdvisor.java) отбирает кандидатов по смысловой близости, а [BM25RerankEngine](src/main/java/ru/t1/springaidemo/advisors/rag/BM25RerankEngine.java) уточняет порядок по совпадениям слов. Два логгера позволяют сравнить запрос до и после добавления контекста.

<details>
<summary>Индексация документов и отбор фрагмента</summary>

![Загрузка текстов, векторный поиск и ранжирование BM25](images/rag.svg)

</details>

## Локальные адреса

| Сервис | Адрес с компьютера |
| --- | --- |
| Веб-чат | [localhost:8080](http://localhost:8080) |
| Ollama | `http://localhost:11431` |
| PostgreSQL | `jdbc:postgresql://localhost:5432/ragdb` |

Настройки приложения — в [application.yaml](src/main/resources/application.yaml), порты и тома — в [docker-compose.yml](docker-compose.yml).
