# Проект

Микросервисная система бронирования отелей на базе Spring Boot с использованием Spring Cloud.

## Стек

- Java 21
- WSL2/Ubuntu (рекомендуется)
- Maven (встроен в проект как `./mvnw`)


## Запуск

### 1. Eureka Server
```bash
cd eureka-server
./mvnw spring-boot:run
```

### 2. Hotel Service
```bash
cd hotel-service
./mvnw spring-boot:run
```

### 3. Booking Service
```bash
cd booking-service
./mvnw spring-boot:run
```

### 4. API Gateway
```bash
cd api-gateway
./mvnw spring-boot:run
```


## Инструкция

### 1. Регистрация пользователя
```bash
curl -X POST http://localhost:8080/api/user/register \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "testpass"}'
```

### 2. Авторизация
```bash
curl -X POST http://localhost:8080/api/user/auth \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "testpass"}'
```

Сохраните полученный токен в переменную:
```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### 3. Просмотр отелей
```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/hotels
```

### 4. Просмотр доступных номеров
```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/rooms
```

### 5. Просмотр рекомендованных номеров (сортировка по популярности)
```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/rooms/recommend
```

### 6. Создание бронирования
```bash
curl -X POST http://localhost:8080/api/booking \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "roomId": 1,
    "startDate": "2025-12-01",
    "endDate": "2025-12-05"
  }'
```

### 7. Просмотр истории бронирований
```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/booking
```


## Операции администратора

### Авторизация администратора
```bash
curl -X POST http://localhost:8080/api/user/auth \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}'
```

### Создание отеля (только ADMIN)
```bash
curl -X POST http://localhost:8080/api/hotels \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Новый отель",
    "address": "Москва, ул. Примерная, 1"
  }'
```

### Создание номера (только ADMIN)
```bash
curl -X POST http://localhost:8080/api/rooms \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "hotelId": 1,
    "number": "101"
  }'
```