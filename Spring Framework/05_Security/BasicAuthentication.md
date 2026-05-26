
**Способ передачи логина и пароля от клиента к серверу через HTTP-заголовок.**
## Определение

Basic Authentication — это механизм аутентификации, встроенный в HTTP-протокол. Клиент отправляет логин и пароль при **каждом запросе** в заголовке `Authorization`.
## В двух словах

Как передаём? → В HTTP-заголовке Authorization  
Как закодировано? → Base64 (НЕ шифрование!)  
Как часто отправляем? → При КАЖДОМ запросе  
Безопасность? → Только вместе с HTTPS!

## Как выглядит HTTP-запрос

```http
GET /api/users HTTP/1.1
Host: example.com
Authorization: Basic dXNlcjpwYXNzd29yZA==
```
## Как формируется значение

### Шаг за шагом:

1. Берём строку: `"user:password"`
2. Кодируем в Base64: `dXNlcjpwYXNzd29yZA==`
3. Добавляем префикс `"Basic "`
4. Получаем: `Basic dXNlcjpwYXNzd29yZA==`

### Проверка (декодирование):

```bash
echo "dXNlcjpwYXNzd29yZA==" | base64 -d
# Вывод: user:password
```

> ⚠️ **Важно:** Base64 — это **кодирование**, а не шифрование. Любой, кто перехватит пакет, легко декодирует пароль.

## Как включить в Spring Security

### Современный способ (Spring Security 5+)

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .httpBasic(Customizer.withDefaults())  // Включаем Basic Auth
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    return http.build();
}
```
### Старый способ (до Spring Security 5)

```java
http.httpBasic().and()...
```
## Как Spring Security обрабатывает Basic Auth

1. Клиент отправляет запрос с заголовком Authorization
2. BasicAuthenticationFilter перехватывает запрос
3. Извлекает строку после "Basic "
4. Декодирует Base64 → "username:password"
5. Создаёт UsernamePasswordAuthenticationToken
6. Отправляет в AuthenticationManager
7. При успехе → аутентификация

## Когда использовать Basic Auth?

|Сценарий|Использовать?|
|---|---|
|REST API (stateless)|✅ Да (отлично подходит)|
|Внутренние микросервисы|✅ Да|
|Простые интеграции|✅ Да|
|Веб-приложение с UI|❌ Нет (лучше Form Login)|
|Публичные API|❌ Нет (лучше OAuth2 / JWT)|

## Преимущества

- ✅ Простота реализации (встроен в HTTP)
- ✅ Поддерживается всеми браузерами и HTTP-клиентами
- ✅ Не требует управления сессиями (stateless)
- ✅ Подходит для REST API
- ✅ Легко тестировать (например, в Postman)

## Недостатки

- ❌ **Пароль отправляется при КАЖДОМ запросе** (повышает риск перехвата)
- ❌ Base64 — **НЕ шифрование** (легко декодировать)
- ❌ **Обязательно использовать HTTPS**, иначе пароль в открытом виде
- ❌ Нет стандартного механизма logout (браузер кеширует)
- ❌ Нельзя настроить страницу логина (браузер показывает свой диалог)

## Basic Auth vs Form Login

|Аспект|Basic Auth|Form Login|
|---|---|---|
|Страница логина|Нет (стандартный диалог браузера)|Кастомная HTML-страница|
|Отправка credentials|В каждом запросе|Один раз (сессия + cookie)|
|Состояние (state)|Stateless (нет сессии)|Stateful (есть сессия)|
|Logout механизм|Нет (браузер кеширует)|`/logout` endpoint|
|Для чего лучше|REST API|Веб-приложения с UI|

## Безопасность (критически важно!)

> [!warning]  
> **Никогда не используй Basic Auth без HTTPS!**
> 
> С HTTP пароль передаётся в открытом виде и может быть перехвачен.

### Уровни безопасности:

|Схема|Безопасность|
|---|---|
|HTTP + Basic Auth|🔴 Критически опасно (пароль в открытом виде)|
|HTTPS + Basic Auth|🟡 Приемлемо (пароль зашифрован TLS)|
|HTTPS + JWT/OAuth2|🟢 Лучше (короткоживущие токены)|

## Отключение Basic Auth (если используется Form Login)

```java
http
    .formLogin(Customizer.withDefaults())
    .httpBasic(httpBasic -> httpBasic.disable());  // выключаем Basic
```
## Связанные понятия

- [[InMemoryAuthentication]]
- [[Authentication (объект)]]
- [[BasicAuthenticationFilter]]
- [[HTTPS]]

## Типичные вопросы на собеседовании

1. Какой HTTP-заголовок используется для Basic Auth?
2. В каком формате передаются логин и пароль?
3. Base64 — это шифрование или кодирование?
4. Почему Basic Auth обязательно нужно использовать с HTTPS?
5. Как часто клиент отправляет credentials при Basic Auth?
6. Чем отличается от Form Login?
7. Как отправить Basic Auth запрос из Postman?
8. Что делает `BasicAuthenticationFilter` под капотом?
9. Можно ли использовать Basic Auth вместе с InMemoryAuthentication?
10. Какой статус вернёт сервер, если не отправлен заголовок Authorization?