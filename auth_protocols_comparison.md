# Анализ протоколов авторизации Qwen Code: OAuth vs OpenAI

## Обзор

Qwen Code поддерживает несколько типов авторизации через enum `AuthType`:

```typescript
export enum AuthType {
  USE_OPENAI = 'openai',
  QWEN_OAUTH = 'qwen-oauth',
  USE_GEMINI = 'gemini',
  USE_VERTEX_AI = 'vertex-ai',
  USE_ANTHROPIC = 'anthropic',
}
```

Данный анализ фокусируется на двух основных протоколах: `auth=oauth` (QWEN_OAUTH) и `auth=openai` (USE_OPENAI).

---

## 1. Таблица сравнения протоколов авторизации

| Характеристика | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|----------------|-------------------|---------------------|
| **Тип аутентификации** | OAuth 2.0 Device Flow с PKCE | API Key (Bearer Token) |
| **Источник токена** | Динамический через OAuth сервер | Статический API ключ от пользователя |
| **Обновление токена** | Автоматическое через refresh_token | Нет (пользователь должен обновить вручную) |
| **Файл хранения** | `~/.qwen/oauth_creds.json` | Переменные окружения или config файлы |
| **Клиент ID** | `f0304373b74a44d2b584a3fb70ca9e56` | Не требуется |
| **Scope** | `openid profile email model.completion` | Не применяется |
| **Grant Type** | `urn:ietf:params:oauth:grant-type:device_code` | Не применяется |
| **PKCE** | Да (RFC 7636) | Нет |
| **Базовый URL по умолчанию** | `https://chat.qwen.ai` + resource_url из токена | Пользовательский или `https://api.openai.com/v1` |
| **Токен эндпоинт** | `/api/v1/oauth2/token` | Не применяется |
| **Device Code эндпоинт** | `/api/v1/oauth2/device/code` | Не применяется |
| **Заголовок авторизации** | `Authorization: Bearer <access_token>` | `Authorization: Bearer <api_key>` |
| **Дополнительные заголовки** | `X-DashScope-AuthType: qwen-oauth`, `X-DashScope-CacheControl`, `X-DashScope-UserAgent` | Только `User-Agent` |
| **Валидация конфига** | Не требует apiKey/apiKeyEnvKey | Требует apiKey или apiKeyEnvKey |
| **Обработка истечения** | Автоматический retry с refresh_token | Ошибка 401, требует ручного вмешательства |
| **Поддержка proxy** | Да | Да |
| **Менеджер токенов** | SharedTokenManager с синхронизацией между сессиями | Нет |

---

## 2. Таблица сравнения endpoint'ов

| Endpoint | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|----------|-------------------|---------------------|
| **Base URL** | Динамический из `resource_url` в токене + `/v1` suffix | Конфигурируемый `baseUrl` или default |
| **Chat Completion** | `{resource_url}/v1/chat/completions` | `{baseUrl}/v1/chat/completions` |
| **Token Endpoint** | `https://chat.qwen.ai/api/v1/oauth2/token` | Не применяется |
| **Device Code Endpoint** | `https://chat.qwen.ai/api/v1/oauth2/device/code` | Не применяется |
| **Embeddings** | `{resource_url}/v1/embeddings` | `{baseUrl}/v1/embeddings` |
| **Count Tokens** | `{resource_url}/v1/count-tokens` | `{baseUrl}/v1/count-tokens` |

### Примеры URL:

**OAuth:**
```
https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions
https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions
```

**OpenAI:**
```
https://api.openai.com/v1/chat/completions
https://custom-endpoint.example.com/v1/chat/completions
```

---

## 3. Таблица сравнения форматов запросов

| Компонент | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|-----------|-------------------|---------------------|
| **HTTP Method** | POST | POST |
| **Content-Type** | `application/json` | `application/json` |
| **Authorization Header** | `Bearer <dynamic_access_token>` | `Bearer <static_api_key>` |
| **User-Agent** | `QwenCode/{version} ({platform}; {arch})` | `QwenCode/{version} ({platform}; {arch})` |
| **X-DashScope-AuthType** | `qwen-oauth` | Отсутствует |
| **X-DashScope-CacheControl** | `enable` (если включено) | Отсутствует |
| **X-DashScope-UserAgent** | `QwenCode/{version}...` | Отсутствует |
| **Metadata** | `sessionId`, `promptId`, `channel` | Отсутствует |
| **Cache Control** | Добавляется к system message и последнему tool message | Не добавляется |
| **Vision параметры** | `vl_high_resolution_images: true` для vision моделей | Зависит от провайдера |
| **Extra Body** | Поддерживается через `extra_body` конфиг | Поддерживается через `extra_body` конфиг |

