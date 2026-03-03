
# API Документация

## 1. Базовые URL всех сервисов

1. **User Service**:
   - **URL**: `http://localhost:8081/api`
   - **OpenAPI Documentation**: `/api-docs/user`

2. **Telemetry Service**:
   - **URL**: `http://localhost:8082/api`
   - **OpenAPI Documentation**: `/api-docs/telemetry`

3. **Scenario Service**:
   - **URL**: `http://localhost:8083/api`
   - **OpenAPI Documentation**: `/api-docs/scenario`

4. **Device Service**:
   - **URL**: `http://localhost:8084/api`
   - **OpenAPI Documentation**: `/api-docs/device`

---

## 2. Как получить токен (авторизация)

Для получения токена необходимо пройти процедуру аутентификации через **User Service**. Для этого отправьте POST запрос на `/api/v1/auth/login` с параметрами:

### Пример запроса на получение токена:

```http
POST /api/v1/auth/login HTTP/1.1
Host: localhost:8081
Content-Type: application/json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

### Пример ответа:

```json
{
  "access_token": "your-jwt-token",
  "token_type": "bearer",
  "expires_in": 3600
}
```

- **access_token**: JWT токен для аутентификации пользователя.
- **token_type**: Тип токена (в данном случае **bearer**).
- **expires_in**: Время в секундах до истечения срока действия токена.

---

## 3. Примеры запросов/ответов для ключевых сценариев

### 3.1. Включение света через мобильное приложение

#### Запрос:
Мобильное приложение отправляет команду для включения света через API.

```http
POST /api/v1/devices/{device_id}/commands HTTP/1.1
Host: localhost:8084
Authorization: Bearer <JWT_token>
Content-Type: application/json
{
  "command": "turn_on"
}
```

#### Ответ:

```json
{
  "status": "success",
  "message": "Light turned on successfully"
}
```

- **status**: Статус выполнения команды.
- **message**: Сообщение о результате выполнения команды.

---

### 3.2. Получение состояния устройства

#### Запрос:
Пользователь запрашивает текущее состояние устройства.

```http
GET /api/v1/devices/{device_id}/status HTTP/1.1
Host: localhost:8084
Authorization: Bearer <JWT_token>
```

#### Ответ:

```json
{
  "device_id": "device-123",
  "status": "on",
  "last_updated": "2026-03-01T12:00:00Z"
}
```

- **device_id**: Идентификатор устройства.
- **status**: Текущее состояние устройства (например, "on" или "off").
- **last_updated**: Время последнего обновления состояния.

---

### 3.3. Получение данных о телеметрии

#### Запрос:
Получение данных о состоянии устройства (например, температура, влажность).

```http
GET /api/v1/telemetry/devices/{device_id}/current HTTP/1.1
Host: localhost:8082
Authorization: Bearer <JWT_token>
```

#### Ответ:

```json
{
  "device_id": "device-123",
  "temperature": 22.5,
  "humidity": 60.0,
  "timestamp": "2026-03-01T12:00:00Z"
}
```

- **device_id**: Идентификатор устройства.
- **temperature**: Текущая температура.
- **humidity**: Текущая влажность.
- **timestamp**: Время измерения данных.

---

## 4. Коды ошибок и их значения

### 4.1. Ошибки аутентификации

- **401 Unauthorized**: Неверный токен или отсутствие токена в запросе.

  Пример ответа:
  ```json
  {
    "error": "Unauthorized",
    "message": "Invalid or missing token"
  }
  ```

- **403 Forbidden**: У пользователя нет прав для выполнения операции.

  Пример ответа:
  ```json
  {
    "error": "Forbidden",
    "message": "User does not have permission to perform this action"
  }
  ```

### 4.2. Ошибки устройства

- **404 Not Found**: Устройство с указанным идентификатором не найдено.

  Пример ответа:
  ```json
  {
    "error": "Not Found",
    "message": "Device not found"
  }
  ```

- **400 Bad Request**: Неверный формат запроса или данных.

  Пример ответа:
  ```json
  {
    "error": "Bad Request",
    "message": "Invalid device ID or command"
  }
  ```

### 4.3. Ошибки сервера

- **500 Internal Server Error**: Ошибка на сервере при обработке запроса.

  Пример ответа:
  ```json
  {
    "error": "Internal Server Error",
    "message": "An error occurred while processing your request"
  }
  ```

---

### Заключение
Эта документация охватывает основные аспекты API вашего проекта, включая базовые URL сервисов, процесс авторизации, примеры запросов и ответов для ключевых сценариев, а также коды ошибок и их значения.