### Пример запроса OAuth:

```json
{
  "model": "qwen3-coder",
  "messages": [
    {"role": "system", "content": [...], "cache_control": {"type": "ephemeral"}},
    {"role": "user", "content": "..."}
  ],
  "tools": [...],
  "max_tokens": 8192,
  "stream": true,
  "metadata": {
    "sessionId": "uuid...",
    "promptId": "uuid...",
    "channel": "cli"
  },
  "vl_high_resolution_images": true
}
```

### Пример запроса OpenAI:

```json
{
  "model": "gpt-4",
  "messages": [...],
  "tools": [...],
  "max_tokens": 8192,
  "stream": true
}
```

---

## 4. Таблица сравнения форматов ответов

| Поле | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|------|-------------------|---------------------|
| **Структура** | OpenAI-compatible streaming response | OpenAI streaming response |
| **Tool Calls** | JSON в chunks или complete объект | JSON в chunks |
| **Finish Reason** | `stop`, `tool_calls`, `length` | `stop`, `tool_calls`, `length` |
| **Usage Info** | Включает token usage | Включает token usage |
| **Error Format** | Стандартный OpenAI error | Стандартный OpenAI error |
| **Cache Hit** | Может включать информацию о cache hit | Зависит от провайдера |

---

## 5. Таблица обработки ошибок и retry логики

| Сценарий | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|----------|-------------------|---------------------|
| **401 Unauthorized** | Автоматический refresh токена + 1 retry | Ошибка, нет автоматического retry |
| **403 Forbidden** | Обработка как auth ошибка, возможен refresh | Ошибка доступа |
| **429 Rate Limit** | Retry с exponential backoff | Retry с exponential backoff |
| **Token Expired** | Автоматическое обновление через refresh_token | Пользователь должен обновить ключ |
| **Invalid Refresh Token** | Очистка credentials, требование re-auth | Не применяется |
| **Network Error** | Retry через SharedTokenManager | Retry через стандартную логику |
| **Timeout** | Конфигурируемый timeout (default: 60000ms) | Конфигурируемый timeout |

### Код обработки auth ошибок в OAuth:

```typescript
private isAuthError(error: unknown): boolean {
  const errorMessage = error instanceof Error
    ? error.message.toLowerCase()
    : String(error).toLowerCase();
  
  const errorCode = (error as any)?.status || (error as any)?.code;
  
  return (
    errorCode === 401 ||
    errorCode === 403 ||
    errorMessage.includes('unauthorized') ||
    errorMessage.includes('forbidden') ||
    errorMessage.includes('invalid api key') ||
    errorMessage.includes('invalid access token') ||
    errorMessage.includes('token expired')
  );
}
```

---

## 6. Таблица конфигурационных параметров

| Параметр | OAuth (QWEN_OAUTH) | OpenAI (USE_OPENAI) |
|----------|-------------------|---------------------|
| **model** | ✓ Требуется | ✓ Требуется |
| **apiKey** | ✗ Не требуется (динамический) | ✓ Требуется |
| **apiKeyEnvKey** | ✗ Не применяется | ✓ Опционально |
| **baseUrl** | ✗ Опционально (из токена) | ✓ Требуется для некоторых провайдеров |
| **timeout** | ✓ Опционально (default: 60000) | ✓ Опционально (default: 60000) |
| **maxRetries** | ✓ Опционально (default: 3) | ✓ Опционально (default: 3) |
| **enableCacheControl** | ✓ Опционально (default: true) | ✗ Не применяется |
| **schemaCompliance** | ✓ Опционально | ✓ Опционально |
| **contextWindowSize** | ✓ Опционально | ✓ Опционально |
| **customHeaders** | ✓ Опционально | ✓ Опционально |
| **extra_body** | ✓ Опционально | ✓ Опционально |
| **modalities** | ✓ Опционально | ✓ Опционально |
| **samplingParams** | ✓ Опционально | ✓ Опционально |
| **reasoning** | ✓ Опционально | ✓ Опционально |

---

## 7. Sequence Diagram: OAuth Flow

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────┐
│   Client    │     │ QwenOAuth2Client │     │SharedTokenManager│     │ OAuth Server │
└──────┬──────┘     └────────┬─────────┘     └────────┬────────┘     └──────┬───────┘
       │                     │                        │                      │
       │  getAccessToken()   │                        │                      │
       ├────────────────────>│                        │                      │
       │                     │  getValidCredentials() │                      │
       │                     ├───────────────────────>│                      │
       │                     │                        │  Check cache         │
       │                     │                        ├─────────────────────>│
       │                     │                        │  Token valid?        │
       │                     │<───────────────────────┤                      │
       │                     │                        │                      │
       │                     │  [If expired]          │                      │
       │                     │  refreshAccessToken()  │                      │
       │                     ├───────────────────────>│                      │
       │                     │                        │  POST /oauth2/token  │
       │                     │                        ├─────────────────────>│
       │                     │                        │  grant_type=refresh_token
       │                     │                        │  refresh_token=...   │
       │                     │                        │                      │
       │                     │                        │<─────────────────────┤
       │                     │                        │  access_token,       │
       │                     │                        │  refresh_token       │
       │                     │<───────────────────────┤                      │
       │                     │                        │                      │
       │                     │  Save to oauth_creds.json                     │
       │                     ├───────────────────────>│                      │
       │                     │                        │                      │
       │<────────────────────┤                        │                      │
       │  { token, endpoint }│                        │                      │
       │                     │                        │                      │
       │  API Request        │                        │                      │
       ├────────────────────>│                        │                      │
       │  baseURL=endpoint   │                        │                      │
       │  apiKey=token       │                        │                      │
       │                     │  POST /v1/chat/completions                    │
       │                     ├──────────────────────────────────────────────>│
       │                     │                        │                      │
       │                     │<──────────────────────────────────────────────┤
       │                     │  Streaming Response   │                      │
       │<────────────────────┤                        │                      │
```

---

## 8. Ключевые отличия в реализации

### OAuth Implementation Highlights:

1. **Динамическая конфигурация клиента:**
```typescript
this.pipeline.client.apiKey = token;
this.pipeline.client.baseURL = endpoint;
```

2. **Автоматический retry при auth ошибках:**
```typescript
try {
  return await attemptOperation();
} catch (error) {
  if (this.isAuthError(error)) {
    await this.sharedManager.getValidCredentials(this.qwenClient, true);
    return await attemptOperation();
  }
  throw error;
}
```

3. **PKCE Implementation:**
```typescript
export function generateCodeVerifier(): string {
  return crypto.randomBytes(32).toString('base64url');
}

export function generateCodeChallenge(codeVerifier: string): string {
  const hash = crypto.createHash('sha256');
  hash.update(codeVerifier);
  return hash.digest('base64url');
}
```

### OpenAI Implementation Highlights:

1. **Статическая конфигурация:**
```typescript
return new OpenAI({
  apiKey,
  baseURL: baseUrl,
  timeout,
  maxRetries,
  defaultHeaders,
});
```

2. **Простая валидация:**
```typescript
if (!config.apiKey) {
  errors.push(new MissingApiKeyError({...}));
}
```

---

## 9. Выводы

### Преимущества OAuth:
- Автоматическое обновление токенов
- Безопасное хранение credentials
- Поддержка cross-session синхронизации
- Дополнительные метаданные для telemetry
- Cache control для оптимизации

### Преимущества OpenAI:
- Простота настройки
- Универсальность (любой OpenAI-compatible API)
- Нет зависимости от OAuth сервера
- Меньше overhead

### Когда использовать OAuth:
- При работе с Alibaba Cloud / DashScope
- Когда требуется автоматическое обновление токенов
- Для production environments с требованиями безопасности

### Когда использовать OpenAI:
- При работе с OpenAI API напрямую
- Для self-hosted моделей
- Для простых use cases без требований к безопасности
