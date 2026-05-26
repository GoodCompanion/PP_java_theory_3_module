^questions
1. [[#^question1|Spring security.]]
2. [[#^question2|Что такое авторизация, аутентификация.]]
3. [[#^question3|Объекты Principal, Authorities, Authentication.]]
4. [[#^question4|Чем отличается InMemoryAuthentication от basicAuthentication?]]
5. [[#^question5|Как мы можем добавить секьюрность к контроллеру? (минимум 2 способа).]]
6. [[#^question6|Связи таблиц many-to-many one-to-one]]
7. [[#^question7|Как работают каскады для таблиц и какие они бывают.]]
8. [[#^question8|Bootstrap.]]
9. [[#^question9|Rest-сервисы. Их преимущества и недостатки]]
10. [[#^question10|Форматы данных использующиеся в REST-сервисах]]
11. [[#^question11|Что такое responseBody, requestBody, ResponseEntity]]
12. [[#^question12|Что такое AJAX/fetch?]]
13. [[#^question13|Чем аннотация RestController отличается от Controller]]
14. [[#^question14|RestTemplate и его методы]]
15. [[#^question15|HTTP протокол]]

[[#^questions|Список вопросов]]
## Вопрос №1. Spring security. ^question1

## 📌 Что такое Spring Security

**Spring Security** — это мощный и настраиваемый [[фреймворк]] для [[Аутентификация|аутентификации]] и [[Авторизация|авторизации]] в экосистеме [[Spring Framework|Spring]].

> [!info] Основная задача
> Обеспечить защиту приложения от несанкционированного доступа, предоставляя стандартные механизмы безопасности на уровне сервлетов (Web) или методов.
## 🧩 Ключевые возможности

- **Аутентификация** (`Authentication`) — проверка "кто ты".
- **Авторизация** (`Authorization`) — проверка "что тебе можно".
- Защита от распространённых атак: CSRF, XSS, Session Fixation, Clickjacking.
- Интеграция с OAuth2, LDAP, JAAS, JWT, Form Login, Basic Auth.
- [[Spring MVC]] интеграция (мета-аннотации `@PreAuthorize`).
## 🏗️ Архитектура (основные интерфейсы)

- `UserDetailsService` — загрузка пользователя из БД.
- `PasswordEncoder` — хеширование паролей (например, `BCryptPasswordEncoder`).
- `SecurityContextHolder` — хранит текущий контекст безопасности.
- `AuthenticationManager` & `ProviderManager` — цепочка проверки подлинности.

> [!tip] Цепочка фильтров (Filter Chain)
> Spring Security построен на [[Servlet Filters]]. Основной фильтр — `FilterChainProxy`, внутри которого десятки встроенных фильтров (например, для логина, логаута, сессий).
## 🧪 Пример минимальной конфигурации (Java Config)

```java
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults()); // Включить форму логина
        return http.build();
    }
}
```
## ⚠️ Когда НЕ нужен?

- Внутренние [[Микросирвисы|микросервисы]] в закрытой сети (можно обойтись mTLS).
- Абсолютно статические сайты без пользователей.
- Прототипы с одним разработчиком (но лучше добавлять сразу).

> [!warning] Важно помнить
> 
> 1. При неправильной настройке можно заблокировать самому себе доступ.
>     
> 2. Стандартные пароли (например, `user` / UUID в консоли) — не для production.
>     
> 3. Для REST API обычно отключают CSRF и используют JWT + `Stateless` сессии.
>     

## 🔗 Связанные заметки

- [[OAuth 2.0]]
- [[JWT (JSON Web Token)]]
- [[BCrypt]]

[[#^questions|Список вопросов]]
## Вопрос №2. Что такое авторизация, аутентификация. ^question2
## 🔐 Аутентификация (Authentication) — "Ты кто?"

> [!def] Определение
> Процесс проверки подлинности учетных данных пользователя. Доказывание личности.
### Как работает
1. Пользователь предоставляет **креды** (логин+пароль, JWT, отпечаток пальца, сертификат).
2. Система сравнивает их с эталоном в БД или LDAP.
3. Выдаётся **Identity** (сущность, доказавшая свою подлинность).
### В Spring Security
- Интерфейс: `AuthenticationManager`
- Реализация по умолчанию: `ProviderManager`
- Объект `Authentication` хранит `principal` (кто), `credentials` (пароль), `authorities` (роли/права)

> [!example] Примеры аутентификации
>- Форма входа (логин/пароль)
>- OAuth2 — "Войти через Google/GitHub"
>- Basic Auth (заголовок `Authorization: Basic ...`)
>- JWT токен

```java
// Пример проверки вручную (редко нужно)
Authentication auth = new UsernamePasswordAuthenticationToken(user, pass);
Authentication result = authManager.authenticate(auth);
SecurityContextHolder.getContext().setAuthentication(result);
```
---

## 🪪 Авторизация (Authorization) — "Что тебе можно?"

> [!def] Определение  
> Процесс определения прав доступа для уже аутентифицированного пользователя.

### Как работает

1. У пользователя есть **роли** (`ROLE_ADMIN`, `ROLE_USER`) или **привилегии** (`READ_PROFILE`, `DELETE_POST`).
2. Система проверяет: "Может ли этот субъект выполнить действие X над объектом Y?"
3. Результат: **доступ разрешён** или **доступ запрещён (403 Forbidden)**.

### В Spring Security

- Аннотации: `@PreAuthorize("hasRole('ADMIN')")` или `hasAuthority('write')`
- Конфигурация: `authorizeHttpRequests()` в `SecurityFilterChain`

> [!example] Примеры авторизации

- Пользователь читает свой профиль — ✅ (доступно)
- Пользователь пытается удалить чужой пост — ❌ (403)
- Админ видит панель управления — ✅

```java
// Ограничение доступа к эндпоинту
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/admin/**").hasRole("ADMIN")
    .requestMatchers("/profile/**").authenticated()
    .anyRequest().permitAll()
);
```
---

## ⚖️ Сравнение: Authentication vs Authorization

|Критерий|Аутентификация|Авторизация|
|---|---|---|
|Вопрос|Кто ты?|Что тебе можно?|
|Порядок|**Всегда первая**|**Всегда после** аутентификации|
|Передача данных|Логин, пароль, токен|Роли, права, разрешения|
|HTTP статус при ошибке|`401 Unauthorized`|`403 Forbidden`|
|Пример|Вход в систему|Доступ к админке|
|Изменяемость|Редко (смена пароля)|Часто (меняются роли)|

> [!tip] Запоминалка  
> **AuthN** = Authentication (N — Number — для номера логина/пароля)  
> **AuthZ** = Authorization (Z — Zone — зона доступа)

---

## 🔄 Простая аналогия

1. **Аутентификация** — показал паспорт на входе в офис.
2. **Авторизация** — охранник посмотрел: "У тебя пропуск только на 1-й этаж, на 5-й нельзя".

---

## 🧪 Пример в коде (Spring Security)

```java
@RestController
public class UserController {
    @GetMapping("/profile/{id}")
    @PreAuthorize("#id == authentication.principal.id or hasRole('ADMIN')")
    public User getProfile(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```
- Сначала аутентификация (проверка JWT или сессии)
- Потом авторизация (сравнивает `id` из URL с `id` текущего пользователя)

---

## 🔗 Связь с [[Spring Security]]

> [!summary] Внутри Spring Security
> 
> - `Authentication` — объект, который появляется **после** успешной аутентификации.
>     
> - `GrantedAuthority` (роли/права) — часть объекта `Authentication`.
>     
> - `AccessDecisionManager` — финальный арбитр авторизации (собирает все "за" и "против").
>     

---

## ⚠️ Частые ошибки

1. **Путают 401 и 403** — возвращают 403, когда пользователь просто не залогинился.
2. **Хранят пароли в открытом виде** (нужен [[BCrypt]] или другой `PasswordEncoder`).
3. **Авторизация без аутентификации** — невозможно. Сначала доказательство личности.

## 🔗 Связанные заметки

- [[Spring Security]]
- [[OAuth 2.0]]
- [[JWT (JSON Web Token)]]
- [[RBAC (Role-Based Access Control)]]

[[#^questions|Список вопросов]]
## Вопрос №3. Объекты [[Principal]], [[Authorities]], [[Authentication (объект)|Authentication]]. ^question3
## 📦 Три кита Spring Security

В центре архитектуры Spring Security лежат три взаимосвязанных объекта. Без их понимания невозможно понять, как фреймворк работает "под капотом".
## 1️⃣ Principal — "Субъект"

> [!def] Определение
> **Principal** (от лат. *princeps* — главный) — объект, представляющий **личность** или **сущность**, которая выполняет действие. Это "кто" в системе.
### В Spring Security
Обычно это объект `UserDetails` (содержит логин, пароль, флаги: заблокирован, просрочен и т.д.).
Может быть просто строкой (например, `"anonymousUser"` для неаутентифицированных).

```java
// Получение Principal из контекста
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
Object principal = auth.getPrincipal();
if (principal instanceof UserDetails) {
    String username = ((UserDetails) principal).getUsername();
}
```

> [!example] Примеры Principal
>- `UserDetailsImpl` с полями: `username=john`, `password=...`, `enabled=true`
>- В OAuth2 — объект `OAuth2User` (информация от Google/GitHub)
>- Анонимный пользователь — `"anonymousUser"`

### Свойства Principal

|Свойство|Описание|
|---|---|
|Уникальность|Обычно есть уникальный идентификатор (логин, email, ID)|
|Состояние|Меняется редко (пока пользователь не вышел из системы)|
|Хранение|В `SecurityContext` (ThreadLocal или HTTP Session)|

> [!warning] Важно  
> `principal` НЕ должен содержать пароль в открытом виде. Пароль хранится отдельно в `credentials`.

---

## 2️⃣ Authorities — "Что можно"

> [!def] Определение  
> **Authorities** (полномочия/права) — коллекция строк или объектов, описывающих **разрешения** пользователя. Это "что" субъект может делать.

### Два вида в Spring Security

|Тип|Формат|Пример|Когда использовать|
|---|---|---|---|
|**Роли** (`ROLE_*`)|С префиксом `ROLE_`|`ROLE_ADMIN`, `ROLE_USER`|Иерархические группы|
|**Привилегии** (GrantedAuthority)|Без префикса|`READ_PROFILE`, `DELETE_POST`|Тонкая настройка прав|


```java

// Интерфейс GrantedAuthority
public interface GrantedAuthority extends Serializable {
    String getAuthority(); // возвращает "ROLE_ADMIN" или "READ_PROFILE"
}
```
### В коде

```java
@PreAuthorize("hasRole('ADMIN')")          // проверяет ROLE_ADMIN
@PreAuthorize("hasAuthority('READ_PROFILE')") // проверяет READ_PROFILE
// Разница в конфигурации
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/admin/**").hasRole("ADMIN")        // ищет ROLE_ADMIN
    .requestMatchers("/api/read").hasAuthority("READ")    // ищет READ
);
```

> [!tip] Совет  
> Если у тебя RBAC (Role-Based Access Control) — используй роли с `ROLE_*`.  
> Если ABAC (Attribute-Based) или тонкие права — используй привилегии.

---

## 3️⃣ Authentication — "Доказательство + контекст"

> [!def] Определение  
> **Authentication** — это **объект-носитель**, который объединяет `principal`, `credentials` и `authorities`. Он представляет собой **сессию аутентификации** пользователя.

### Структура объекта `Authentication`

```java
public interface Authentication extends Principal, Serializable {
    
    // Кто? (Principal)
    Object getPrincipal();
    
    // Чем доказывал? (пароль, токен, сертификат)
    Object getCredentials();
    
    // Что может делать? (коллекция прав)
    Collection<? extends GrantedAuthority> getAuthorities();
    
    // Прошел ли аутентификацию?
    boolean isAuthenticated();
    
    // Установить флаг (используется внутри фреймворка)
    void setAuthenticated(boolean isAuthenticated) throws IllegalArgumentException;
}
```
### Жизненный цикл Authentication

### В контексте Spring Security

```java
// 1. До аутентификации (credentials есть, признака нет)
UsernamePasswordAuthenticationToken unauthenticated = 
    new UsernamePasswordAuthenticationToken("john", "secret", List.of());
// unauthenticated.isAuthenticated() = false
// 2. После успешной проверки
UserDetails user = userDetailsService.loadUserByUsername("john");
UsernamePasswordAuthenticationToken authenticated = 
    new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
// authenticated.isAuthenticated() = true
// credentials обнулены (пароль убран из памяти)
// 3. Сохранение в контекст (на всю текущую сессию/запрос)
SecurityContextHolder.getContext().setAuthentication(authenticated);
```
---

## 🔗 Связь всех трёх объектов

```text
┌─────────────────────────────────────────────────────────────┐
│                        Authentication                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Principal (например, UserDetails)                     │  │
│  │  - username = "alice"                                 │  │
│  │  - password = "$2a$10$..."                            │  │
│  │  - enabled = true                                     │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Credentials = null (после аутентификации)             │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Authorities                                           │  │
│  │  - ROLE_USER                                          │  │
│  │  - ROLE_ADMIN                                         │  │
│  │  - READ_PROFILE                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│  isAuthenticated = true                                     │
└─────────────────────────────────────────────────────────────┘
```

> [!important] Ключевое правило  
> **Никогда** не передавай объект `Authentication` через API или в лог. Он может содержать пароль (`credentials`) и другие чувствительные данные!

---

## 🧪 Пример: полный цикл

```java
@RestController
public class DebugController {
    @GetMapping("/whoami")
    public Map<String, Object> whoami() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        return Map.of(
            "principal", auth.getPrincipal().toString(),
            "authenticated", auth.isAuthenticated(),
            "authorities", auth.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toList()),
            "class", auth.getClass().getSimpleName()
        );
    }
}
```
**Ответ для залогиненного админа:**

```json
{
  "principal": "User(username=admin, enabled=true)",
  "authenticated": true,
  "authorities": ["ROLE_ADMIN", "ROLE_USER"],
  "class": "UsernamePasswordAuthenticationToken"
}
```
---

## ⚠️ Частые ошибки

|Ошибка|Почему плохо|Правильно|
|---|---|---|
|Хранение `Authentication` в поле класса|Разные потоки (ThreadLocal) его потеряют|Использовать `SecurityContextHolder`|
|Кеширование пароля из `getCredentials()`|Утечка секретов|После аутентификации обнулить|
|`Principal` для авторизации без `Authorities`|Недостаточно деталей|Добавлять роли/права в `UserDetails`|

---
## 🔗 Связанные заметки

- [[Аутентификация и авторизация в деталях]]
- [[Spring Security]]
- [[UserDetails и UserDetailsService]]
- [[SecurityContext и SecurityContextHolder]]

[[#^questions|Список вопросов]]
## Вопрос №4. Чем отличается InMemoryAuthentication от basicAuthentication? ^question4
  
> [!important] Главное различие
> **InMemoryAuthentication** — это *откуда* берутся пользователи (источник данных).
> **Basic Authentication** — это *как* клиент передаёт креды (механизм передачи).
Они находятся на **разных уровнях абстракции** и могут работать вместе или по отдельности.

```mermaid
flowchart TB
    subgraph "КЛИЕНТ"
        A[Браузер/API клиент]
    end
    
    subgraph "СПОСОБ ПЕРЕДАЧИ (механизм)"
        B[Basic Authentication<br>HTTP заголовок Authorization]
        C[Form Login<br>HTML форма]
        D[OAuth2<br>Токены]
    end
    
    subgraph "ИСТОЧНИК ДАННЫХ (хранилище)"
        E[InMemoryAuthentication<br>Хранится в оперативной памяти]
        F[JdbcAuthentication<br>База данных]
        G[LdapAuthentication<br>LDAP сервер]
    end
    
    A --> B --> E
    A --> C --> F
    A --> D --> G
```
---

## 1️⃣ InMemoryAuthentication — ИСТОЧНИК ДАННЫХ

> [!def] Определение  
> **InMemoryAuthentication** — это реализация `UserDetailsService`, которая хранит учётные записи пользователей **в оперативной памяти приложения**.

### Как это работает под капотом

```java
// Spring Security создаёт внутри себя Map<String, UserDetails>
private final Map<String, UserDetails> users = new HashMap<>();
// Пример наполнения
users.put("admin", User.withUsername("admin")
    .password("{bcrypt}$2a$10$...")
    .roles("ADMIN")
    .build());
```
### Типичная конфигурация

```java
@Bean
public UserDetailsService users() {
    UserDetails admin = User.builder()
        .username("admin")
        .password("{bcrypt}$2a$10$dXJ3SW6G7P50lGmMkkmwe.20cQQubK3.HZWzG3YB1tlRy.fqvM/BG")
        .roles("ADMIN", "USER")
        .build();
    
    UserDetails user = User.builder()
        .username("user")
        .password("{bcrypt}$2a$10$NkMwpL7LXj3YZnPc1FvBmekYdY7X7X7X7X7X7X7X7X7X7X7X7X7X7")
        .roles("USER")
        .build();
    
    return new InMemoryUserDetailsManager(admin, user);
}
```
### ✅ Плюсы

|Плюс|Почему важно|
|---|---|
|**Мгновенный старт**|Не нужно поднимать БД, настраивать подключение|
|**Идеально для тестов**|Можно быстро создать тестовых пользователей|
|**Демо и прототипы**|Быстро показать работу авторизации|
|**Нет лага БД**|Всегда микросекунды|

### ❌ Минусы

|Минус|Последствия|
|---|---|
|**Умирает при перезапуске**|Все пользователи теряются|
|**Не работает в кластере**|На каждом сервере свои пользователи|
|**Жрёт память**|При 1 млн пользователей — проблемы|
|**Не для production**|Никто не использует в реальных проектах|

> [!warning] Важно для собеседования  
> InMemoryAuthentication использует **InMemoryUserDetailsManager** — реализацию `UserDetailsManager`, которая расширяет `UserDetailsService` методами создания/обновления/удаления пользователей в памяти.

---

## 2️⃣ Basic Authentication — МЕХАНИЗМ ПЕРЕДАЧИ

> [!def] Определение  
> **Basic Authentication** — это стандартный HTTP-метод аутентификации, при котором креды передаются в заголовке `Authorization: Basic base64(login:password)`.

### Как выглядит запрос

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Basic YWRtaW46c2VjcmV0
//                   ↑ admin:secret в base64
```
### Код на стороне сервера (Spring Security)

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/**").authenticated()
        )
        .httpBasic(Customizer.withDefaults());  // ← Включаем Basic Auth
    return http.build();
}
```
### Детали реализации Base64

```java
// Клиент делает так (или браузер сам):
String credentials = "admin:secret";
String encoded = Base64.getEncoder().encodeToString(credentials.getBytes());
// encoded = "YWRtaW46c2VjcmV0"
// Заголовок
"Authorization: Basic " + encoded
// Сервер делает так:
String authHeader = request.getHeader("Authorization");
String decoded = new String(Base64.getDecoder().decode(authHeader.substring(6)));
// decoded = "admin:secret"
```
### ✅ Плюсы

|Плюс|Почему хорошо|
|---|---|
|**Простота**|Все HTTP клиенты поддерживают (curl, Postman, браузеры)|
|**Стандарт**|Работает с любым бэкендом на любом языке|
|**Нет сессий**|Stateless — идеально для REST API|
|**Кешируемость**|CDN и прокси могут кешировать ответы|

### ❌ Минусы

|Минус|Почему опасно|
|---|---|
|**Пароль в открытом виде (base64 — не шифрование!)**|Легко декодировать|
|**Требует HTTPS обязательно**|Без HTTPS — катастрофа|
|**Пароль пересылается при каждом запросе**|Больше поверхность для атаки|
|**Нет встроенного выхода (logout)**|Нельзя "забыть" сессию, только очистить в браузере|
|**Браузер показывает модальное окно**|Не кастомизируется, плохой UX|

> [!danger] Критическое знание для собеседования  
> Base64 — это **кодирование**, а не шифрование!
> 
> text
> 
> YWRtaW46c2VjcmV0 → base64 decode → admin:secret
> 
> Без HTTPS любой сниффер получит пароль за секунду.

---

## 🔄 Как они работают вместе

Самый частый кейс: **Basic Auth** + **InMemoryAuthentication**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    // 1. Источник — InMemory
    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails apiUser = User.builder()
            .username("api-client")
            .password("{bcrypt}$2a$10$NkMwpL7LXj3YZnPc1FvBmekYdY7X7X7X7X7X7X7X7X7X7X7X7X7X7")
            .roles("API_CLIENT")
            .build();
        return new InMemoryUserDetailsManager(apiUser);
    }
    
    // 2. Механизм — Basic
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public").permitAll()
                .anyRequest().hasRole("API_CLIENT")
            )
            .httpBasic(Customizer.withDefaults())  // ← Basic
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS) // Важно!
            )
            .csrf(csrf -> csrf.disable()); // Basic API обычно без CSRF
        return http.build();
    }
}
```
### Последовательность проверки

---

## 📊 Полная таблица сравнения

|Критерий|InMemoryAuthentication|Basic Authentication|
|---|---|---|
|**Уровень**|Хранилище (Storage)|Протокол передачи (Protocol)|
|**Где живёт**|В памяти JVM|В HTTP заголовках|
|**Формат**|Map<String, UserDetails>|`Basic base64(login:password)`|
|**Stateful/Stateless**|Stateless (но данные в памяти)|Stateless|
|**Нужна БД?**|Нет|Не зависит от хранилища|
|**Работает через браузер?**|Не применимо|Да (с popup окном)|
|**Безопасность**|Пароли должны быть закодированы|**Требует HTTPS обязательно**|
|**Production‑ready**|❌ Нет (только тесты)|⚠️ Да, но только с HTTPS|
|**Поддержка logout**|Через удаление из памяти|❌ Нет (браузер помнит)|
|**Поддержка сессий**|Можно комбинировать с сессиями|Обычно без сессий|

---

## 🎯 Типичные ошибки на собеседовании

### ❌ Ошибка 1: «Basic Authentication шифрует пароль»

**Правда:** Base64 — это кодировка, любой может декодировать. Без HTTPS это передача пароля в открытом виде.

### ❌ Ошибка 2: «InMemoryAuthentication небезопасен»

**Правда:** Безопасность зависит от хранения пароля. Если пароль закодирован через BCrypt — безопасен для тестов. Но для production — да, не подходит из-за перезапуска и кластеризации.

### ❌ Ошибка 3: «Они взаимозаменяемы»

**Правда:** Нет. Можно использовать Basic Auth с JdbcAuthentication (БД) или InMemory с Form Login.

### ❌ Ошибка 4: «Basic Auth всегда требует сессию»

**Правда:** Наоборот — Basic Auth обычно используют со STATELESS сессиями. Каждый запрос проверяет заголовок заново.

---

## 🧪 Вопросы для самопроверки (к собеседованию)

1. **Что выведет этот код?**

```java

String decoded = new String(Base64.getDecoder().decode("YWRtaW46MTIz")));
// А) admin:123
// Б) ����:123
// В) admin:123 (в base64)
```
2. **Можно ли использовать InMemoryAuthentication в production с 1000 пользователей?**
	- Ответ: Технически да, но при перезапуске все потеряется. Для прод — никогда.

3. **Чем отличается `UserDetailsService` от `InMemoryUserDetailsManager`?**
    - `UserDetailsService` — интерфейс (только чтение)
    - `InMemoryUserDetailsManager` — реализация с CRUD методами

4. **Что будет, если отправить Basic Auth без HTTPS?**
    - Любой в той же сети сможет перехватить и декодировать пароль.

5. **Как добавить новый пользователя в InMemoryAuthentication во время работы?**

```java
@Autowired
private InMemoryUserDetailsManager manager;
public void addUser(String login, String password) {
    manager.createUser(User.withUsername(login)
        .password(passwordEncoder().encode(password))
        .roles("USER")
        .build());
}
```
---

## 🔗 Связанные заметки

- [[Аутентификация и авторизация в деталях]]
- [[Principal, Authorities, Authentication]]
- [[UserDetails и UserDetailsService]]
- [[PasswordEncoder (BCrypt, SCrypt, Argon2)]]
- [[SessionManagement vs Stateless]]

[[#^questions|Список вопросов]]
## Вопрос №5. Как мы можем добавить секьюрность к контроллеру? (минимум 2 способа). ^question5

## 🎯 Суть вопроса
Контроллеры — это входные точки в приложение. Spring Security предоставляет несколько способов их защитить — от декларативных аннотаций до программной проверки прямо внутри методов.

## 🔐 Способ 1: Конфигурация `HttpSecurity` (Global / Request Level)

> [!def] Определение
> Защита на уровне **конфигурации HTTP** — правила применяются ко всем запросам до того, как они попадут в контроллер. Самый распространённый и централизованный способ.
### Как это работает
Правила определяются в `SecurityFilterChain` и проверяются цепочкой фильтров **ДО вызова метода контроллера**.
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // Публичные эндпоинты
                .requestMatchers("/api/public/**", "/api/health").permitAll()
                .requestMatchers("/api/login", "/api/register").permitAll()
                
                // Ролевой доступ
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/users/**").hasRole("USER")
                
                // Доступ по привилегиям (более тонко)
                .requestMatchers("/api/reports/**").hasAuthority("VIEW_REPORTS")
                
                // Матчеры по HTTP методу + пути
                .requestMatchers(HttpMethod.POST, "/api/posts/**").hasRole("EDITOR")
                .requestMatchers(HttpMethod.DELETE, "/api/posts/**").hasRole("ADMIN")
                
                // Всё остальное — требует аутентификации
                .anyRequest().authenticated()
            )
            // Механизм аутентификации
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```
### Детали матчеров (важно для собеса)

|Матчер|Пример|Что делает|
|---|---|---|
|`requestMatchers(String...)`|`/api/users/**`|Ant-style шаблоны|
|`requestMatchers(HttpMethod, String...)`|`POST, /api/users`|Учитывает метод HTTP|
|`requestMatchers(Predicate<Request>)`|Кастомная логика|Максимальная гибкость|
|**deprecated** `antMatchers`|—|Было до 5.8, используйте `requestMatchers`|

### ✅ Плюсы

- Централизованное управление (всё в одном месте)
- Высокая производительность (фильтры до контроллера)
- Легко читать и поддерживать
- Поддерживает любые механизмы авторизации

### ❌ Минусы

- Не работает для защиты отдельных методов внутри одного эндпоинта
- Сложно выразить бизнес-правила типа "пользователь может редактировать только свои посты"

---

## 🔐 Способ 2: Метод-уровень (Method Security) с аннотациями

> [!def] Определение  
> Защита **на уровне методов контроллера** с помощью аннотаций. Позволяет применять правила после того, как запрос уже сопоставлен с конкретным методом, и даже на основе аргументов метода.

### Включение механизма

```java
@Configuration
@EnableMethodSecurity  // ← Включаем метод-секьюрити (Spring Security 6+)
// @EnableGlobalMethodSecurity для старых версий
public class MethodSecurityConfig {
    // Можно оставить пустым
}
```
### Аннотации для защиты контроллеров

#### 2.1 `@PreAuthorize` — проверка ДО выполнения (самый частый)

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    // Только для администраторов
    @GetMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // Пользователь может видеть только себя (проверка на основе аргумента)
    @GetMapping("/profile")
    @PreAuthorize("#id == authentication.principal.id")
    public User getProfile(@RequestParam Long id) {
        return userService.findById(id);
    }
    
    // Сложное бизнес-правило
    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN') or (#id == authentication.principal.id and @userSecurity.isOwner(#id))")
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
    
    // Доступ по комбинации роли и времени
    @PostMapping
    @PreAuthorize("hasRole('ADMIN') and T(java.time.LocalTime).now().isBefore(T(java.time.LocalTime).of(18, 0))")
    public User createUser(@RequestBody UserDto dto) {
        return userService.create(dto);
    }
}
```
#### 2.2 `@PostAuthorize` — проверка ПОСЛЕ выполнения

```java
@RestController
public class DocumentController {
    // Проверяет результат выполнения метода
    @GetMapping("/document/{id}")
    @PostAuthorize("returnObject.ownerId == authentication.principal.id or hasRole('ADMIN')")
    public Document getDocument(@PathVariable Long id) {
        return documentService.findById(id); // Метод всё равно выполнится!
    }
}
```

> [!warning] Важно  
> `@PostAuthorize` не предотвращает выполнение метода — он выполняется, а потом проверяется результат. Это создаёт риск утечки данных через исключения или побочные эффекты. Используйте осторожно!

#### 2.3 `@PreFilter` / `@PostFilter` — фильтрация коллекций

```java
@RestController
public class ProductController {
    // Фильтрует входную коллекцию (удаляет элементы, к которым нет доступа)
    @PostMapping("/products/batch")
    @PreFilter(filterTarget = "products", value = "filterObject.ownerId == authentication.principal.id")
    public void updateBatch(@RequestBody List<Product> products) {
        productService.updateAll(products); // products уже отфильтрован
    }
    
    // Фильтрует выходную коллекцию
    @GetMapping("/products")
    @PostFilter("filterObject.price < 100 or hasRole('ADMIN')")
    public List<Product> getProducts() {
        return productService.findAll(); // Результат будет отфильтрован
    }
}
```
### Полный пример метода с PreAuthorize

```java
@RestController
@RequestMapping("/api/posts")
public class PostController {
    @Autowired
    private PostService postService;
    
    @GetMapping("/{id}")
    @PreAuthorize(
        "@postSecurity.canRead(authentication, #id) and " +
        "!@blockedUserService.isBlocked(authentication.principal.id, #id)"
    )
    public Post getPost(@PathVariable Long id) {
        return postService.findById(id);
    }
    
    // Вспомогательный бин для сложной логики (можно вызывать через @)
    @Component("postSecurity")
    public static class PostSecurityBean {
        public boolean canRead(Authentication auth, Long postId) {
            UserPrincipal principal = (UserPrincipal) auth.getPrincipal();
            Post post = postService.findById(postId); // ⚠️ Риск второго запроса к БД
            return principal.getId().equals(post.getAuthorId()) || 
                   principal.getRoles().contains("ROLE_ADMIN");
        }
    }
}
```
### Доступные выражения в `@PreAuthorize`

|Выражение|Что проверяет|Пример|
|---|---|---|
|`hasRole('ADMIN')`|Имеет роль `ROLE_ADMIN`|`hasRole('USER')`|
|`hasAuthority('WRITE')`|Имеет привилегию|`hasAuthority('DELETE_POST')`|
|`hasAnyRole('ADMIN', 'MANAGER')`|Любую из ролей||
|`isAuthenticated()`|Прошёл аутентификацию||
|`isAnonymous()`|Неаутентифицированный||
|`permitAll()`|Всегда разрешено||
|`denyAll()`|Всегда запрещено||
|`#id == authentication.principal.id`|ID из запроса = ID пользователя||
|`@bean.method(#arg)`|Вызов метода спринг-бина|`@userSecurity.isOwner(#id)`|
|`T(Class).staticMethod()`|Статический метод|`T(java.time.LocalDate).now().isAfter(...)`|

### ✅ Плюсы

- Максимальная гибкость (доступ к аргументам и возврату)
- Элегантно выражает бизнес-правила
- Декларативность (код читает намерения)
- Поддержка сложных выражений SpEL

### ❌ Минусы

- Может быть перегружен сложными выражениями
- Производительность при частых вызовах бинов внутри выражений
- Легко забыть включить `@EnableMethodSecurity`

---

## 📊 Сравнение способов

|Критерий|HttpSecurity (URL)|Method Security|
|---|---|---|
|**Уровень защиты**|До вызова контроллера|Внутри метода контроллера|
|**Доступ к аргументам метода**|❌ Нет (только URL, метод, заголовки)|✅ Да (через #параметр)|
|**Доступ к возвращаемому значению**|❌ Нет|✅ Да (PostAuthorize)|
|**Бизнес-правила**|Сложно (`requestMatchers` с предикатами)|Легко (SpEL, бины)|
|**Производительность**|Высокая (фильтры до диспетчера)|Ниже (после диспетчера, через прокси)|
|**Централизация**|✅ Все правила в одном месте|❌ Аннотации разбросаны по контроллерам|
|**Когда использовать**|Ролевой доступ, статические URL|Доступ на основе данных (`#id == principal.id`)|

---

## 🧪 Способ 3: Программная проверка внутри метода (ручной режим)

> [!def] Определение  
> Явный вызов `SecurityContextHolder` или `AccessDecisionManager` внутри метода контроллера.

```java
@RestController
public class AccountController {
    @Autowired
    private AccessDecisionManager accessManager;
    
    @GetMapping("/account/{id}")
    public Account getAccount(@PathVariable Long id) {
        // Ручная проверка через SecurityContextHolder
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (!auth.getAuthorities().contains(new SimpleGrantedAuthority("ROLE_ADMIN"))) {
            Account account = accountService.findById(id);
            if (!account.getOwnerId().equals(auth.getPrincipal())) {
                throw new AccessDeniedException("Not your account!");
            }
            return account;
        }
        
        // Альтернатива — через AccessDecisionManager
        Object object = new FilterInvocation(request, response, new AntPathRequestMatcher("/account/{id}"));
        try {
            accessManager.decide(auth, object, CollectionUtil.listOf(new WebExpressionVoter()));
        } catch (AccessDeniedException e) {
            throw new ResponseStatusException(HttpStatus.FORBIDDEN);
        }
        
        return accountService.findById(id);
    }
}
```
### ✅ Плюсы

- Полный контроль и понимание логики
- Не требует `@EnableMethodSecurity`
- Легко отлаживать (точки останова)

### ❌ Минусы

- Бойлерплейт код в каждом методе
- Легко забыть про безопасность при изменениях
- Трудно поддерживать централизованные правила
- Нарушает принцип единственной ответственности

> [!tip] Рекомендация  
> Используйте программную проверку ТОЛЬКО для редких, очень специфических случаев, где аннотации не справляются. В 95% достаточно `HttpSecurity` + `@PreAuthorize`.

---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: Что будет, если одновременно использовать `requestMatchers()` и `@PreAuthorize`?

```java
// Конфигурация
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/users/**").hasRole("USER")
    .anyRequest().authenticated()
);
// Контроллер
@RestController
public class UserController {
    @GetMapping("/api/users/{id}")
    @PreAuthorize("hasRole('ADMIN')")  // ← Перебьёт?
    public User getUser() { ... }
}
```
**Ответ:** Запрет по `@PreAuthorize` будет проверен **после** того, как пользователь прошёл `hasRole('USER')` в фильтрах. Оба условия должны выполниться. То есть нужно иметь обе роли — и `USER`, и `ADMIN`.

> [!important] Порядок важен
> 
> 1. `HttpSecurity` (фильтры) — проверяется первым
>     
> 2. `@PreAuthorize` — проверяется внутри прокси контроллера  
>     Чтобы получить 200, нужно пройти **оба** этапа.
>     

### Вопрос 2: Как защитить контроллер от CSRF при использовании Method Security?

**Ответ:** Method Security никак не защищает от CSRF. CSRF защита настраивается отдельно в `HttpSecurity`:

```java
http.csrf(csrf -> csrf.requireCsrfProtectionMatcher(
    new OrRequestMatcher(
        new AntPathRequestMatcher("/api/payment/**", "POST"),
        new AntPathRequestMatcher("/api/settings/**", "PUT")
    )
));
```
### Вопрос 3: Можно ли в `@PreAuthorize` вызвать метод репозитория?

```java
@PreAuthorize("@userRepository.isActive(#userId)")
public User getUser(@PathVariable Long userId) { ... }
```
**Ответ:** Да, но **с осторожностью** — это вызовет ещё один запрос к БД в момент проверки авторизации, до выполнения самого метода. В тяжёлых сценариях может ударить по производительности.

---

## 🏆 Лучшие практики

1. **Базовую роль-доступ** — через `HttpSecurity`
2. **Проверки на основе данных** — через `@PreAuthorize`
3. **Сложные бизнес-правила** — выносите в отдельный бин (как `@userSecurity`)
4. **Избегайте `@PostAuthorize`** — лучше проверять до выполнения
5. **Не храните логику авторизации в контроллере** — аннотации или отдельный сервис
6. **Всегда включайте `@EnableMethodSecurity`** в конфигурации

```java
// Хороший пример — разделение ответственности
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    // Базовый URL-доступ
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) { ... }
}
@Component("security")
public class SecurityBean {
    // Сложная бизнес-логика для @PreAuthorize
    public boolean canAccessPost(Authentication auth, Long postId, String operation) { ... }
}
@RestController
public class PostController {
    @PreAuthorize("@security.canAccessPost(authentication, #id, 'READ')")
    @GetMapping("/posts/{id}")
    public Post get(@PathVariable Long id) { ... }
}
```
---

## 🔗 Связанные заметки

- [[HttpSecurity vs Method Security]]
- [[Spring Security Expression Language (SpEL)]]
- [[CSRF защита в Spring]]
- [[@EnableMethodSecurity детали]]
- [[FilterChainProxy архитектура]]

[[#^questions|Список вопросов]]
## Вопрос №6. Связи таблиц many-to-many one-to-one ^question6

## 🎯 Основы: Зачем нужны связи?
Реляционные базы данных позволяют связывать таблицы между собой через **внешние ключи (foreign keys)**. Правильное проектирование связей — основа нормализации и целостности данных.
```mermaid
erDiagram
    USER ||--o{ ORDER : has
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--|{ ORDER_ITEM : is_in
    USER ||--|| PROFILE : has_one
    STUDENT }|--|| ADDRESS : lives_at
```
---

## 1️⃣ One-to-One (1:1) — Один к одному

> [!def] Определение  
> Каждая запись в таблице A связана **ровно с одной** записью в таблице B, и наоборот.

### Примеры из реальной жизни

|Таблица A|Таблица B|Почему 1:1?|
|---|---|---|
|`user`|`user_profile`|У каждого пользователя — один профиль|
|`employee`|`passport`|У сотрудника один паспорт|
|`product`|`product_details`|Детали расширяют товар (вертикальное партицирование)|
|`team`|`team_statistics`|Статистика команды за сезон|

### Схема БД (на примере User — Profile)

```sql
-- Таблица пользователей (главная)
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL
);
-- Таблица профилей (подчинённая)
CREATE TABLE profiles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    phone VARCHAR(20),
    user_id BIGINT UNIQUE,  -- ← Внешний ключ с UNIQUE = 1:1
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```
### Направления связи

### Реализация в JPA/Hibernate

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    
    // ВЛАДЕЛЕЦ связи (тот, у кого есть внешний ключ)
    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL, 
              fetch = FetchType.LAZY, optional = false)
    private Profile profile;
    
    // Геттеры, сеттеры
}
@Entity
@Table(name = "profiles")
public class Profile {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "first_name")
    private String firstName;
    
    @Column(name = "last_name")
    private String lastName;
    
    // Обратная сторона (владелец внешнего ключа)
    @OneToOne
    @JoinColumn(name = "user_id", unique = true, nullable = false)
    private User user;
    
    // Геттеры, сеттеры
}
```
### Важные параметры `@OneToOne`

|Параметр|Значение|Описание|
|---|---|---|
|`mappedBy`|`"user"`|Указывает, что владелец связи — поле `user` в классе `Profile`|
|`cascade`|`CascadeType.ALL`|Каскадные операции (при сохранении User сохранится и Profile)|
|`fetch`|`FetchType.LAZY`|Ленивая загрузка (не подгружать профиль сразу)|
|`optional`|`false`|Обязательная связь (у каждого User есть Profile)|
|`orphanRemoval`|`true`|Удалять Profile, если удалили связь|

### ✅ Плюсы One-to-One

- Разделение "широких" таблиц для производительности
- Конфиденциальные данные в отдельной таблице
- Гибкость расширения модели

### ❌ Минусы

- Лишние JOIN-запросы при частом использовании
- Можно объединить в одну таблицу (если не лень)

> [!tip] Когда использовать 1:1
> 
> - Когда поля "расширения" используются редко (LAZY загрузка)
>     
> - Когда есть ограничения безопасности (пароли, паспортные данные)
>     
> - Когда количество полей превышает разумный предел (более 30-40)
>     

---

## 2️⃣ Many-to-Many (M:N) — Многие ко многим

> [!def] Определение  
> Запись в таблице A может быть связана со **многими** записями в таблице B, и наоборот.

### Примеры из реальной жизни

|Таблица A|Таблица B|Связующая таблица|Почему M:N?|
|---|---|---|---|
|`student`|`course`|`student_course`|Студент на многих курсах, в курсе много студентов|
|`user`|`role`|`user_role`|У пользователя много ролей, роль у многих пользователей|
|`product`|`category`|`product_category`|Товар в нескольких категориях|
|`book`|`author`|`book_author`|Книга написана несколькими авторами|

### Схема БД

```sql
-- Таблица студентов
CREATE TABLE students (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE
);
-- Таблица курсов
CREATE TABLE courses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    credits INT
);
-- СВЯЗУЮЩАЯ ТАБЛИЦА (junction table)
CREATE TABLE student_course (
    student_id BIGINT,
    course_id BIGINT,
    enrollment_date DATE DEFAULT CURRENT_DATE,
    grade VARCHAR(2),
    PRIMARY KEY (student_id, course_id),  -- ← Составной первичный ключ
    FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE CASCADE
);
```
### Варианты реализации M:N

### Реализация в JPA/Hibernate (простая, без доп. полей)

```java
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    private String email;
    
    // Владелец связи
    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_course",                    // Имя связующей таблицы
        joinColumns = @JoinColumn(name = "student_id"),   // FK на текущую таблицу
        inverseJoinColumns = @JoinColumn(name = "course_id") // FK на противоположную
    )
    private Set<Course> courses = new HashSet<>();
    
    // Геттеры, сеттеры
}
@Entity
@Table(name = "courses")
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private Integer credits;
    
    // Обратная сторона (mappedBy указывает на поле в Student)
    @ManyToMany(mappedBy = "courses", fetch = FetchType.LAZY)
    private Set<Student> students = new HashSet<>();
    
    // Геттеры, сеттеры
}
```
### Реализация с дополнительными полями (правильный подход)

> [!warning] Важно для собеседования  
> Если в связующей таблице есть дополнительные поля (дата, оценка, статус), НЕЛЬЗЯ использовать `@ManyToMany`. Нужно создать отдельный Entity для связки.

```java
// Промежуточная сущность
@Entity
@Table(name = "enrollments")
public class Enrollment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "student_id", nullable = false)
    private Student student;
    
    @ManyToOne
    @JoinColumn(name = "course_id", nullable = false)
    private Course course;
    
    @Column(name = "enrollment_date")
    private LocalDate enrollmentDate;
    
    private String grade; // A, B, C, D, F
    
    private Boolean active = true;
    
    // Геттеры, сеттеры
}
// Student с OneToMany на Enrollment
@Entity
public class Student {
    @Id
    private Long id;
    
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL)
    private Set<Enrollment> enrollments = new HashSet<>();
    
    // Хелпер для получения курсов
    public Set<Course> getCourses() {
        return enrollments.stream()
            .map(Enrollment::getCourse)
            .collect(Collectors.toSet());
    }
}
// Course с OneToMany на Enrollment
@Entity
public class Course {
    @Id
    private Long id;
    
    @OneToMany(mappedBy = "course")
    private Set<Enrollment> enrollments = new HashSet<>();
}
```
### Параметры `@ManyToMany`

|Параметр|Описание|
|---|---|
|`fetch`|`FetchType.LAZY` (всегда LAZY для M:N!)|
|`cascade`|Осторожно! `CascadeType.ALL` может удалить всё|
|`mappedBy`|На обратной стороне указывает на поле владельца|

> [!danger] Опасность каскадов в M:N
> 
> java
> 
> // НЕ ДЕЛАЙТЕ ТАК!
> @ManyToMany(cascade = CascadeType.ALL)  // Удалит всех студентов! 
> // Правильно:
> @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})

---

## 📊 Полное сравнение One-to-One и Many-to-Many

|Критерий|One-to-One (1:1)|Many-to-Many (M:N)|
|---|---|---|
|**Количество записей с одной стороны**|Одна|Много|
|**Количество записей с другой стороны**|Одна|Много|
|**Нужна отдельная таблица?**|Нет (хватит FK + UNIQUE)|Да (обязательно)|
|**Доп. поля в связке**|Не бывает|Часто бывают (дата, статус)|
|**Типичный fetch**|LAZY (иногда EAGER)|Всегда LAZY|
|**В JPA аннотация**|`@OneToOne`|`@ManyToMany` или два `@OneToMany`|
|**Каскадное удаление**|`ON DELETE CASCADE`|Осторожно, цепная реакция|
|**Производительность**|1 JOIN|2 JOIN (через связку)|

---

## 🧪 Дополнительные связи (для полноты картины)

### One-to-Many (1:N) — самый частый случай

> [!info] Кратко  
> Запись в таблице A связана с **несколькими** записями в таблице B, но каждая запись B связана с **одной** записью A.

```sql
-- Пример: Category (1) → Product (N)
CREATE TABLE categories (id BIGINT PRIMARY KEY, name VARCHAR);
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR,
    category_id BIGINT,  -- ← внешний ключ
    FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

```java
@Entity
public class Category {
    @OneToMany(mappedBy = "category")
    private List<Product> products;
}
@Entity  
public class Product {
    @ManyToOne
    @JoinColumn(name = "category_id")
    private Category category;
}
```
---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: В чём разница между `FetchType.LAZY` и `EAGER` для OneToOne?

**Ответ:**

- `LAZY` — данные загружаются только при вызове геттера (прокси-объект)
- `EAGER` — загружаются сразу через JOIN или дополнительный SELECT

```java
// LAZY — профиль не загружен при загрузке User
User user = userRepository.findById(1L);  // SELECT * FROM users
user.getProfile().getFirstName();          // SELECT * FROM profiles
// EAGER — профиль загружается сразу
User user = userRepository.findById(1L);   // SELECT * FROM users LEFT JOIN profiles
```

> [!important] Для OneToOne LAZY может не сработать без `optional=false`
> 
> java
> 
> @OneToOne(fetch = FetchType.LAZY)  // может проигнорироваться
> // Решение:
> @OneToOne(fetch = FetchType.LAZY, optional = false)  // работает

### Вопрос 2: Как удалить студента из курса в M:N?

```java
// Вариант 1: через Set (без доп. полей)
Student student = studentRepository.findById(1L);
Course course = courseRepository.findById(2L);
student.getCourses().remove(course);
studentRepository.save(student);
// Вариант 2: через Enrollment Entity
Enrollment enrollment = enrollmentRepository.findByStudentAndCourse(student, course);
enrollmentRepository.delete(enrollment);
```
### Вопрос 3: Как реализовать M:N с составным первичным ключом (`@IdClass`)?

```java
// Класс составного ключа
public class EnrollmentId implements Serializable {
    private Long student;
    private Long course;
    // equals() и hashCode()
}
@Entity
@IdClass(EnrollmentId.class)
public class Enrollment {
    @Id
    @ManyToOne
    @JoinColumn(name = "student_id")
    private Student student;
    
    @Id
    @ManyToOne
    @JoinColumn(name = "course_id")
    private Course course;
    
    private LocalDate enrollmentDate;
}
```
### Вопрос 4: N+1 проблема в OneToMany и как её решить?

**Проблема:**

```java
// Это сделает N+1 запросов
List<Category> categories = categoryRepository.findAll();
for (Category category : categories) {
    System.out.println(category.getProducts().size()); // каждый раз SELECT
}
```

**Решения:**

```java
// 1. JOIN FETCH
@Query("SELECT DISTINCT c FROM Category c LEFT JOIN FETCH c.products")
List<Category> findAllWithProducts();
// 2. Entity Graph
@EntityGraph(attributePaths = "products")
List<Category> findAll();
// 3. @NamedEntityGraph
@NamedEntityGraph(name = "Category.withProducts", attributeNodes = @NamedAttributeNode("products"))
```
---

## 🏆 Лучшие практики


1. **Всегда используйте `Set` вместо `List` для `@OneToMany` и `@ManyToMany`** (избегайте дублей и проблем с персистентностью)
2. **Всегда `FetchType.LAZY`** — EAGER только если вы точно понимаете последствия
3. **Для M:N с доп. полями — создавайте отдельный Entity**
4. **Используйте `cascade = {CascadeType.PERSIST, CascadeType.MERGE}`** для M:N, избегайте `ALL` и `REMOVE`
5. **Всегда инициализируйте коллекции** `private Set<Course> courses = new HashSet<>();

```java
// Правильный паттерн для билдера
Student student = new Student();
student.setName("Alice");
student.setCourses(new HashSet<>());  // ← не забыть!
student.getCourses().add(course);
```

---

## 🔗 Связанные заметки

- [[JPA и Hibernate основы]]
- [[N+1 проблема и решения]]
- [[Entity Graphs в JPA]]
- [[Каскадные операции (CascadeType)]]

[[#^questions|Список вопросов]]
## Вопрос №7. Как работают каскады для таблиц и какие они бывают. ^question7

## 🎯 Что такое каскады (Cascades)?

> [!def] Определение
> **Каскадирование** — это механизм, при котором операция, выполняемая над родительской сущностью (сохранение, удаление, обновление), **автоматически распространяется** на связанные дочерние сущности.
### Метафора для понимания
```mermaid
flowchart LR
    subgraph "Родитель"
        P[📁 Папка]
    end
    
    subgraph "Каскадное действие"
        D[🗑️ Удалить папку]
    end
    
    subgraph "Дочерние элементы"
        C1[📄 Файл 1]
        C2[📄 Файл 2]
        C3[📁 Вложенная папка<br>├─ 📄 Файл 3<br>└─ 📄 Файл 4]
    end
    
    P --> D
    D -.->|каскадно| C1
    D -.->|каскадно| C2
    D -.->|каскадно| C3
```
---

## 📋 Все типы CascadeType в JPA

```java
public enum CascadeType {
    ALL,        // Все операции
    PERSIST,    // Сохранение
    MERGE,      // Обновление (слияние)
    REMOVE,     // Удаление
    REFRESH,    // Обновление состояния из БД
    DETACH      // Отсоединение от persistence context
}
```
### Таблица значений с примерами

|CascadeType|Что делает|Когда использовать|Пример|
|---|---|---|---|
|**PERSIST**|При `em.persist(parent)` сохраняются и все `child`|Создание нового графа объектов|Новый заказ + новый товар|
|**MERGE**|При `em.merge(parent)` обновляются и `child`|Обновление существующего графа|Изменение заказа и позиций|
|**REMOVE**|При `em.remove(parent)` удаляются и `child`|Удаление агрегата целиком|Удалить блог + все посты|
|**REFRESH**|При `em.refresh(parent)` перезагружаются и `child`|Сброс изменений из БД|Откат локальных правок|
|**DETACH**|При `em.detach(parent)` отсоединяются и `child`|Работа в нескольких EM|Сериализация/десериализация|
|**ALL**|Всё вышеперечисленное|Полное управление жизненным циклом|Владелец агрегата|

---

## 🔍 Детальный разбор каждого типа

### 1️⃣ CascadeType.PERSIST

```java
@Entity
public class Order {
    @Id
    @GeneratedValue
    private Long id;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST)
    private List<OrderItem> items = new ArrayList<>();
    
    // Геттеры, сеттеры
}
@Entity
public class OrderItem {
    @Id
    @GeneratedValue
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "order_id")
    private Order order;
    
    private String productName;
    private Integer quantity;
}
// Использование
Order order = new Order();
OrderItem item = new OrderItem();
item.setProductName("Laptop");
item.setQuantity(1);
item.setOrder(order);  // ← важная обратная связь!
order.getItems().add(item);
// Сохраняем только заказ
entityManager.persist(order);  // INSERT в Order И OrderItem!
// БЕЗ PERSIST пришлось бы:
entityManager.persist(order);
entityManager.persist(item);  // ← отдельно
```

> [!warning] Важно  
> Для `PERSIST` каскада **нужно явно установить обе стороны связи**:
> 
> ```java
> item.setOrder(order);     // ← обратная сторона
> order.getItems().add(item); // ← владелец
> ```

### 2️⃣ CascadeType.MERGE

```java
@Entity
public class Category {
    @OneToMany(mappedBy = "category", cascade = CascadeType.MERGE)
    private List<Product> products = new ArrayList<>();
}
// Использование
Category category = entityManager.find(Category.class, 1L);
category.setName("Electronics Updated");
for (Product product : category.getProducts()) {
    product.setPrice(product.getPrice() * 1.1);  // +10%
}
// MERGE обновит и Category, и все Product
entityManager.merge(category);  // UPDATE category + UPDATE products
```
### 3️⃣ CascadeType.REMOVE (самый опасный!)

```java
@Entity
public class Blog {
    @Id
    private Long id;
    
    @OneToMany(mappedBy = "blog", cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<Post> posts = new ArrayList<>();
}
@Entity
public class Post {
    @ManyToOne
    @JoinColumn(name = "blog_id")
    private Blog blog;
    
    @OneToMany(mappedBy = "post", cascade = CascadeType.REMOVE)
    private List<Comment> comments = new ArrayList<>();
}
// Использование
Blog blog = entityManager.find(Blog.class, 1L);
entityManager.remove(blog);  // DELETE blog + DELETE all posts + DELETE all comments
```

> [!danger] Опасность CascadeType.REMOVE
> 
> ```java
> // МОЛНИЕНОСНОЕ УДАЛЕНИЕ ВСЕХ ДАННЫХ!
> @ManyToMany(cascade = CascadeType.REMOVE)  // ← НИКОГДА ТАК НЕ ДЕЛАЙТЕ!
> // При удалении одного студента удалятся все курсы, 
> // а при удалении курса — все студенты
> ```

### 4️⃣ CascadeType.REFRESH

```java
@Entity
public class Account {
    @OneToOne(cascade = CascadeType.REFRESH)
    private User user;
}
// Ситуация: кто-то изменил данные в БД напрямую
Account account = entityManager.find(Account.class, 1L);
// account.user.getEmail() устарел (был изменён в БД через другой запрос)
// Принудительная перезагрузка из БД
entityManager.refresh(account);  // SELECT account + SELECT user (каскадно)
```
### 5️⃣ CascadeType.DETACH

```java
@Entity
public class Document {
    @OneToMany(cascade = CascadeType.DETACH)
    private List<Page> pages;
}
// Отсоединяем весь граф объектов от persistence context
Document doc = entityManager.find(Document.class, 1L);
entityManager.detach(doc);  // doc и все pages больше не отслеживаются JPA
// Изменения после detach НЕ попадут в БД
doc.setTitle("New Title");  // Игнорируется
```
### 6️⃣ CascadeType.ALL

```java
@Entity
public class AggregateRoot {
    @OneToMany(mappedBy = "parent", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Child> children = new ArrayList<>();
}
// Это эквивалентно перечислению ВСЕХ типов:
// cascade = {PERSIST, MERGE, REMOVE, REFRESH, DETACH}
```
---

## 🆚 Отличие JPA каскадов от SQL каскадов

> [!important] Ключевое различие  
> **JPA каскады** — работают на уровне Java-объектов (в памяти, через EntityManager)  
> **SQL каскады** — работают на уровне базы данных (DEFAULT, CASCADE, SET NULL)

### Сравнение

|Характеристика|JPA Cascade|SQL Cascade|
|---|---|---|
|**Уровень**|Приложение (ORM)|База данных|
|**Когда срабатывает**|При вызове `em.persist()`, `em.remove()`|При прямом DELETE/UPDATE в SQL|
|**Видимость**|Только через JPA|Любые операции с БД|
|**Конфигурация**|Аннотации `cascade = ...`|`ON DELETE CASCADE` в DDL|
|**Пример**|`@OneToMany(cascade = REMOVE)`|`FOREIGN KEY ... ON DELETE CASCADE`|

### Пример SQL каскадов

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY
);
CREATE TABLE order_items (
    id BIGINT PRIMARY KEY,
    order_id BIGINT,
    FOREIGN KEY (order_id) 
        REFERENCES orders(id) 
        ON DELETE CASCADE      -- ← SQL каскад
        ON UPDATE SET NULL     -- ← SQL каскад
);
```
### Как работают вместе

```java
// Если БД уже имеет ON DELETE CASCADE
@Entity
public class Order {
    @OneToMany(mappedBy = "order")  // БЕЗ cascade = REMOVE
    private List<OrderItem> items;
}
// При удалении заказа:
entityManager.remove(order);  
// 1. JPA удаляет заказ (DELETE FROM orders)
// 2. База данных САМА удаляет связанные order_items (через SQL CASCADE)
// 3. items в памяти становятся detached (проблема!)
```

> [!warning] Лучшая практика  
> **Не дублируйте каскады**. Выберите один уровень:
> 
> - JPA каскады — для управления жизненным циклом объектов
>     
> - SQL каскады — для целостности БД (даже при прямых запросах)
>     

---

## 🧪 Дополнительный механизм: `orphanRemoval`

> [!def] Определение  
> **orphanRemoval** — автоматическое удаление дочерних сущностей, которые были **исключены из коллекции родителя**.

```java
@Entity
public class Parent {
    @OneToMany(mappedBy = "parent", 
               cascade = CascadeType.ALL, 
               orphanRemoval = true)  // ← ключевой параметр
    private List<Child> children = new ArrayList<>();
}
// Как работает
Parent parent = entityManager.find(Parent.class, 1L);
Child child = parent.getChildren().get(0);
// Удаляем из коллекции
parent.getChildren().remove(child);  // child исчез из коллекции
entityManager.merge(parent);  
// JPA выполнит DELETE FROM child WHERE id = ? (как сирота)
// БЕЗ orphanRemoval = false (по умолчанию)
// child просто становится несвязанным (foreign key = NULL, если nullable)
```
### orphanRemoval vs CascadeType.REMOVE

|Характеристика|`orphanRemoval = true`|`cascade = REMOVE`|
|---|---|---|
|**Что делает**|Удаляет при удалении ИЗ КОЛЛЕКЦИИ|Удаляет при удалении РОДИТЕЛЯ|
|**Триггер**|`parent.getChildren().remove(child)`|`em.remove(parent)`|
|**Результат**|DELETE запрос к дочерней|DELETE запрос к дочерней|
|**Типичное место**|`@OneToMany` (владелец)|Любая связь|
|**Безопасность**|Более безопасно (только сироты)|Опасно (каскадная бомба)|

---

## 📊 Примеры комбинаций для реальных сценариев

### Сценарий 1: Блог (Blog → Post → Comment)

```java
@Entity
public class Blog {
    @OneToMany(mappedBy = "blog", 
               cascade = {CascadeType.PERSIST, CascadeType.MERGE},
               orphanRemoval = true)
    private List<Post> posts = new ArrayList<>();
    // REMOVE нет, чтобы случайно не удалить посты
}
@Entity
public class Post {
    @ManyToOne
    @JoinColumn(name = "blog_id")
    private Blog blog;
    
    @OneToMany(mappedBy = "post",
               cascade = CascadeType.ALL,    // Комментарии живут и умирают с постом
               orphanRemoval = true)
    private List<Comment> comments = new ArrayList<>();
}
@Entity
public class Comment {
    @ManyToOne
    @JoinColumn(name = "post_id")
    private Post post;
}
```
### Сценарий 2: Заказ (Order → OrderItem → Product)

```java
@Entity
public class Order {
    @OneToMany(mappedBy = "order",
               cascade = CascadeType.ALL,    // Полный контроль над OrderItem
               orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
}
@Entity
public class OrderItem {
    @ManyToOne
    @JoinColumn(name = "order_id")
    private Order order;
    
    @ManyToOne  // НЕТ каскадов на Product!
    @JoinColumn(name = "product_id")
    private Product product;
}
```
### Сценарий 3: Many-to-Many без доп. полей

```java
@Entity
public class Student {
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(...)
    private Set<Course> courses = new HashSet<>();
    // REMOVE отсутствует — удаление студента НЕ удаляет курсы
}
// Добавление нового курса существующему студенту
Course newCourse = new Course("Spring Security");
student.getCourses().add(newCourse);
entityManager.merge(student);  // INSERT course + INSERT student_course
```
---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: Что будет при таком коде?

```java
@Entity
public class A {
    @OneToMany(cascade = CascadeType.REMOVE)
    private List<B> bs = new ArrayList<>();
}
// ...
A a = entityManager.find(A.class, 1L);
entityManager.remove(a);
```
**Ответ:** Удалятся все связанные `B`, даже если на них есть другие ссылки (нарушение внешних ключей → Exception).

### Вопрос 2: Чем отличается `cascade = REMOVE` от `orphanRemoval = true`?

**Ответ:**

- `REMOVE` срабатывает только при явном удалении родителя
- `orphanRemoval` срабатывает при удалении дочернего из коллекции (даже если родитель остаётся)

### Вопрос 3: Нужен ли `cascade = PERSIST` для `@ManyToOne`?

```java
@Entity
public class Child {
    @ManyToOne(cascade = CascadeType.PERSIST)  // ← имеет смысл?
    private Parent parent;
}
```
**Ответ:** Да, но редко. Если сохранять Child с новым Parent, то Parent тоже сохранится автоматически.

### Вопрос 4: Как избежать каскадного удаления через многие-ко-многим?

**Проблема:**
```java
@ManyToMany(cascade = CascadeType.REMOVE)  // БОМБА!
```

**Решение:**
```java
@ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
```

Или вообще без каскадов, управлять связующей таблицей явно.

---

## 🏆 Best Practices для каскадов

```java
// ✅ ХОРОШО: Минимальные каскады
@OneToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE}, orphanRemoval = true)
// ✅ ХОРОШО: Полный контроль над агрегатом
@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
// ❌ ПЛОХО: REMOVE без необходимости
@ManyToMany(cascade = CascadeType.REMOVE)  // Никогда!
// ❌ ПЛОХО: ALL на ManyToOne
@ManyToOne(cascade = CascadeType.ALL)  // Сохранит родителя при сохранении ребёнка
// ❌ ПЛОХО: Каскады на обе стороны (цикл)
@OneToMany(cascade = CascadeType.ALL)   // Parent → Child
@ManyToOne(cascade = CascadeType.ALL)   // Child → Parent (бесконечный каскад!)
```
### Золотые правила

|Правило|Почему|
|---|---|
|**Всегда `orphanRemoval = true` для владельца 1:N**|Автоматическая чистка сирот|
|**Никогда `CascadeType.REMOVE` на M:N**|Удалит слишком много|
|**Всегда указывать каскады явно**|Не полагаться на defaults|
|**Избегать `CascadeType.ALL` на `@ManyToOne`**|Неожиданные сохранения|
|**Проверять на циклы**|Бесконечная рекурсия при `toString()`|

---

## 🔗 Связанные заметки

- [[Связи таблиц many-to-many one-to-one]]
- [[JPA Entity Lifecycle (persist, merge, remove, detach, refresh)]]
- [[OrphanRemoval vs CascadeType.REMOVE]]
- [[Проблемы с N+1 и каскадами]]

[[#^questions|Список вопросов]]
## Вопрос №8. Bootstrap.

## 🎯 Что такое Bootstrap? ^question8

> [!def] Определение
> **Bootstrap** — это самый популярный **CSS-фреймворк** с открытым исходным кодом для разработки адаптивных (responsive) и mobile-first веб-интерфейсов. Содержит готовые компоненты на HTML, CSS и JavaScript.

```mermaid
flowchart LR
    subgraph "Bootstrap Core"
        A[CSS<br>Typography, Grid, Utilities]
        B[JavaScript<br>Modal, Dropdown, Tooltip]
        C[Icons<br>Bootstrap Icons]
    end
    
    subgraph "What you build"
        D[Responsive Layouts]
        E[UI Components]
        F[Prototypes & MVPs]
    end
    
    A --> D
    A --> E
    B --> E
    C --> E
    D --> F
    E --> F
```
### Краткая история

|Версия|Год|Ключевые изменения|
|---|---|---|
|**Bootstrap 1**|2011|Создан Twitter (Mark Otto, Jacob Thornton)|
|**Bootstrap 2**|2012|Добавлена адаптивная сетка (responsive grid)|
|**Bootstrap 3**|2013|Mobile-first подход, flat дизайн|
|**Bootstrap 4**|2018|Переход на Flexbox, Sass вместо Less|
|**Bootstrap 5**|2021|**Удалён jQuery**, добавлены RTL, CSS-переменные|

> [!important] Для Java-разработчика  
> Bootstrap 5 больше **не требует jQuery** — это важно для современных проектов, где jQuery считается устаревшим.

---

## 📦 Основные компоненты Bootstrap

### 1. Grid System (Сетка) — самое важное

```html
<!-- Контейнер (обёртка) -->
<div class="container">  <!-- фиксированная ширина -->
    <div class="row">      <!-- строка (flex-контейнер) -->
        <div class="col">Автоматическая ширина</div>
        <div class="col">Автоматическая ширина</div>
        <div class="col">Автоматическая ширина</div>
    </div>
    
    <div class="row">
        <div class="col-6">6 колонок (половина)</div>
        <div class="col-6">6 колонок (половина)</div>
    </div>
    
    <div class="row">
        <div class="col-md-8">8 на desktop, 12 на mobile</div>
        <div class="col-md-4">4 на desktop, 12 на mobile</div>
    </div>
</div>
```
### Брейкпоинты (адаптивность)

|Брейкпоинт|Ширина экрана|Префикс|Пример|
|---|---|---|---|
|**xs** (extra small)|< 576px|`col-*`|телефоны|
|**sm** (small)|≥ 576px|`col-sm-*`|телефоны (горизонтально)|
|**md** (medium)|≥ 768px|`col-md-*`|планшеты|
|**lg** (large)|≥ 992px|`col-lg-*`|ноутбуки|
|**xl** (extra large)|≥ 1200px|`col-xl-*`|десктопы|
|**xxl**|≥ 1400px|`col-xxl-*`|большие мониторы|

```html
<!-- Пример: на телефоне 12 колонок, на планшете 6, на десктопе 4 -->
<div class="col-12 col-md-6 col-lg-4">Card</div>
```
### 2. UI Компоненты (самые частые)

```html
<!-- Кнопки -->
<button class="btn btn-primary">Primary</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-outline-success">Outline</button>
<!-- Карточки -->
<div class="card" style="width: 18rem;">
  <img src="..." class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Заголовок</h5>
    <p class="card-text">Текст карточки</p>
    <a href="#" class="btn btn-primary">Кнопка</a>
  </div>
</div>
<!-- Модальное окно (требует JS) -->
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#exampleModal">
  Открыть модалку
</button>
<div class="modal fade" id="exampleModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Заголовок</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        <p>Содержимое...</p>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Закрыть</button>
        <button type="button" class="btn btn-primary">Сохранить</button>
      </div>
    </div>
  </div>
</div>
<!-- Навигационная панель -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">Logo</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav">
        <li class="nav-item"><a class="nav-link active" href="#">Главная</a></li>
        <li class="nav-item"><a class="nav-link" href="#">О нас</a></li>
      </ul>
    </div>
  </div>
</nav>
```
### 3. Утилиты (Utility Classes) — Bootstrap 5 фишка

```html
<!-- Отступы (margin/padding) -->
<div class="m-3 p-2">margin 1rem, padding 0.5rem</div>
<div class="mt-4 mb-2 ms-1 me-3">разные стороны</div>
<div class="mx-auto">margin-left/right auto (центрирование)</div>
<!-- Цвета текста и фона -->
<p class="text-primary bg-dark">Синий текст на тёмном фоне</p>
<p class="text-success">Зелёный текст</p>
<div class="bg-warning p-3">Жёлтый фон</div>
<!-- Display и Flex -->
<div class="d-none d-md-block">Скрыто на телефонах, видно на планшетах+</div>
<div class="d-flex justify-content-between align-items-center">
    <span>Левый элемент</span>
    <span>Правый элемент</span>
</div>
<!-- Border и Shadow -->
<div class="border rounded shadow-sm p-3">Рамка + скругление + тень</div>
```
---

## 🚀 Как подключить Bootstrap

### Способ 1: CDN (самый быстрый, для прототипов)

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Demo</title>
    
    <!-- CSS Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Иконки Bootstrap (опционально) -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css">
</head>
<body>
    <h1>Hello, Bootstrap!</h1>
    
    <!-- JS Bootstrap (Popper + Bootstrap) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
### Способ 2: Dependency для Java/Spring проектов

```xml
<!-- Maven (WebJars) -->
<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>bootstrap</artifactId>
    <version>5.3.0</version>
</dependency>
```

```gradle
// Gradle
implementation 'org.webjars:bootstrap:5.3.0'
```

```html
<!-- В шаблоне Thymeleaf -->
<link th:href="@{/webjars/bootstrap/5.3.0/css/bootstrap.min.css}" rel="stylesheet">
<script th:src="@{/webjars/bootstrap/5.3.0/js/bootstrap.bundle.min.js}"></script>
```
---

## ⚖️ Bootstrap vs Альтернативы

|Фреймворк|Сильные стороны|Слабые стороны|
|---|---|---|
|**Bootstrap**|Популярность, документация, сообщество, готовые компоненты|"Все сайты выглядят одинаково" (если без кастомизации)|
|**Tailwind CSS**|Максимальная кастомизация, утилитарный подход, меньший CSS|Крутая кривая обучения, html превращается в "суп" из классов|
|**Materialize**|Реализация Material Design от Google|Медленное обновление, меньше компонентов|
|**Bulma**|Чистый CSS (без JS), современный|Меньше сообщества|
|**UI Kit**|Легковесный, гибкий|Меньше документации|

### Код сравнения (Bootstrap vs Tailwind)

```html
<!-- Bootstrap -->
<button class="btn btn-primary px-4 py-2 rounded-lg shadow-md">
    Кнопка
</button>
<!-- Tailwind CSS -->
<button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded shadow">
    Кнопка
</button>
```
---

## 🎯 Bootstrap в контексте Java/Spring

### Типичное использование в Spring MVC + Thymeleaf

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <link th:href="@{/webjars/bootstrap/5.3.0/css/bootstrap.min.css}" rel="stylesheet">
</head>
<body>
<div class="container mt-5">
    <div class="row">
        <div class="col-md-6 offset-md-3">
            <div class="card">
                <div class="card-header bg-primary text-white">
                    <h4>Форма регистрации</h4>
                </div>
                <div class="card-body">
                    <form th:action="@{/register}" th:object="${user}" method="post">
                        <div class="mb-3">
                            <label class="form-label">Email</label>
                            <input type="email" th:field="*{email}" class="form-control" 
                                   th:classappend="${#fields.hasErrors('email')} ? 'is-invalid' : ''">
                            <div class="invalid-feedback" th:errors="*{email}">Ошибка</div>
                        </div>
                        
                        <div class="mb-3">
                            <label class="form-label">Пароль</label>
                            <input type="password" th:field="*{password}" class="form-control">
                        </div>
                        
                        <button type="submit" class="btn btn-primary w-100">Зарегистрироваться</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
<script th:src="@{/webjars/bootstrap/5.3.0/js/bootstrap.bundle.min.js}"></script>
</body>
</html>
```

---

## ⚠️ Частые ошибки и нюансы

### Ошибка 1: Забыли добавить `viewport`

```html
<!-- ❌ ПЛОХО: неадаптивный Bootstrap -->
<head></head>
<!-- ✅ ХОРОШО: обязательный мета-тег для мобилок -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
### Ошибка 2: Неправильный порядок колонок

```html
<!-- ❌ row не может содержать не-col элементы -->
<div class="row">
    <div>Текст напрямую</div>  <!-- сломает сетку! -->
    <div class="col">Колонка</div>
</div>
<!-- ✅ Всегда только col внутри row -->
<div class="row">
    <div class="col-12">Текст внутри колонки</div>
    <div class="col">Колонка</div>
</div>
```
### Ошибка 3: Конфликт Bootstrap JS и других библиотек

```html
<!-- Bootstrap 5 НЕ требует jQuery, но если jQuery подключается ПОСЛЕ Bootstrap -->
<script src="bootstrap.bundle.min.js"></script>
<script src="jquery.js"></script>  <!-- ❌ перетрёт глобальный $ -->
<!-- ✅ Правильно: сначала jQuery (если нужен), потом Bootstrap -->
<script src="jquery.js"></script>
<script src="bootstrap.bundle.min.js"></script>
```
---

## 🧪 Вопросы для самопроверки (к собеседованию)

### Вопрос 1: Что такое "mobile-first" в Bootstrap?

**Ответ:** Стили для маленьких экранов (xs) — базовые, а медиа-запросы для больших экранов переопределяют их через `min-width`. Сетка по умолчанию строится как `col-*` (для телефонов), а `col-md-*` — только при достижении ширины планшета.

### Вопрос 2: В чём разница между `container` и `container-fluid`?

**Ответ:**

- `container` — фиксированная ширина на каждом брейкпоинте (с отступами по краям)
- `container-fluid` — ширина 100% от родителя (на всю ширину экрана)

### Вопрос 3: Как изменить тему Bootstrap (свои цвета)?

**Ответ:** Через Sass-переменные:

```scss
// Своя тема (нужен компилятор Sass)
$primary: #ff6b6b;
$secondary: #4ecdc4;
$danger: #ff4757;
@import "bootstrap/scss/bootstrap";
```
Или через CSS-переменные (Bootstrap 5):

```css
:root {
    --bs-primary: #ff6b6b;
    --bs-primary-rgb: 255, 107, 107;
}
```
### Вопрос 4: Зачем Bootstrap 5 удалил jQuery?

**Ответ:**

- jQuery стал избыточным (современный нативный JS покрывает 90% возможностей)
- Уменьшение размера (~30KB против ~80KB jQuery)
- Скорость выполнения (нативный JS быстрее)
- Современные фреймворки (React, Vue, Angular) не зависят от jQuery

### Вопрос 5: Как в Bootstrap 5 открыть модалку через JS?

```javascript
// Нативный JS (без jQuery!)
const myModal = new bootstrap.Modal(document.getElementById('myModal'));
myModal.show();
// Закрыть
myModal.hide();
// Или через data-атрибуты
<button data-bs-toggle="modal" data-bs-target="#myModal">Open</button>
```
---

## 📚 Когда стоит использовать Bootstrap (и когда нет)

### ✅ Хорошо подходит для:

- Админ-панели (быстро и функционально)
- Прототипы и MVP (минимально работоспособный продукт)
- Внутренние корпоративные приложения (дизайн не важен)
- API документация с Swagger/OpenAPI (интегрирован)
- Когда нет дизайнера в команде

### ❌ Не очень подходит для:

- Уникального кастомного дизайна (всё равно переписывать 80%)
- Сайтов с экстремальной производительностью (лишний CSS/JS)
- Очень маленьких проектов (даже `col-12` — оверхед)
- Когда команда уже использует другой фреймворк

---

## 🔗 Связанные заметки

- [[Tailwind CSS vs Bootstrap]]
- [[Thymeleaf + Bootstrap интеграция]]
- [[Адаптивная вёрстка (Responsive Design)]]
- [[CSS Grid vs Flexbox (сравнение)]]

[[#^questions|Список вопросов]]
## Вопрос №9. Rest-сервисы. Их преимущества и недостатки ^question9

> [!def] Определение
> **REST (REpresentational State Transfer)** — это архитектурный стиль построения распределённых систем, предложенный Роем Филдингом в 2000 году. REST **не является протоколом или стандартом**, а набором ограничений (constraints), которым должен следовать API.
### REST ≠ HTTP
```mermaid
flowchart LR
    subgraph "Ошибочное мнение"
        A[REST = HTTP + JSON]
    end
    
    subgraph "Правильное понимание"
        B[REST — архитектурный стиль]
        C[HTTP — протокол передачи]
        D[JSON — формат данных]
    end
    
    B --> C
    B --> D
```
> [!important] Важно  
> REST может работать не только поверх HTTP, но и поверх других протоколов (например, CoAP для IoT). Но на практике 99.9% REST API используют HTTP/HTTPS.

---

## 📋 Шесть ограничений REST (Constraints)

Если API не соответствует хотя бы одному из этих ограничений — оно **не является RESTful**.

### 1️⃣ Client-Server (Клиент-сервер)

**Суть:** Разделение интерфейса пользователя и хранения данных.

|Компонент|Ответственность|
|---|---|
|**Клиент**|UI, UX, сбор ввода пользователя|
|**Сервер**|Хранение данных, бизнес-логика, безопасность|

**Плюсы:** Масштабируемость, независимое развитие клиента и сервера.

### 2️⃣ Stateless (Отсутствие состояния)

> [!def] Определение  
> Сервер **не хранит** информацию о состоянии клиента между запросами. Каждый запрос содержит **всю необходимую информацию** для его обработки.

**Как хранить состояние в Stateless API?**

- **JWT (JSON Web Token)** — вся информация о пользователе внутри токена
- Клиент сам хранит состояние (в localStorage, sessionStorage)
- Каждый запрос содержит аутентификацию

### 3️⃣ Cacheable (Кешируемость)

**Суть:** Ответы сервера должны явно указывать, можно ли их кешировать.

```http
HTTP/1.1 200 OK
Cache-Control: max-age=3600, public   ← кешировать на 1 час
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
{ "data": "..." }
```

|HTTP заголовок|Значение|
|---|---|
|`Cache-Control: max-age=3600`|Кешировать 1 час|
|`Cache-Control: no-cache`|Не кешировать (всегда проверять)|
|`Cache-Control: private`|Кешировать только для конкретного пользователя|
|`ETag`|Хеш ресурса для проверки изменений|

### 4️⃣ Layered System (Многослойность)

**Суть:** Клиент не должен знать, напрямую ли он общается с сервером приложений или через прокси, балансировщик, кеш, гейтвей.

### 5️⃣ Uniform Interface (Единообразие интерфейса) — САМЫЙ ВАЖНЫЙ

**Четыре подограничения:**

#### 5.1 Идентификация ресурсов через URI

```http
❌ НЕ RESTful (RPC стиль):
GET /getUser?id=123
POST /createUser
POST /deleteUser?id=123
✅ RESTful:
GET    /users/123      ← получение
POST   /users          ← создание
PUT    /users/123      ← полное обновление
PATCH  /users/123      ← частичное обновление
DELETE /users/123      ← удаление
```
#### 5.2 Представление ресурсов (JSON, XML, HTML)

```http
GET /users/123
Accept: application/json   ← клиент просит JSON
HTTP/1.1 200 OK
Content-Type: application/json
{
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
}
```
#### 5.3 Self-descriptive messages (самодостаточные сообщения)

Каждый HTTP запрос/ответ содержит всю информацию для его понимания:

```http
GET /users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGc...
Accept: application/json
```
#### 5.4 HATEOAS (Hypermedia As The Engine Of Application State)

> [!def] Определение  
> Сервер **отдаёт ссылки** на возможные действия, которые клиент может выполнить дальше. Клиент не должен "зашивать" URL в коде.

```json
// ❌ Без HATEOAS (клиент должен знать URL /users/123/orders)
GET /users/123
{
    "id": 123,
    "name": "John"
}
// ✅ С HATEOAS
GET /users/123
{
    "id": 123,
    "name": "John",
    "_links": {
        "self": { "href": "/users/123" },
        "orders": { "href": "/users/123/orders" },
        "edit": { "href": "/users/123", "method": "PUT" },
        "delete": { "href": "/users/123", "method": "DELETE" }
    }
}
```

> [!warning] На практике  
> HATEOAS редко реализуют полностью из-за сложности. Но знание о нём — ключевое на собеседовании.

### 6️⃣ Code-on-Demand (опционально)

**Суть:** Сервер может временно расширить функциональность клиента, отправив ему код (например, JavaScript).

```http
GET /script.js
Content-Type: text/javascript
alert("Hello from server!");
```
---

## 🆚 REST vs SOAP vs GraphQL vs gRPC

|Характеристика|REST|SOAP|GraphQL|gRPC|
|---|---|---|---|---|
|**Протокол**|HTTP|HTTP, SMTP, TCP|HTTP|HTTP/2|
|**Формат**|JSON, XML, HTML|XML (строгий)|JSON|Protocol Buffers|
|**Стандарт**|Архитектурный стиль|Официальный стандарт (W3C)|Язык запросов (Meta)|RPC фреймворк|
|**Типизация**|Слабая|Строгая (XSD)|Строгая (Schema)|Очень строгая (.proto)|
|**Кеширование**|✅ HTTP-native|❌ Нет|❌ Сложно|❌ Нет|
|**Человекочитаемость**|✅ Да|❌ Нет (XML-суп)|✅ Да|❌ Бинарный|
|**Производительность**|Средняя|Низкая (парсинг XML)|Средняя (overfetch проблема)|Высокая|
|**Browser поддержка**|✅ Нативная|❌ Нужен SOAP клиент|✅ Через fetch|❌ Требуется gRPC-web|

```javascript
// REST — получаем переопределённые данные
GET /users/123
→ получаем ВСЕ поля пользователя
// GraphQL — запрашиваем только нужное
POST /graphql
{
    user(id: 123) {
        name
        email
    }
}
→ получаем ТОЛЬКО name и email
```
---

## ✅ Преимущества REST API

### 1. Простота и понятность

```http
DELETE /users/123  ← интуитивно понятно, что делает
```
### 2. Использование стандартных HTTP возможностей

- Методы (GET, POST, PUT, DELETE, PATCH)
- Коды статуса (200, 201, 400, 401, 403, 404, 500)
- Заголовки (Cache-Control, ETag, Content-Type)
- Аутентификация (Basic, Bearer)

### 3. Stateless — масштабируемость

### 4. Кешируемость — производительность

```http
GET /products/popular
Cache-Control: max-age=3600  ← кешируем на 1 час
Повторный запрос в течение часа → 
Браузер/прокси отдаст из кеша (200 from disk cache)
```
### 5. Независимость клиента от сервера

- Можно менять внутреннюю реализацию сервера
- Клиенты не ломаются при изменении URL (если есть HATEOAS)
- Один API для Web, Mobile, Desktop, IoT

### 6. Широкая поддержка инструментов

- Postman, Insomnia — тестирование
- Swagger/OpenAPI — документация
- Spring MVC, JAX-RS, Express.js — фреймворки
- Все языки программирования

---

## ❌ Недостатки REST API

### 1. Over-fetching (получение лишних данных)

```json
// Клиенту нужно только поле "name", но сервер отдаёт всё
GET /users/123
{
    "id": 123,
    "name": "John",         ← нужно
    "email": "john@...",    ← не нужно
    "password_hash": "...", ← не нужно
    "created_at": "...",    ← не нужно
    "updated_at": "...",    ← не нужно
    "last_login": "...",    ← не нужно
    "is_active": true,      ← не нужно
    // ... ещё 20 полей
}
```
**Решение:** GraphQL или спецификация `fields` параметр:

```http
GET /users/123?fields=name,email
```
### 2. Under-fetching (много запросов)

```http
GET /users/123              ← получили пользователя
GET /users/123/orders       ← потом его заказы
GET /users/123/orders/1/items ← потом товары в заказе
GET /users/123/orders/2/items
GET /users/123/orders/3/items
// N+1 проблема!
```
**Решение:** GraphQL, расширения `?expand=`, `?embed=`

### 3. Отсутствие строгой типизации

```javascript
// Сервер может изменить тип поля с number на string
// Клиент упадёт с ошибкой
{
    "price": "19.99"  // раньше было 19.99 (number)
}
```
**Решение:** OpenAPI + валидация, TypeScript клиенты

### 4. Сложность с версионированием

|Способ|Пример|Плюсы|Минусы|
|---|---|---|---|
|**URL path**|`/v1/users`, `/v2/users`|Простота, видно в браузере|Захламляет URL|
|**Custom header**|`Accept: version=1`|Чистый URL|Сложнее тестировать|
|**Content negotiation**|`Accept: application/vnd.myapi.v1+json`|REST-чистый|Неудобный|

### 5. Нет встроенной поддержки real-time

- Нет WebSocket по умолчанию
- Для чатов, игр, трекинга нужны дополнительные технологии

**Решение:** WebSocket, SSE (Server-Sent Events), gRPC streaming

### 6. Сложность реализации HATEOAS

```java
// Без HATEOAS: просто вернуть JSON
return userService.findById(id);
// С HATEOAS: нужно строить ссылки
return EntityModel.of(user,
    linkTo(methodOn(UserController.class).getUser(id)).withSelfRel(),
    linkTo(methodOn(OrderController.class).getOrders(id)).withRel("orders")
);
```
---

## 📊 REST API vs RPC (RESTful vs RPC стиль)

```http
❌ RPC стиль (Remote Procedure Call)
POST /api/getUser  ← глагол в URL
{ "userId": 123 }
POST /api/activateUser
{ "userId": 123 }
POST /api/blockUser
{ "userId": 123 }
✅ RESTful стиль
GET    /users/123
POST   /users/123/activate
POST   /users/123/block
// Или более REST-чисто:
PATCH  /users/123  { "status": "active" }
PATCH  /users/123  { "status": "blocked" }
```
---

## 🧪 Пример правильного REST API (на Spring Boot)

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserRestController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public ResponseEntity<List<UserDto>> getUsers(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        Page<UserDto> users = userService.findAll(page, size);
        return ResponseEntity.ok()
                .header("X-Total-Count", String.valueOf(users.getTotalElements()))
                .body(users.getContent());
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getUser(@PathVariable Long id) {
        return userService.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UserDto createUser(@Valid @RequestBody CreateUserRequest request) {
        return userService.create(request);
    }
    
    @PutMapping("/{id}")
    public UserDto updateUser(@PathVariable Long id, 
                              @Valid @RequestBody UpdateUserRequest request) {
        return userService.update(id, request);
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```
### HTTP коды статуса (важно для собеседования)

|Код|Значение|Когда использовать|
|---|---|---|
|200|OK|GET, PUT, PATCH успешно|
|201|Created|POST создал ресурс|
|204|No Content|DELETE успешно (нет тела)|
|400|Bad Request|Невалидные данные|
|401|Unauthorized|Нет аутентификации|
|403|Forbidden|Есть аутентификация, но нет прав|
|404|Not Found|Ресурс не существует|
|409|Conflict|Конфликт версий (optimistic lock)|
|422|Unprocessable Entity|Валидация провалилась|
|500|Internal Server Error|Ошибка на сервере|

---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: Что такое идемпотентность в REST?

**Ответ:** Метод идемпотентен, если повторный вызов с теми же параметрами даёт тот же результат и не изменяет состояние системы.

|Метод|Идемпотентный?|Почему|
|---|---|---|
|GET|✅ Да|Просто читает|
|PUT|✅ Да|Установка значения не зависит от количества вызовов|
|DELETE|✅ Да|Удаление уже удалённого ресурса не меняет состояние|
|POST|❌ Нет|Каждый вызов создаёт новый ресурс|
|PATCH|⚠️ Зависит от реализации|Если patch устанавливает значение — да, если увеличивает счётчик — нет|

### Вопрос 2: PUT vs PATCH — в чём разница?

```http
// PUT: полное замещение ресурса
PUT /users/123
{
    "name": "John",
    "email": "john@example.com",
    "age": 30
}
// Если в запросе нет поля "phone" — оно будет удалено!
// PATCH: частичное обновление
PATCH /users/123
{
    "age": 31
}
// Обновит только age, остальные поля останутся
```
### Вопрос 3: Как реализовать поиск и фильтрацию в REST?

```http
GET /products?category=electronics&minPrice=100&maxPrice=500&sort=price,desc&page=2&size=20
```
### Вопрос 4: Как обработать ошибки в REST API?

```json
{
    "timestamp": "2024-01-15T10:30:00Z",
    "status": 400,
    "error": "Bad Request",
    "message": "Validation failed",
    "path": "/api/users",
    "errors": [
        {
            "field": "email",
            "message": "must be a valid email"
        },
        {
            "field": "age",
            "message": "must be at least 18"
        }
    ]
}
```
### Вопрос 5: Можно ли в REST API использовать параметры в теле GET запроса?

**Ответ:** Технически можно, но HTTP спецификация не рекомендует. GET должен получать данные через URL и заголовки. Для сложных запросов используйте POST.

---

## 🏆 Best Practices

1. **Используйте существительные в URL** — `/users`, `/products`, `/orders`
2. **Правильные HTTP методы** — GET для чтения, POST для создания, PUT/PATCH для обновления, DELETE для удаления
3. **Правильные коды статуса** — 200, 201, 400, 404, 500
4. **Версионируйте API** — `/v1/users`, `/v2/users`
5. **Используйте пагинацию** — `?page=2&size=20`
6. **Документируйте через OpenAPI** (Swagger)
7. **Всегда HTTPS** в production
8. **Rate limiting** — защита от DDoS и злоупотреблений
9. **Пишите понятные сообщения ошибок**
10. **Не храните состояние на сервере** (Stateless)

---

## 🔗 Связанные заметки

- [[HTTP методы и коды статуса]]
- [[REST vs GraphQL vs gRPC подробно]]
- [[OpenAPI (Swagger) документация]]
- [[Spring Boot REST API best practices]]

[[#^questions|Список вопросов]]
## Вопрос №10. Форматы данных использующиеся в REST-сервисах ^question10

## 🎯 Что такое формат данных в REST?

> [!def] Определение
> **Формат данных** — это способ **сериализации/десериализации** (преобразования) объектов в последовательность байтов для передачи по сети и обратно.

---

## 📋 Сравнительная таблица всех форматов

|Формат|Человеко-читаемый|Размер|Скорость парсинга|Схема/Tипизация|Использование|
|---|---|---|---|---|---|
|**JSON**|✅ Отличный|Средний|Средняя|❌ Опционально|**90% REST API**|
|**XML**|⚠️ Перенасыщен|Большой|Медленная|✅ XSD|SOAP, legacy|
|**YAML**|✅ Отличный|Меньше JSON|Средняя|❌ Нет|Конфиги, OpenAPI|
|**Protobuf**|❌ Бинарный|**Очень маленький**|**Высокая**|✅ `.proto`|Microservices, gRPC|
|**MessagePack**|❌ Бинарный|Маленький|Высокая|❌ Нет|Альтернатива JSON|
|**BSON**|❌ Бинарный|Средний|Средняя|❌ Нет|MongoDB|
|**CBOR**|❌ Бинарный|Маленький|Высокая|❌ Нет|IoT, COSE (JOSE)|
|**CSV**|✅ Хороший|Маленький|Высокая|❌ Нет|Экспорт данных|
|**HTML**|✅ Отличный|Средний|Средняя|❌ Нет|HATEOAS, браузеры|

---

## 1️⃣ JSON (JavaScript Object Notation) — Абсолютный лидер

> [!def] Определение  
> **JSON** — текстовый формат обмена данными, основанный на синтаксисе JavaScript объектов. Самый популярный формат для REST API.

### Структура JSON

```json
{
    "string": "Hello",
    "number": 42,
    "float": 3.14,
    "boolean": true,
    "null": null,
    "array": [1, 2, 3],
    "object": {
        "nested": "value"
    },
    "arrayOfObjects": [
        {"id": 1, "name": "Alice"},
        {"id": 2, "name": "Bob"}
    ]
}
```
### Типы данных JSON

|Тип|Пример в JSON|В Java|В JavaScript|
|---|---|---|---|
|String|`"hello"`|`String`|`string`|
|Number|`42`, `3.14`|`int`, `long`, `double`, `BigDecimal`|`number`|
|Boolean|`true`, `false`|`boolean`|`boolean`|
|Null|`null`|`null`|`null`|
|Array|`[1, 2, 3]`|`List`, `array`|`Array`|
|Object|`{"key": "value"}`|`Map`, `POJO`|`Object`|

### Валидный vs Невалидный JSON

```json
// ✅ Валидный JSON
{
    "name": "John",
    "age": 30,
    "isActive": true
}
// ❌ Невалидный JSON
{
    name: "John",        // ← ключи должны быть в кавычках
    'age': 30,           // ← только двойные кавычки
    isActive: true,      // ← ключ без кавычек
    trailingComma: 123,  // ← висящая запятая
}
// ❌ В JSON нет комментариев!
// { "name": "John" }  // это комментарий
```
### Сериализация/Десериализация в Java (Jackson)

```java
// POJO класс
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Long id;
    private String name;
    private String email;
    private LocalDate birthDate;
    private List<String> roles;
}
// Сериализация (Object → JSON)
User user = new User(1L, "John", "john@example.com", 
                     LocalDate.of(1990, 1, 1), List.of("ADMIN", "USER"));
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(user);
System.out.println(json);
// {"id":1,"name":"John","email":"john@example.com","birthDate":"1990-01-01","roles":["ADMIN","USER"]}
// Десериализация (JSON → Object)
User deserialized = mapper.readValue(json, User.class);
```
### Аннотации Jackson для контроля сериализации

```java
public class Product {
    private Long id;
    
    @JsonProperty("product_name")  // ← переименовать поле
    private String name;
    
    @JsonIgnore  // ← исключить из JSON
    private String internalCode;
    
    @JsonFormat(pattern = "dd.MM.yyyy HH:mm:ss")
    private LocalDateTime createdAt;
    
    @JsonInclude(JsonInclude.Include.NON_NULL)  // ← не включать null
    private String description;
    
    @JsonUnwrapped  // ← "поднять" поля вложенного объекта
    private Price price;
}
// Результат:
{
    "id": 1,
    "product_name": "Laptop",
    "createdAt": "15.01.2024 10:30:00",
    "currency": "USD",
    "amount": 999.99
}
```
### ✅ Плюсы JSON

- Читаемость для человека (легко отлаживать)
- Простой синтаксис
- Поддержка всеми языками программирования
- Меньше весит чем XML (~30-50% экономии)
- Нативная поддержка в JavaScript

### ❌ Минусы JSON

- Нет встроенной схемы/валидации (нужен JSON Schema)
- Нет комментариев (усложняет документирование)
- Не поддерживает двоичные данные (нужен Base64)
- Может быть многословным

> [!tip] Работа с JSON в браузере
> ```javascript
> // Парсинг JSON → объект
> const obj = JSON.parse('{"name":"John","age":30}');
> // Сериализация объект → JSON
> const json = JSON.stringify({name: "John", age: 30});
> ```

---

## 2️⃣ XML (eXtensible Markup Language) — Старый стандарт

> [!def] Определение  
> **XML** — расширяемый язык разметки, использующий теги для описания данных. До эпохи JSON был основным форматом (SOAP, RSS, SVG, Office документы).

### Пример XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user id="1">
    <name>John Doe</name>
    <email>john@example.com</email>
    <age>30</age>
    <roles>
        <role>ADMIN</role>
        <role>USER</role>
    </roles>
    <address>
        <city>New York</city>
        <street>5th Avenue</street>
        <zip>10001</zip>
    </address>
</user>
```
### XML vs JSON сравнение

```json
// JSON (152 байта)
{
    "user": {
        "id": 1,
        "name": "John",
        "roles": ["ADMIN", "USER"],
        "address": {
            "city": "NY",
            "zip": "10001"
        }
    }
}
```

```xml
<!-- XML (261 байт, на 70% больше!) -->
<user>
    <id>1</id>
    <name>John</name>
    <roles>
        <role>ADMIN</role>
        <role>USER</role>
    </roles>
    <address>
        <city>NY</city>
        <zip>10001</zip>
    </address>
</user>
```
### Работа с XML в Java (JAXB)

```java
@XmlRootElement
@XmlAccessorType(XmlAccessType.FIELD)
public class User {
    @XmlAttribute  // ← станет атрибутом тега
    private Long id;
    
    @XmlElement    // ← станет вложенным тегом
    private String name;
    
    @XmlElementWrapper(name = "roles")      // ← обёртка для коллекции
    @XmlElement(name = "role")
    private List<String> roles;
}
// Сериализация
JAXBContext context = JAXBContext.newInstance(User.class);
Marshaller marshaller = context.createMarshaller();
marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
marshaller.marshal(user, System.out);
```
### ✅ Плюсы XML

- Строгая валидация через XSD (XML Schema)
- Поддержка комментариев `<!-- comment -->`
- XPath для навигации по документу
- XSLT для трансформации в HTML/PDF
- Namespaces для избежания конфликтов имён
- Поддержка сложных типов (даты, time zones, etc.)

### ❌ Минусы XML

- **Очень многословный** (в 2-3 раза больше JSON)
- Медленный парсинг (особенно DOM)
- Сложный синтаксис (теги, атрибуты, CDATA)
- Сложность ручного написания

> [!warning] Когда XML ещё используется
> 
> - SOAP веб-сервисы (корпоративные системы)
>     
> - RSS/Atom ленты новостей
>     
> - Конфигурационные файлы (Spring XML, Maven, Log4j)
>     
> - Android layouts
>     
> - SVG графики
>     
> - Microsoft Office документы (docx, xlsx внутри)
>     

---

## 3️⃣ YAML (YAML Ain't Markup Language) — Для конфигураций

> [!def] Определение  
> **YAML** — формат сериализации данных, ориентированный на читаемость человеком. Часто используется в конфигурационных файлах.

### Пример YAML

```yaml
# Это комментарий (в YAML можно!)
user:
  id: 1
  name: John Doe
  email: john@example.com
  age: 30
  active: true
  
  roles:
    - ADMIN
    - USER
  
  address:
    city: New York
    street: 5th Avenue
    zip: 10001
  
  # Многострочная строка
  description: |
    This is a multi-line
    string with line breaks preserved.
  
  # Многострочная строка без переносов
  bio: >
    This is a multi-line
    string that will be
    folded into a single line.
```
### YAML vs JSON сравнение

```json
// JSON — требуется кавычки и скобки
{
    "server": {
        "port": 8080,
        "host": "localhost",
        "cors": {
            "allowedOrigins": ["http://localhost:3000", "http://example.com"]
        }
    }
}
```

```yaml
# YAML — минималистично
server:
  port: 8080
  host: localhost
  cors:
    allowedOrigins:
      - http://localhost:3000
      - http://example.com
```
### Работа с YAML в Java (SnakeYAML)

```xml
<dependency>
    <groupId>org.yaml</groupId>
    <artifactId>snakeyaml</artifactId>
    <version>2.0</version>
</dependency>
```

```java

// Загрузка YAML → Map
Yaml yaml = new Yaml();
InputStream input = new FileInputStream("config.yaml");
Map<String, Object> data = yaml.load(input);
// YAML → POJO
Yaml yaml = new Yaml(new Constructor(ServerConfig.class));
ServerConfig config = yaml.load(input);
```
### Где используется YAML

|Область|Пример|
|---|---|
|**Docker Compose**|`docker-compose.yml`|
|**Kubernetes**|`deployment.yaml`, `service.yaml`|
|**CI/CD**|GitHub Actions (`.github/workflows/*.yml`), GitLab CI|
|**Spring Boot**|`application.yml` (альтернатива `application.properties`)|
|**OpenAPI/Swagger**|`openapi.yaml`|
|**Ansible**|Плейбуки|

> [!tip] Spring Boot с YAML
> ```yaml
> # application.yml
> server:
>   port: 9090
>   servlet:
>     context-path: /api
> spring:
>   datasource:
>     url: jdbc:postgresql://localhost:5432/mydb
>     username: ${DB_USER:postgres}
>     password: ${DB_PASSWORD:secret}
>   
>   jpa:
>     hibernate:
>       ddl-auto: validate
>     show-sql: true
> app:
>   cors:
>     allowed-origins:
>       - http://localhost:3000
>       - https://myapp.com
> ```

---

## 4️⃣ Protocol Buffers (Protobuf) — Для высокопроизводительных систем

> [!def] Определение  
> **Protocol Buffers (Protobuf)** — бинарный формат сериализации от Google. Используется в gRPC, микросервисах, высоконагруженных системах.

### Определение схемы (.proto файл)

```protobuf
syntax = "proto3";
package com.example.api;
option java_package = "com.example.api";
option java_multiple_files = true;
message User {
    int64 id = 1;           // =1 — номер поля (тег) для бинарной сериализации
    string name = 2;
    string email = 3;
    int32 age = 4;
    bool is_active = 5;
    repeated string roles = 6;  // repeated = массив
    
    Address address = 7;
    
    enum Status {
        UNKNOWN = 0;
        ACTIVE = 1;
        INACTIVE = 2;
        BANNED = 3;
    }
    
    Status status = 8;
}
message Address {
    string city = 1;
    string street = 2;
    string zip = 3;
}
```
### Сравнение размера данных (User с 5 полями)

|Формат|Размер|Пример|
|---|---|---|
|**JSON**|~120 байт|`{"id":1,"name":"John","email":"j@e.com","age":30,"active":true}`|
|**XML**|~200 байт|`<user><id>1</id><name>John</name>...`|
|**Protobuf**|**~35 байт**|(бинарный, нечитаемый)|

### Использование в Java

```xml
<!-- Maven плагин для генерации Java классов из .proto -->
<dependency>
    <groupId>com.google.protobuf</groupId>
    <artifactId>protobuf-java</artifactId>
    <version>3.25.0</version>
</dependency>
```

```java
// Сгенерированный класс UserOuterClass.User
UserProto.User user = UserProto.User.newBuilder()
    .setId(1L)
    .setName("John Doe")
    .setEmail("john@example.com")
    .setAge(30)
    .setIsActive(true)
    .addRoles("ADMIN")
    .addRoles("USER")
    .setAddress(AddressProto.Address.newBuilder()
        .setCity("New York")
        .build())
    .build();
// Сериализация в байты
byte[] data = user.toByteArray();  // ~35 байт
// Десериализация из байтов
UserProto.User deserialized = UserProto.User.parseFrom(data);
```
### ✅ Плюсы Protobuf

- **Очень маленький размер** (в 3-4 раза меньше JSON)
- **Очень быстрая сериализация/десериализация**
- **Строгая типизация** (схема обязательна)
- **Обратная совместимость** (можно добавлять поля с новыми номерами)
- **Автоматическая генерация кода** для 10+ языков
- **Поддержка RPC** (gRPC)

### ❌ Минусы Protobuf

- **Нечитаемый для человека** (нужны специальные инструменты)
- **Требует компиляции .proto файлов**
- **Сложный отладки** (нельзя просто посмотреть в curl)
- **Избыточен для простых API**

> [!warning] Когда использовать Protobuf  
> ✅ Микросервисная архитектура с высоким трафиком  
> ✅ Mobile-приложения (экономия трафика и батареи)  
> ✅ gRPC сервисы  
> ✅ Стриминг больших объёмов данных
> 
> ❌ Публичные API (лучше JSON)  
> ❌ Быстрое прототипирование  
> ❌ Отладка через браузер

---

## 5️⃣ MessagePack — Бинарный JSON

> [!def] Определение  
> **MessagePack** — бинарный формат, сохраняющий структуру JSON, но с более компактным представлением.

```json
// JSON (46 байт)
{"compact":true,"schema":0}
// MessagePack (16 байт, бинарный)
82 A7 compact C3 A6 schema 00
```
### Java пример (Jackson с MessagePack)

```xml
<dependency>
    <groupId>org.msgpack</groupId>
    <artifactId>msgpack-jackson</artifactId>
    <version>0.9.3</version>
</dependency>
```

```java
ObjectMapper mapper = new ObjectMapper(new MessagePackFactory());
User user = new User(1L, "John", "john@example.com");
// Сериализация
byte[] msgpack = mapper.writeValueAsBytes(user);
// Десериализация
User deserialized = mapper.readValue(msgpack, User.class);
```
---

## 6️⃣ CSV — Для табличных данных

> [!def] Определение  
> **CSV (Comma-Separated Values)** — простой формат для представления табличных данных. Часто используется для экспорта/импорта.

```csv
id,name,email,age,active
1,John Doe,john@example.com,30,true
2,Jane Smith,jane@example.com,25,false
3,Bob Johnson,bob@example.com,35,true
```
### Jackson CSV пример

```xml
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-csv</artifactId>
</dependency>
```

```java
CsvMapper mapper = new CsvMapper();
CsvSchema schema = mapper.schemaFor(User.class).withHeader();
// Сериализация List<User> → CSV
String csv = mapper.writer(schema).writeValueAsString(users);
// Десериализация CSV → List<User>
MappingIterator<User> it = mapper.readerFor(User.class).with(schema).readValues(csv);
List<User> result = it.readAll();
```
---

## 🔄 Content Negotiation (Как сервер выбирает формат)

> [!def] Определение  
> **Content Negotiation** — механизм HTTP, позволяющий клиенту и серверу договориться о формате данных.

### Как клиент указывает желаемый формат

```http
GET /api/users/123 HTTP/1.1
Host: api.example.com
Accept: application/json      ← хочу JSON
GET /api/users/123 HTTP/1.1
Accept: application/xml       ← хочу XML
GET /api/users/123 HTTP/1.1
Accept: application/x-yaml    ← хочу YAML
GET /api/users/123 HTTP/1.1
Accept: application/x-protobuf ← хочу Protobuf
GET /api/users/123 HTTP/1.1
Accept: application/json, application/xml;q=0.8  ← JSON приоритет, XML если нет
```
### Как сервер отвечает

```http
HTTP/1.1 200 OK
Content-Type: application/json   ← сервер отдал JSON
Vary: Accept                      ← важно для кеширования
{ "id": 123, "name": "John" }
```
### Spring Boot реализация

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    // Автоматическая контент-неготциация (по Accept заголовку)
    @GetMapping(value = "/{id}", 
                produces = {MediaType.APPLICATION_JSON_VALUE, 
                           MediaType.APPLICATION_XML_VALUE,
                           "application/x-yaml"})
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // Ручное определение формата через параметр запроса
    @GetMapping(value = "/{id}", params = "format=json")
    public User getUserAsJson(@PathVariable Long id) { ... }
    
    @GetMapping(value = "/{id}", params = "format=xml") 
    public User getUserAsXml(@PathVariable Long id) { ... }
}
```
### Настройка Content Negotiation в Spring Boot

```yaml
# application.yml
spring:
  mvc:
    contentnegotiation:
      favor-parameter: true
      parameter-name: format
      favor-path-extension: false
      media-types:
        json: application/json
        xml: application/xml
        yaml: application/x-yaml
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .defaultContentType(MediaType.APPLICATION_JSON)
            .parameterName("format")
            .favorParameter(true)
            .mediaType("json", MediaType.APPLICATION_JSON)
            .mediaType("xml", MediaType.APPLICATION_XML)
            .mediaType("yaml", new MediaType("application", "x-yaml"));
    }
}
```
---

## 🎯 Какой формат выбрать?

### Рекомендации

|Сценарий|Формат|Почему|
|---|---|---|
|**REST API (99% случаев)**|JSON|Простота, читаемость, экосистема|
|**Конфигурационные файлы**|YAML|Читаемость, поддержка комментариев|
|**SOAP / Корпоративная интеграция**|XML|Стандартизация, XSD валидация|
|**Высоконагруженные микросервисы**|Protobuf|Производительность, размер|
|**Mobile API**|Protobuf или JSON|Экономия трафика|
|**Экспорт в Excel**|CSV|Простота, совместимость|
|**HATEOAS / Браузерный API**|HTML + JSON|Навигация, человеко-читаемость|

---

## 🔗 Связанные заметки

- [[REST-сервисы. Преимущества и недостатки]]
- [[Jackson аннотации (полный гайд)]]
- [[gRPC и Protocol Buffers]]
- [[Spring Boot Content Negotiation]]

[[#^questions|Список вопросов]]
## Вопрос №11. Что такое responseBody, requestBody, ResponseEntity ^question11

## 🎯 Общая картина

Три механизма Spring MVC, отвечающих за **преобразование** (сериализацию/десериализацию) между Java-объектами и HTTP-запросами/ответами.
```mermaid
flowchart LR
    subgraph "Клиент → Сервер"
        A[JSON/XML request] -->|@RequestBody| B[Java Object]
    end
    
    subgraph "Сервер → Клиент"
        C[Java Object] -->|@ResponseBody| D[JSON/XML response]
        C -->|ResponseEntity| E[JSON/XML + HTTP статус + заголовки]
    end
```

| Компонент            | Направление                   | Что делает                                    |
| -------------------- | ----------------------------- | --------------------------------------------- |
| **`@RequestBody`**   | Входящие данные               | Десериализует тело HTTP запроса → Java объект |
| **`@ResponseBody`**  | Исходящие данные              | Сериализует Java объект → тело HTTP ответа    |
| **`ResponseEntity`** | Исходящие данные + метаданные | Java объект + HTTP статус + заголовки         |

> [!important] Ключевое понимание  
> Все три используют **`HttpMessageConverter`** — механизм Spring для преобразования между форматами (JSON ← Jackson, XML ← JAXB, и т.д.).

---

## 1️⃣ @RequestBody — Получение данных от клиента

> [!def] Определение  
> Аннотация, которая **привязывает тело HTTP запроса** к параметру метода контроллера. Spring автоматически десериализует JSON/XML в Java объект.

### Простой пример

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    // Клиент отправляет JSON:
    // POST /api/users
    // {
    //     "name": "John Doe",
    //     "email": "john@example.com",
    //     "age": 30
    // }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        // user уже заполнен из JSON!
        System.out.println(user.getName());  // "John Doe"
        return userService.save(user);
    }
}
```
### Что происходит под капотом

### Более сложные примеры

```java
@RestController
public class ComplexController {
    
    // 1. С несколькими параметрами
    @PostMapping("/orders")
    public Order createOrder(
            @RequestBody Order order,
            @RequestParam Long userId,           // из URL?userId=123
            @RequestHeader String token) {       // из заголовка
        order.setUserId(userId);
        return orderService.create(order, token);
    }
    
    // 2. Со списком объектов
    @PostMapping("/batch")
    public List<User> createUsers(@RequestBody List<User> users) {
        return userService.saveAll(users);
    }
    
    // 3. С вложенными объектами
    @PostMapping("/products")
    public Product createProduct(@RequestBody Product product) {
        // product уже содержит category и supplier
        return productService.save(product);
    }
}
// Вложенная структура
public class Product {
    private String name;
    private Category category;     // ← вложенный объект
    private Supplier supplier;     // ← вложенный объект
}
```
### JSON → Java маппинг

```json
// Запрос клиента
{
    "id": null,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "address": {
        "city": "New York",
        "street": "5th Ave",
        "zip": "10001"
    },
    "tags": ["premium", "vip"]
}
```

```java
// Java объект после @RequestBody
public class User {
    private Long id;                    // null
    private String firstName;           // "John"
    private String lastName;            // "Doe"
    private String email;               // "john@example.com"
    private Address address;            // заполнен
    private List<String> tags;          // ["premium", "vip"]
}
```
### Валидация с @RequestBody

```java
@PostMapping("/users")
public User createUser(@Valid @RequestBody User user) {
    // Если User не прошел валидацию — автоматически 400 Bad Request
    return userService.save(user);
}
// User с валидационными аннотациями
public class User {
    @NotNull(message = "Name is required")
    @Size(min = 2, max = 50)
    private String name;
    
    @Email
    @NotBlank
    private String email;
    
    @Min(18)
    @Max(120)
    private Integer age;
}
```

> [!warning] Ограничения @RequestBody
> 
> - Только **один** `@RequestBody` на метод (тело запроса одно)
>     
> - Требует `@PostMapping`, `@PutMapping`, `@PatchMapping` (GET не должен иметь тела)
>     
> - Если тело пустое или невалидный JSON → `HttpMessageNotReadableException`
>     

---

## 2️⃣ @ResponseBody — Отправка данных клиенту

> [!def] Определение  
> Аннотация, указывающая Spring, что **возвращаемое значение метода** должно быть сериализовано **напрямую в тело HTTP ответа** (а не интерпретировано как имя View для рендеринга JSP/Thymeleaf).

### Явное использование

```java
@Controller  // ← обычный @Controller (не @RestController)
public class UserController {
    
    @GetMapping("/user")
    @ResponseBody  // ← БЕЗ этого Spring искал бы user.jsp
    public User getUser() {
        return new User(1L, "John");
    }
}
```
### @RestController = @Controller + @ResponseBody

```java
// Это:
@RestController
public class MyController {
    @GetMapping("/data")
    public MyObject getData() { ... }
}
// Эквивалентно этому:
@Controller
@ResponseBody  // ← на уровне класса
public class MyController {
    @GetMapping("/data")
    public MyObject getData() { ... }
}
```
> [!tip] Best Practice  
> Все REST контроллеры аннотируйте `@RestController`. `@ResponseBody` на каждый метод не нужен.

### Примеры возвращаемых типов

```java
@RestController
public class DataController {
    
    // 1. Простой объект → JSON
    @GetMapping("/user")
    public User getUser() {
        return new User(1L, "John");
    }
    // Response: {"id":1,"name":"John"}
    
    // 2. Коллекция → JSON array
    @GetMapping("/users")
    public List<User> getUsers() {
        return List.of(new User(1L, "John"), new User(2L, "Jane"));
    }
    // Response: [{"id":1,"name":"John"},{"id":2,"name":"Jane"}]
    
    // 3. String → обычный текст
    @GetMapping("/hello")
    public String sayHello() {
        return "Hello World";
    }
    // Response: Hello World (Content-Type: text/plain)
    
    // 4. Примитив → текст
    @GetMapping("/count")
    public int getCount() {
        return 42;
    }
    // Response: 42
    
    // 5. byte[] → бинарные данные
    @GetMapping("/image")
    public byte[] getImage() {
        return imageService.loadBytes();
    }
    // Response: image/png (если правильно установлен Content-Type)
    
    // 6. void → пустое тело
    @PostMapping("/process")
    public void process(@RequestBody Data data) {
        service.process(data);
    }
    // Response: пустое тело, HTTP 200
}
```
### Настройка Content-Type через produces

```java
@RestController
public class FormatController {
    
    // Только JSON
    @GetMapping(value = "/user", produces = MediaType.APPLICATION_JSON_VALUE)
    public User getUserJson() { ... }
    
    // Только XML
    @GetMapping(value = "/user", produces = MediaType.APPLICATION_XML_VALUE)
    public User getUserXml() { ... }
    
    // Любой из перечисленных (клиент выбирает через Accept)
    @GetMapping(value = "/user", 
                produces = {MediaType.APPLICATION_JSON_VALUE, 
                           MediaType.APPLICATION_XML_VALUE})
    public User getUser() { ... }
}
```
---

## 3️⃣ ResponseEntity — Полный контроль над ответом

> [!def] Определение  
> `ResponseEntity<T>` — обёртка над телом ответа, которая позволяет контролировать **HTTP статус**, **заголовки** и **тело** ответа.

### Структура ResponseEntity

```java
public class ResponseEntity<T> {
    private final HttpStatusCode statusCode;  // HTTP статус (200, 404, 500...)
    private final HttpHeaders headers;         // Заголовки
    private final T body;                      // Тело (объект)
}
```
### Базовое использование

```java
@RestController
public class UserController {
    
    @GetMapping("/users/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        Optional<User> user = userService.findById(id);
        
        if (user.isPresent()) {
            // 200 OK + тело
            return ResponseEntity.ok(user.get());
        } else {
            // 404 Not Found + пустое тело
            return ResponseEntity.notFound().build();
        }
    }
}
```
### Все способы создания ResponseEntity

```java
// 1. Статические фабричные методы (рекомендуются)
@GetMapping("/user")
public ResponseEntity<User> getUser() {
    User user = userService.findById(1L);
    
    // Успех 200
    return ResponseEntity.ok(user);
    
    // Создано 201
    return ResponseEntity.status(HttpStatus.CREATED).body(user);
    return ResponseEntity.created(URI.create("/users/1")).body(user);
    
    // Нет содержимого 204
    return ResponseEntity.noContent().build();
    
    // Не найдено 404
    return ResponseEntity.notFound().build();
    
    // Плохой запрос 400
    return ResponseEntity.badRequest().build();
    
    // Произвольный статус
    return ResponseEntity.status(HttpStatus.FORBIDDEN).body(errorResponse);
}
// 2. Конструктор (менее читаемый)
return new ResponseEntity<>(user, HttpStatus.OK);
return new ResponseEntity<>(user, headers, HttpStatus.CREATED);
// 3. Builder (цепочки)
return ResponseEntity
    .status(HttpStatus.ACCEPTED)
    .header("Custom-Header", "value")
    .header("X-Rate-Limit", "100")
    .body(user);
```
### Реальные примеры с ResponseEntity

#### Пример 1: CRUD операции

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    
    @GetMapping("/{id}")
    public ResponseEntity<Product> getProduct(@PathVariable Long id) {
        return productService.findById(id)
            .map(ResponseEntity::ok)                    // 200 + product
            .orElse(ResponseEntity.notFound().build()); // 404
    }
    
    @PostMapping
    public ResponseEntity<Product> createProduct(@RequestBody Product product) {
        Product saved = productService.save(product);
        URI location = URI.create("/api/products/" + saved.getId());
        return ResponseEntity
            .created(location)      // 201 + Location заголовок
            .body(saved);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<Product> updateProduct(@PathVariable Long id, 
                                                  @RequestBody Product product) {
        if (!productService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        product.setId(id);
        Product updated = productService.update(product);
        return ResponseEntity.ok(updated);
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteProduct(@PathVariable Long id) {
        if (!productService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        productService.delete(id);
        return ResponseEntity.noContent().build();  // 204 No Content
    }
}
```
#### Пример 2: Кастомные заголовки

```java
@GetMapping("/export")
public ResponseEntity<byte[]> exportUsers() {
    byte[] csvData = userService.exportToCsv();
    
    return ResponseEntity
        .ok()
        .contentType(MediaType.APPLICATION_OCTET_STREAM)
        .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=users.csv")
        .header("X-Generated-At", Instant.now().toString())
        .body(csvData);
}
```
#### Пример 3: Пагинация с мета-информацией

```java
@GetMapping("/users")
public ResponseEntity<List<User>> getUsers(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) {
    
    Page<User> userPage = userService.findAll(PageRequest.of(page, size));
    
    return ResponseEntity
        .ok()
        .header("X-Total-Count", String.valueOf(userPage.getTotalElements()))
        .header("X-Total-Pages", String.valueOf(userPage.getTotalPages()))
        .header("X-Current-Page", String.valueOf(page))
        .header("X-Page-Size", String.valueOf(size))
        .body(userPage.getContent());
}
```
#### Пример 4: Обработка ошибок

```java
@GetMapping("/risky/{id}")
public ResponseEntity<?> riskyOperation(@PathVariable Long id) {
    try {
        User user = userService.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
        return ResponseEntity.ok(user);
        
    } catch (UserNotFoundException e) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            e.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
        
    } catch (ValidationException e) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            "Validation failed: " + e.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.badRequest().body(error);
    }
}
```
#### Пример 5: Кеширование через ETag

```java
@GetMapping("/content/{id}")
public ResponseEntity<Content> getContent(@PathVariable Long id,
                                           @RequestHeader(value = "If-None-Match", required = false) String ifNoneMatch) {
    
    Content content = contentService.findById(id);
    String etag = "\"" + content.getVersion() + "\"";
    
    if (etag.equals(ifNoneMatch)) {
        // Не изменилось с прошлого запроса
        return ResponseEntity.status(HttpStatus.NOT_MODIFIED).build();
    }
    
    return ResponseEntity
        .ok()
        .eTag(etag)
        .cacheControl(CacheControl.maxAge(1, TimeUnit.HOURS))
        .body(content);
}
```
---

## 📊 Сравнительная таблица

|Характеристика|@RequestBody|@ResponseBody|ResponseEntity|
|---|---|---|---|
|**Направление**|Входящие|Исходящие|Исходящие|
|**Тип данных**|Параметр метода|Возвращаемое значение|Обёртка возврата|
|**Контроль статуса**|❌ Нет|❌ Нет (всегда 200)|✅ Да|
|**Контроль заголовков**|❌ Нет|❌ Нет|✅ Да|
|**Возврат пустого тела**|N/A|void → пустое тело|`.noContent().build()`|
|**Возврат 404/400**|Через исключения|Через исключения|Напрямую|
|**Использование**|Всегда явно в параметре|Неявно в @RestController|По желанию|

---

## 🧪 Типичные вопросы на собеседовании

### Вопрос 1: Можно ли использовать @RequestBody с GET запросом?

**Ответ:** Технически можно, но **не рекомендуется** и противоречит HTTP спецификации. GET не должен иметь тела. Используйте `@RequestParam` или `@PathVariable`.

```java
// ❌ ПЛОХО (работает, но неправильно)
@GetMapping("/search")
public List<User> search(@RequestBody SearchCriteria criteria) { ... }
// ✅ ХОРОШО
@GetMapping("/search")
public List<User> search(@RequestParam String name, 
                         @RequestParam Integer age) { ... }
```
### Вопрос 2: Чем отличается @ResponseBody от ResponseEntity?

**Ответ:**

- `@ResponseBody` — аннотация, указывающая на сериализацию возвращаемого значения.
- `ResponseEntity` — объект-обёртка, который **тоже требует `@ResponseBody`** (или `@RestController`).

```java
// Все три варианта работают одинаково:
@GetMapping("/user1")
public User getUser1() { ... }                    // @RestController, статус 200
@GetMapping("/user2")
@ResponseBody
public User getUser2() { ... }                    // Явный @ResponseBody
@GetMapping("/user3")
public ResponseEntity<User> getUser3() {          // ResponseEntity с телом
    return ResponseEntity.ok(user);                // Статус 200
}
```
### Вопрос 3: Как Spring преобразует JSON ↔ Java объект?

**Ответ:** Через `HttpMessageConverter`. По умолчанию используется `MappingJackson2HttpMessageConverter`, который внутри использует библиотеку **Jackson**.

```java
// Цепочка:
@RequestBody User user
    ↓
HttpMessageConverter (читает)
    ↓
ObjectMapper (Jackson)
    ↓
десериализация JSON → User
```
### Вопрос 4: Что будет, если вернуть null из метода с @ResponseBody?

```java
@GetMapping("/user/{id}")
public User getUser(@PathVariable Long id) {
    return null;  // ← что вернется клиенту?
}
```
**Ответ:** Вернётся пустое тело с HTTP статусом 200. Если нужно 404 — используйте `ResponseEntity.notFound().build()`.

### Вопрос 5: Можно ли использовать @RequestBody и @RequestParam вместе?

**Ответ:** Да, они не конфликтуют:

```java
@PostMapping("/orders")
public Order createOrder(
        @RequestBody Order order,      // тело JSON
        @RequestParam Long userId,     // параметр URL ?userId=123
        @RequestHeader String token) { // заголовок
    // всё работает
}
```
---

## 🏆 Best Practices

### 1. Используйте @RestController для REST API

```java
@RestController  // ← вместо @Controller + @ResponseBody везде
public class MyApi { ... }
```
### 2. Используйте ResponseEntity для контроля статусов

```java
// ❌ Плохо — всегда 200, даже если ресурса нет
@GetMapping("/{id}")
public User getUser(@PathVariable Long id) {
    return userService.findById(id).orElse(null);
}
// ✅ Хорошо — правильный статус
@GetMapping("/{id}")
public ResponseEntity<User> getUser(@PathVariable Long id) {
    return userService.findById(id)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity.notFound().build());
}
```
### 3. Валидируйте @RequestBody

```java
@PostMapping
public User create(@Valid @RequestBody User user) { ... }
```
### 4. Не используйте @RequestBody для GET

```java
// ❌ Плохо
@GetMapping("/search")
public List<User> search(@RequestBody SearchCriteria criteria)
// ✅ Хорошо
@GetMapping("/search")
public List<User> search(@RequestParam String name)
```
### 5. Используйте общий тип для ResponseEntity с ошибками

```java
// ❌ Плохо — разные типы тела
public ResponseEntity<?> ...  // может быть User или ErrorResponse
// ✅ Хорошо — одинаковый тип для всех случаев
public ResponseEntity<ApiResponse<User>> ...  // всегда ApiResponse
```
---

## 🔗 Связанные заметки

- [[REST-сервисы. Преимущества и недостатки]]
- [[Jackson аннотации (полный гайд)]]
- [[HttpMessageConverter в Spring]]
- [[Обработка ошибок в Spring (ControllerAdvice)]]

[[#^questions|Список вопросов]]
## Вопрос №12. Что такое AJAX/fetch? ^question12

> [!def] Определение
> **AJAX (Asynchronous JavaScript and XML)** — это подход к построению веб-приложений, при котором браузер может **обмениваться данными с сервером в фоновом режиме**, без перезагрузки страницы.

```mermaid
flowchart LR
    subgraph "Традиционный подход (без AJAX)"
        A1[Пользователь] -->|клик| B1[Запрос к серверу]
        B1 --> C1[Сервер]
        C1 -->|новая HTML-страница| D1[Полная перезагрузка]
        D1 --> A1
    end
    
    subgraph "AJAX подход"
        A2[Пользователь] -->|клик| B2[JavaScript]
        B2 -->|асинхронный запрос| C2[Сервер]
        C2 -->|JSON/XML| D2[JavaScript обновляет часть страницы]
        D2 --> A2
    end
```
### Исторический контекст

|Год|Событие|Значение|
|---|---|---|
|**1998**|Microsoft внедрила `XMLHttpRequest` в IE5|Первая реализация AJAX|
|**2004**|Gmail использует AJAX|Прорыв — почта без перезагрузки|
|**2005**|Google Maps (первые версии)|Карты с плавным скроллом|
|**2005**|Jesse James Garrett придумал термин "AJAX"|Официальное рождение|
|**2015**|Введён Fetch API|Современная замена XMLHttpRequest|

> [!important] AJAX ≠ технология  
> AJAX — это **набор технологий**:
> 
> - **HTML/CSS** — для отображения
>     
> - **DOM** — для динамического обновления страницы
>     
> - **XML/JSON** — для формата данных (сейчас чаще JSON)
>     
> - **XMLHttpRequest или Fetch** — для асинхронных запросов
>     
> - **JavaScript** — для связки всего вместе
>     

---

## 1️⃣ XMLHttpRequest — Классический способ

> [!def] Определение  
> `XMLHttpRequest` (XHR) — встроенный в браузер объект, позволяющий отправлять HTTP запросы из JavaScript **без перезагрузки страницы**.

### Базовый пример

```javascript
// Создание объекта
const xhr = new XMLHttpRequest();
// Настройка запроса (метод, URL, асинхронность)
xhr.open('GET', 'https://api.example.com/users/123', true);
// Обработчик ответа
xhr.onload = function() {
    if (xhr.status === 200) {
        const user = JSON.parse(xhr.responseText);
        console.log('User:', user);
        document.getElementById('user-name').textContent = user.name;
    } else {
        console.error('Error:', xhr.status);
    }
};
// Обработчик ошибок сети
xhr.onerror = function() {
    console.error('Network error');
};
// Отправка запроса
xhr.send();
```
### POST запрос с XMLHttpRequest

```javascript
const xhr = new XMLHttpRequest();
xhr.open('POST', 'https://api.example.com/users', true);
xhr.setRequestHeader('Content-Type', 'application/json');
xhr.setRequestHeader('Authorization', 'Bearer my-token');
xhr.onload = function() {
    if (xhr.status === 201) {
        const newUser = JSON.parse(xhr.responseText);
        console.log('Created:', newUser);
    }
};
const userData = {
    name: 'John Doe',
    email: 'john@example.com',
    age: 30
};
xhr.send(JSON.stringify(userData));
```
### Проблемы XMLHttpRequest

```javascript
// ❌ Громоздкий синтаксис
const xhr = new XMLHttpRequest();
xhr.open('GET', url);
xhr.onload = () => { ... };
xhr.onerror = () => { ... };
xhr.send();
// ❌ Сложная обработка прогресса загрузки
xhr.onprogress = function(event) {
    if (event.lengthComputable) {
        const percent = (event.loaded / event.total) * 100;
        console.log(`Downloaded: ${percent}%`);
    }
};
// ❌ Неудобная работа с разными типами ответов
// response, responseText, responseXML, responseType
```
---

## 2️⃣ Fetch API — Современный стандарт

> [!def] Определение  
> **Fetch API** — современная замена `XMLHttpRequest`, основанная на **Promise**. Предоставляет более чистый и мощный интерфейс для работы с HTTP запросами.

### Базовый GET запрос

```javascript
// Простейший запрос
fetch('https://api.example.com/users/123')
    .then(response => {
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        return response.json();  // парсим JSON
    })
    .then(user => {
        console.log('User:', user);
        document.getElementById('user-name').textContent = user.name;
    })
    .catch(error => {
        console.error('Fetch error:', error);
    });
```
### Сравнение: XMLHttpRequest vs Fetch

```javascript
// ❌ XMLHttpRequest (20+ строк)
function getUserXHR(id) {
    const xhr = new XMLHttpRequest();
    xhr.open('GET', `/api/users/${id}`);
    xhr.onload = () => {
        if (xhr.status === 200) {
            const data = JSON.parse(xhr.responseText);
            console.log(data);
        }
    };
    xhr.onerror = () => console.error('Error');
    xhr.send();
}
// ✅ Fetch (3-5 строк)
async function getUserFetch(id) {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    console.log(user);
}
```
### Полный спектр HTTP методов

```javascript
// GET — получение данных
const getData = async () => {
    const response = await fetch('/api/users');
    const users = await response.json();
    return users;
};
// POST — создание
const createUser = async (user) => {
    const response = await fetch('/api/users', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${token}`
        },
        body: JSON.stringify(user)
    });
    
    if (!response.ok) throw new Error('Creation failed');
    return response.json();
};
// PUT — полное обновление
const updateUser = async (id, user) => {
    const response = await fetch(`/api/users/${id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(user)
    });
    return response.json();
};
// PATCH — частичное обновление
const patchUser = async (id, updates) => {
    const response = await fetch(`/api/users/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updates)
    });
    return response.json();
};
// DELETE — удаление
const deleteUser = async (id) => {
    const response = await fetch(`/api/users/${id}`, {
        method: 'DELETE'
    });
    
    if (response.status === 204) {
        console.log('Deleted successfully');
    }
};
```
### Разбор Response объекта

```javascript
const response = await fetch('/api/users/123');
// Основные свойства и методы
response.ok           // true если статус 200-299
response.status       // 200, 404, 500 и т.д.
response.statusText   // "OK", "Not Found"
response.headers      // объект с заголовками
response.url          // конечный URL (после редиректов)
response.redirected   // true если был редирект
// Методы для чтения тела ответа
await response.json()          // парсит как JSON
await response.text()          // как обычный текст
await response.blob()          // как бинарный объект (изображения)
await response.arrayBuffer()   // как ArrayBuffer
await response.formData()      // как FormData (для форм)
// Пример с изображением
const imageResponse = await fetch('/image.png');
const blob = await imageResponse.blob();
const imageUrl = URL.createObjectURL(blob);
document.getElementById('img').src = imageUrl;
```
### Обработка ошибок

```javascript
// Важно: fetch НЕ выбрасывает ошибку при HTTP 404 или 500!
fetch('/api/users/999')
    .then(response => {
        // response.ok = false, но исключения НЕТ
        console.log(response.status);  // 404
        return response.json();
    })
    .then(data => console.log(data))  // всё равно выполнится!
    .catch(error => {
        // Сюда попадём только при сетевой ошибке
        console.error('Network error:', error);
    });
// Правильная обработка:
async function safeFetch(url, options) {
    try {
        const response = await fetch(url, options);
        
        if (!response.ok) {
            // Создаём свою ошибку с деталями
            const error = new Error(`HTTP ${response.status}: ${response.statusText}`);
            error.status = response.status;
            error.response = response;
            
            // Попробуем получить тело ошибки от сервера
            try {
                error.details = await response.json();
            } catch {
                error.details = await response.text();
            }
            
            throw error;
        }
        
        return await response.json();
        
    } catch (error) {
        if (error.name === 'TypeError') {
            console.error('Network error or CORS issue');
        }
        throw error;
    }
}
// Использование
try {
    const user = await safeFetch('/api/users/999');
} catch (error) {
    if (error.status === 404) {
        console.log('User not found');
    } else if (error.status === 401) {
        console.log('Unauthorized');
    }
}
```
### Кастомные заголовки и настройки

```javascript
const fetchWithConfig = async () => {
    const response = await fetch('/api/data', {
        method: 'GET',
        
        // Заголовки
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${localStorage.getItem('token')}`,
            'Accept-Language': 'ru-RU',
            'X-Request-ID': crypto.randomUUID(),
            'Cache-Control': 'no-cache'
        },
        
        // Режим CORS
        mode: 'cors',           // 'cors', 'no-cors', 'same-origin'
        
        // Кеширование
        cache: 'no-cache',      // 'default', 'no-cache', 'reload', 'force-cache'
        
        // Редиректы
        redirect: 'follow',     // 'follow', 'error', 'manual'
        
        // Учетные данные (cookies)
        credentials: 'include', // 'omit', 'same-origin', 'include'
        
        // Таймаут (через AbortController)
        signal: abortController.signal
    });
};
```
### Отмена запроса (AbortController)

```javascript
// Создаём контроллер
const abortController = new AbortController();
// Запускаем запрос с signal
fetch('/api/long-operation', {
    signal: abortController.signal
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => {
    if (error.name === 'AbortError') {
        console.log('Request was cancelled');
    } else {
        console.error('Error:', error);
    }
});
// Отмена запроса через 3 секунды
setTimeout(() => {
    abortController.abort();
}, 3000);
// Реальный пример: поиск с debounce
let currentController = null;
async function search(query) {
    // Отменяем предыдущий запрос
    if (currentController) {
        currentController.abort();
    }
    
    currentController = new AbortController();
    
    try {
        const response = await fetch(`/api/search?q=${query}`, {
            signal: currentController.signal
        });
        const results = await response.json();
        displayResults(results);
    } catch (error) {
        if (error.name !== 'AbortError') {
            console.error(error);
        }
    }
}
```
---

## 3️⃣ Async/Await — Современный стиль работы с Fetch

```javascript
// Классическая функция с then/catch
function loadUserThen(id) {
    fetch(`/api/users/${id}`)
        .then(response => response.json())
        .then(user => {
            renderUser(user);
        })
        .catch(error => {
            showError(error);
        });
}
// Современная async/await
async function loadUserAsync(id) {
    try {
        const response = await fetch(`/api/users/${id}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        
        const user = await response.json();
        renderUser(user);
        
    } catch (error) {
        showError(error);
    }
}
```
### Параллельные запросы

```javascript
// Последовательные запросы (медленно: 500ms + 500ms = 1000ms)
async function sequential() {
    const user = await fetch('/api/user').then(r => r.json());
    const posts = await fetch(`/api/users/${user.id}/posts`).then(r => r.json());
    return { user, posts };
}
// Параллельные запросы (быстро: max(500ms, 500ms) = 500ms)
async function parallel() {
    const [user, posts] = await Promise.all([
        fetch('/api/user').then(r => r.json()),
        fetch('/api/user/posts').then(r => r.json())
    ]);
    return { user, posts };
}
// Promise.allSettled — не ждёт ошибки в одном из запросов
async function parallelSettled() {
    const results = await Promise.allSettled([
        fetch('/api/user').then(r => r.json()),
        fetch('/api/user/posts').then(r => r.json()),
        fetch('/api/user/friends').then(r => r.json())
    ]);
    
    results.forEach(result => {
        if (result.status === 'fulfilled') {
            console.log('Success:', result.value);
        } else {
            console.log('Error:', result.reason);
        }
    });
}
```
### Пагинация с fetch

```javascript
class PaginatedAPI {
    constructor(baseUrl, pageSize = 20) {
        this.baseUrl = baseUrl;
        this.pageSize = pageSize;
        this.currentPage = 0;
        this.hasMore = true;
    }
    
    async loadNextPage() {
        if (!this.hasMore) return [];
        
        const url = `${this.baseUrl}?page=${this.currentPage}&size=${this.pageSize}`;
        const response = await fetch(url);
        const data = await response.json();
        
        this.hasMore = !data.last;
        this.currentPage++;
        
        return data.content;
    }
    
    async loadAll() {
        const allItems = [];
        while (this.hasMore) {
            const items = await this.loadNextPage();
            allItems.push(...items);
        }
        return allItems;
    }
}
// Использование
const api = new PaginatedAPI('/api/users', 50);
const allUsers = await api.loadAll();
```
---

## 4️⃣ Практические примеры

### Пример 1: Загрузка пользователей с поиском и фильтрацией

```javascript
class UserAPI {
    constructor() {
        this.baseUrl = '/api/users';
    }
    
    async getAll(filters = {}) {
        const params = new URLSearchParams(filters);
        const response = await fetch(`${this.baseUrl}?${params}`);
        
        if (!response.ok) throw new Error('Failed to load users');
        return response.json();
    }
    
    async getById(id) {
        const response = await fetch(`${this.baseUrl}/${id}`);
        if (response.status === 404) return null;
        if (!response.ok) throw new Error('Failed to load user');
        return response.json();
    }
    
    async create(userData) {
        const response = await fetch(this.baseUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(userData)
        });
        
        if (response.status === 409) {
            throw new Error('User already exists');
        }
        if (!response.ok) throw new Error('Failed to create user');
        
        return response.json();
    }
    
    async update(id, updates) {
        const response = await fetch(`${this.baseUrl}/${id}`, {
            method: 'PATCH',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(updates)
        });
        
        if (response.status === 404) throw new Error('User not found');
        if (!response.ok) throw new Error('Failed to update user');
        
        return response.json();
    }
    
    async delete(id) {
        const response = await fetch(`${this.baseUrl}/${id}`, {
            method: 'DELETE'
        });
        
        if (response.status === 404) throw new Error('User not found');
        if (!response.ok) throw new Error('Failed to delete user');
        
        return true;
    }
}
// Использование в компоненте
const userAPI = new UserAPI();
async function loadAndDisplayUsers() {
    try {
        showSpinner();
        const users = await userAPI.getAll({ role: 'admin', active: true });
        renderUserList(users);
    } catch (error) {
        showError(error.message);
    } finally {
        hideSpinner();
    }
}
```
### Пример 2: Загрузка файлов

```javascript
// Загрузка файла на сервер
async function uploadFile(file, onProgress) {
    const formData = new FormData();
    formData.append('file', file);
    
    // Для отслеживания прогресса нужен XMLHttpRequest
    // Fetch пока не поддерживает onProgress
    
    return new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        
        xhr.upload.onprogress = (event) => {
            if (event.lengthComputable && onProgress) {
                const percent = (event.loaded / event.total) * 100;
                onProgress(percent);
            }
        };
        
        xhr.onload = () => {
            if (xhr.status === 200) {
                resolve(JSON.parse(xhr.responseText));
            } else {
                reject(new Error(`Upload failed: ${xhr.status}`));
            }
        };
        
        xhr.onerror = () => reject(new Error('Network error'));
        
        xhr.open('POST', '/api/upload');
        xhr.send(formData);
    });
}
// Скачивание файла
async function downloadFile(url, filename) {
    const response = await fetch(url);
    
    if (!response.ok) throw new Error('Download failed');
    
    const blob = await response.blob();
    const link = document.createElement('a');
    const objectUrl = URL.createObjectURL(blob);
    
    link.href = objectUrl;
    link.download = filename;
    link.click();
    
    URL.revokeObjectURL(objectUrl);
}
```
### Пример 3: Retry логика (повторные запросы)

```javascript
async function fetchWithRetry(url, options = {}, retries = 3, delay = 1000) {
    for (let attempt = 1; attempt <= retries; attempt++) {
        try {
            const response = await fetch(url, options);
            
            if (response.ok) {
                return response;
            }
            
            // Не повторяем при 4xx ошибках (кроме 429 Too Many Requests)
            if (response.status >= 400 && response.status < 500 && response.status !== 429) {
                throw new Error(`Client error: ${response.status}`);
            }
            
        } catch (error) {
            const isLastAttempt = attempt === retries;
            
            if (isLastAttempt) {
                throw error;
            }
            
            console.log(`Attempt ${attempt} failed, retrying in ${delay}ms...`);
            await new Promise(resolve => setTimeout(resolve, delay));
            delay *= 2; // Экспоненциальная задержка
        }
    }
}
// Использование
async function loadImportantData() {
    try {
        const response = await fetchWithRetry('/api/important-data', {}, 5, 1000);
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('All retries failed:', error);
        return null;
    }
}
```
---

## 📊 XMLHttpRequest vs Fetch API сравнение

|Характеристика|XMLHttpRequest|Fetch API|
|---|---|---|
|**Синтаксис**|Громоздкий, событийный|Чистый, Promise-based|
|**Поддержка Promise**|❌ Нет (нужна обёртка)|✅ Да|
|**Async/Await**|❌ Нет|✅ Да|
|**Отслеживание прогресса**|✅ Да (onprogress)|❌ Нет (нужен XHR)|
|**Таймауты**|✅ `xhr.timeout`|❌ через AbortController|
|**Отмена запроса**|✅ `xhr.abort()`|✅ AbortController|
|**Потоковая обработка**|❌ Нет|✅ `response.body` (ReadableStream)|
|**CORS**|Ручная настройка|Проще через `mode: 'cors'`|
|**Обработка ошибок**|Ручная проверка status|Только сетевые ошибки|
|**Размер кода**|Большой|Маленький|
|**Совместимость**|Все браузеры|IE11 не поддерживает|

---

## 🧪 Типичные вопросы на собеседовании

### Вопрос 1: Почему fetch не выбрасывает ошибку при HTTP 404?

**Ответ:** Потому что `fetch` считает ошибкой только **сетевые проблемы** (нет интернета, DNS ошибка, CORS). HTTP статусы 404, 500 и т.д. — это **валидные ответы сервера**, поэтому их нужно проверять через `response.ok`.

```javascript
// Всегда проверяйте!
if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}
```
### Вопрос 2: Как загрузить изображение и отобразить его?

```javascript
async function loadAndDisplayImage(url) {
    const response = await fetch(url);
    const blob = await response.blob();
    const imageUrl = URL.createObjectURL(blob);
    const img = document.createElement('img');
    img.src = imageUrl;
    document.body.appendChild(img);
    
    // Освобождаем память
    img.onload = () => URL.revokeObjectURL(imageUrl);
}
```
### Вопрос 3: Как обработать таймаут для fetch?

```javascript
function fetchWithTimeout(url, options = {}, timeout = 5000) {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeout);
    
    return fetch(url, {
        ...options,
        signal: controller.signal
    })
    .finally(() => clearTimeout(timeoutId));
}
// Использование
try {
    const response = await fetchWithTimeout('/api/slow-endpoint', {}, 3000);
    const data = await response.json();
} catch (error) {
    if (error.name === 'AbortError') {
        console.log('Request timed out');
    }
}
```
### Вопрос 4: Чем отличается JSON.stringify от response.json()?

**Ответ:**

- `JSON.stringify()` — преобразует **JavaScript объект → JSON строку** (для отправки)
- `response.json()` — асинхронно парсит **JSON строку из ответа → JavaScript объект**

```javascript

// Отправка: объект → JSON строка
fetch('/api/users', {
    body: JSON.stringify({ name: 'John' })  // stringify
});
// Получение: JSON строка → объект
const user = await response.json();  // json()
```
---

## 🏆 Best Practices

### 1. Всегда проверяйте `response.ok`

```javascript
const response = await fetch(url);
if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}
```
### 2. Используйте AbortController для отмены запросов

```javascript
const controller = new AbortController();
fetch(url, { signal: controller.signal });
// потом: controller.abort()
```
### 3. Оборачивайте fetch в сервисный слой

```javascript
class ApiService {
    async request(endpoint, options = {}) {
        const response = await fetch(`${this.baseUrl}${endpoint}`, {
            ...options,
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${this.getToken()}`,
                ...options.headers
            }
        });
        
        if (!response.ok) {
            throw new ApiError(response);
        }
        
        return response.json();
    }
    
    get(endpoint) { return this.request(endpoint); }
    post(endpoint, data) { return this.request(endpoint, { method: 'POST', body: JSON.stringify(data) }); }
    put(endpoint, data) { return this.request(endpoint, { method: 'PUT', body: JSON.stringify(data) }); }
    delete(endpoint) { return this.request(endpoint, { method: 'DELETE' }); }
}
```
### 4. Для прогресса загрузки используйте XMLHttpRequest

```javascript
// Прогресс загрузки не поддерживается в fetch
// используйте XHR или библиотеку (axios с onUploadProgress)
```
### 5. Не забывайте про CORS при работе с другими доменами

```javascript
fetch('https://api.external.com/data', {
    mode: 'cors',
    credentials: 'include'  // для cookies
});
```
---

## 🔗 Связанные заметки

- [[REST-сервисы. Преимущества и недостатки]]
- [[ResponseBody, RequestBody, ResponseEntity]]
- [[Promise, async/await в JavaScript]]
- [[CORS в Spring Boot]]

[[#^questions|Список вопросов]]
## Вопрос №13. Чем аннотация RestController отличается от Controller ^question13

## 🎯 Главное отличие в двух словах

> [!important] Ключевое различие
> **`@RestController` = `@Controller` + `@ResponseBody`**
```mermaid
flowchart LR
    subgraph "@Controller"
        A[Метод возвращает<br>имя View] --> B[ViewResolver ищет JSP/Thymeleaf]
        B --> C[Возвращается HTML страница]
    end
    
    subgraph "@RestController"
        D[Метод возвращает<br>Java объект] --> E[HttpMessageConverter]
        E --> F[Возвращается JSON/XML]
    end
```
---

## 1️⃣ @Controller — Для традиционных веб-приложений

> [!def] Определение  
> `@Controller` — базовая аннотация Spring MVC, которая помечает класс как **веб-контроллер**, обрабатывающий HTTP запросы. По умолчанию методы возвращают **имя представления (view)** для рендеринга HTML.

### Как работает @Controller

```java
@Controller
public class UserController {
    
    // Возвращает имя шаблона (view name)
    @GetMapping("/users")
    public String listUsers(Model model) {
        List<User> users = userService.findAll();
        model.addAttribute("users", users);
        return "users/list";  // ← ищет /templates/users/list.html
    }
    
    // Возвращает имя шаблона с редиректом
    @PostMapping("/users")
    public String createUser(@ModelAttribute User user) {
        userService.save(user);
        return "redirect:/users";  // ← редирект на другой URL
    }
    
    // С явным указанием ViewResolver
    @GetMapping("/about")
    public String about() {
        return "pages/about";  // → /templates/pages/about.html
    }
}
```
### Конфигурация ViewResolver (Thymeleaf пример)

```yaml
# application.yml
spring:
  thymeleaf:
    prefix: classpath:/templates/   # папка с шаблонами
    suffix: .html                    # расширение
    cache: false                     # отключить кеш при разработке
```
### Структура традиционного @Controller приложения

```text
src/main/resources/templates/
├── users/
│   ├── list.html
│   ├── details.html
│   └── form.html
├── pages/
│   ├── about.html
│   └── contact.html
└── layout/
    └── main.html
```

```java
@Controller
public class ProductController {
    
    @GetMapping("/products")
    public String products(Model model) {
        model.addAttribute("products", productService.findAll());
        return "products/list";  // → /templates/products/list.html
    }
    
    @GetMapping("/products/{id}")
    public String productDetails(@PathVariable Long id, Model model) {
        model.addAttribute("product", productService.findById(id));
        return "products/details";  // → /templates/products/details.html
    }
}
```
---

## 2️⃣ @RestController — Для REST API

> [!def] Определение  
> `@RestController` — специализированная аннотация, объединяющая `@Controller` и `@ResponseBody`. Предназначена для создания **RESTful веб-сервисов**, где методы возвращают данные (JSON/XML), а не представления.

### Как работает @RestController

```java
@RestController
@RequestMapping("/api/users")
public class UserRestController {
    
    // Возвращает JSON (не имя шаблона!)
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();  // → [{"id":1,"name":"John"},...]
    }
    
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);  // → {"id":1,"name":"John"}
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        return userService.save(user);  // → {"id":1,"name":"John"}
    }
}
```
### Что происходит под капотом

---

## 📊 Подробное сравнение

|Характеристика|@Controller|@RestController|
|---|---|---|
|**Основное назначение**|MVC веб-приложения (HTML страницы)|REST API (JSON/XML данные)|
|**Возвращаемое значение**|Имя представления (String)|Java объект → сериализуется|
|**@ResponseBody по умолчанию**|❌ Нет|✅ Да|
|**ViewResolver используется**|✅ Да|❌ Нет|
|**Можно вернуть JSON**|Да, с @ResponseBody|Да, по умолчанию|
|**Типичный Content-Type**|`text/html`|`application/json`, `application/xml`|
|**Работа с Model/ModelAndView**|✅ Да|❌ Не используется|
|**Поддержка Thymeleaf/JSP**|✅ Да|❌ Нет|
|**Префикс/суффикс в конфигурации**|✅ Нужны|❌ Не нужны|

---

## 🔄 На практике: как различить в коде

### Контроллеры в одном проекте (миксовый подход)

```java
// HTML страницы (традиционный MVC)
@Controller
public class WebController {
    
    @GetMapping("/")
    public String home() {
        return "index";
    }
    
    @GetMapping("/admin")
    public String adminPanel(Model model) {
        model.addAttribute("stats", statsService.getStats());
        return "admin/dashboard";
    }
}
// REST API (для AJAX/Fetch запросов)
@RestController
@RequestMapping("/api")
public class ApiController {
    
    @GetMapping("/stats")
    public Statistics getStats() {
        return statsService.getStats();  // JSON
    }
    
    @GetMapping("/users")
    public List<User> getUsers() {
        return userService.findAll();  // JSON
    }
}
```
### Как @Controller возвращает JSON (если нужно)

```java
@Controller
public class HybridController {
    
    // Традиционный HTML ответ
    @GetMapping("/users")
    public String usersPage(Model model) {
        model.addAttribute("users", userService.findAll());
        return "users/list";  // HTML
    }
    
    // JSON ответ для AJAX (явно указываем @ResponseBody)
    @GetMapping("/api/users")
    @ResponseBody  // ← БЕЗ ЭТОГО вернёт имя представления!
    public List<User> getUsersJson() {
        return userService.findAll();  // JSON
    }
    
    // С параметром format=json
    @GetMapping(value = "/data", params = "format=json")
    @ResponseBody
    public Map<String, Object> getDataAsJson() {
        return dataService.getData();
    }
    
    @GetMapping(value = "/data", params = "format=html")
    public String getDataAsHtml(Model model) {
        model.addAttribute("data", dataService.getData());
        return "data/view";
    }
}
```
---

## ⚠️ Частые ошибки новичков

### Ошибка 1: @RestController возвращает HTML

```java
// ❌ ОШИБКА: @RestController НЕ использует ViewResolver
@RestController
public class PageController {
    
    @GetMapping("/about")
    public String about() {
        return "about";  // Вернётся строка "about" как текст!
        // Клиент получит: "about" (text/plain), а НЕ about.html
    }
}
// ✅ ПРАВИЛЬНО: Для HTML используйте @Controller
@Controller
public class PageController {
    
    @GetMapping("/about")
    public String about() {
        return "about";  // Ищет about.html и рендерит HTML
    }
}
```
### Ошибка 2: @Controller возвращает объект без @ResponseBody

```java
// ❌ ОШИБКА: @Controller без @ResponseBody вернёт имя представления
@Controller
public class ApiController {
    
    @GetMapping("/api/user")
    public User getUser() {  // User не может быть именем представления!
        return new User(1L, "John");
        // Spring ищет шаблон с именем "User" → 500 ошибка
    }
}
// ✅ ПРАВИЛЬНО: Добавьте @ResponseBody
@Controller
public class ApiController {
    
    @GetMapping("/api/user")
    @ResponseBody  // ← обязательно!
    public User getUser() {
        return new User(1L, "John");  // → JSON
    }
}
```
### Ошибка 3: Путаница с @PathVariable и @RequestBody

```java
// ❌ ОШИБКА: @RestController всё равно требует правильных аннотаций
@RestController
@RequestMapping("/users")
public class UserController {
    
    @PostMapping("/{id}")
    public User updateUser(User user) {  // ← БЕЗ @RequestBody
        // user будет пустым!
        return userService.update(user);
    }
}
// ✅ ПРАВИЛЬНО
@RestController
@RequestMapping("/users")
public class UserController {
    
    @PostMapping("/{id}")
    public User updateUser(@RequestBody User user) {  // ← @RequestBody
        return userService.update(user);
    }
}
```
---

## 🧪 Примеры с полной конфигурацией

### Пример 1: Традиционное приложение (только @Controller)

```java
// Конфигурация
@Configuration
@EnableWebMvc
@ComponentScan("com.example.controller")
public class WebConfig implements WebMvcConfigurer {
    
    @Bean
    public ViewResolver viewResolver() {
        InternalResourceViewResolver resolver = new InternalResourceViewResolver();
        resolver.setPrefix("/WEB-INF/views/");
        resolver.setSuffix(".jsp");
        return resolver;
    }
}
// Контроллер
@Controller
public class HomeController {
    
    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("message", "Welcome to our site!");
        return "home";  // → /WEB-INF/views/home.jsp
    }
}
```
### Пример 2: REST приложение (только @RestController)

```java
// Конфигурация (минимальная, Jackson автоматически)
@Configuration
@EnableWebMvc
@ComponentScan("com.example.api")
public class RestConfig implements WebMvcConfigurer {
    // Jackson настроен автоматически через spring-boot-starter-web
}
// Контроллер
@RestController
@RequestMapping("/api/v1")
public class UserRestController {
    
    @GetMapping("/users")
    public List<User> getUsers() {
        return userService.findAll();  // → JSON
    }
    
    @ExceptionHandler(UserNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(UserNotFoundException e) {
        return new ErrorResponse(e.getMessage());
    }
}
```
### Пример 3: Гибридное приложение (оба типа)

```java
@Configuration
public class HybridConfig {
    
    // Для @Controller (HTML)
    @Bean
    public SpringResourceTemplateResolver templateResolver() {
        SpringResourceTemplateResolver resolver = new SpringResourceTemplateResolver();
        resolver.setPrefix("classpath:/templates/");
        resolver.setSuffix(".html");
        return resolver;
    }
    
    @Bean
    public SpringTemplateEngine templateEngine() {
        SpringTemplateEngine engine = new SpringTemplateEngine();
        engine.setTemplateResolver(templateResolver());
        return engine;
    }
    
    // Для @RestController (JSON) — автоматически через Jackson
}
// HTML контроллер
@Controller
public class ViewController {
    
    @GetMapping("/admin")
    public String adminPanel() {
        return "admin/dashboard";
    }
}
// REST контроллер
@RestController
@RequestMapping("/api/admin")
public class AdminRestController {
    
    @GetMapping("/stats")
    public DashboardStats getStats() {
        return statsService.getStats();
    }
}
```
---

## 🎯 Что выбрать и когда?

### Рекомендации

|Сценарий|Выбор|Почему|
|---|---|---|
|**Классический сайт (блог, магазин)**|`@Controller`|SEO, прямая загрузка HTML|
|**SPA (React/Vue/Angular) + бэкенд**|`@RestController`|Бэкенд отдаёт только данные|
|**Мобильное приложение**|`@RestController`|iOS/Android не понимают HTML|
|**Публичное REST API**|`@RestController`|Стандарт для API|
|**Админ-панель + API для виджетов**|**Оба**|HTML для админки, JSON для API|
|**Микросервис**|`@RestController`|Коммуникация между сервисами через JSON/gRPC|
|**Прототип/MVP**|`@RestController`|Проще, можно потом добавить фронт|

---

## 🧪 Вопросы для самопроверки (к собеседованию)

### Вопрос 1: Может ли @RestController возвращать HTML?

**Ответ:** Технически — да, но неудобно.

```java
@RestController
public class HtmlRestController {
    
    @GetMapping(value = "/about", produces = MediaType.TEXT_HTML_VALUE)
    public String about() {
        return "<html><body><h1>About</h1></body></html>";
    }
}
```
Но для HTML лучше использовать `@Controller` и шаблонизаторы.

### Вопрос 2: Что будет, если в @RestController методе вернуть строку "redirect:/users"?

```java
@RestController
@RequestMapping("/api")
public class MyApi {
    
    @PostMapping("/user")
    public String createUser(@RequestBody User user) {
        userService.save(user);
        return "redirect:/api/users";  // ← что вернётся?
    }
}
```
**Ответ:** Клиент получит строку `"redirect:/api/users"` как обычный текст (Content-Type: text/plain). Редиректа не произойдёт, так как `@RestController` не обрабатывает `redirect:` префикс.

### Вопрос 3: Как отличить @Controller от @RestController по аннотации?

**Ответ:** Посмотреть исходный код:

```java
// @RestController — это композитная аннотация
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Controller      // ← включает @Controller
@ResponseBody    // ← и @ResponseBody на уровне класса
public @interface RestController {
    @AliasFor(annotation = Controller.class)
    String value() default "";
}
```
### Вопрос 4: Можно ли использовать Model в @RestController?

```java
@RestController
public class ApiController {
    
    @GetMapping("/data")
    public List<User> getData(Model model) {  // ← Model есть в параметрах
        model.addAttribute("test", "value");  // ← но НЕ попадёт в JSON!
        return userService.findAll();
    }
}
```

**Ответ:** Да, `Model` доступен, но он **игнорируется** при сериализации в JSON. Он нужен только для совместимости с `@Controller`.

---

## 🏆 Best Practices

### 1. Разделяйте HTML и API контроллеры по пакетам

```java
com.example.demo/
├── controller/          # @Controller для HTML
│   ├── HomeController.java
│   ├── ProductController.java
│   └── UserController.java
└── api/                 # @RestController для API
    ├── v1/
    │   ├── UserApiController.java
    │   └── ProductApiController.java
    └── v2/
        └── UserApiV2Controller.java
```
### 2. Используйте разные базовые URL

```java
@Controller
@RequestMapping("/")           // HTML страницы
public class WebController { }
@RestController
@RequestMapping("/api/v1")     // REST API
public class ApiController { }
```
### 3. Для гибридных методов используйте явный @ResponseBody

```java
@Controller
public class HybridController {
    
    // HTML
    @GetMapping("/users")
    public String usersPage() { return "users"; }
    
    // JSON для этого же URL (по параметру)
    @GetMapping(value = "/users", params = "json")
    @ResponseBody
    public List<User> usersJson() { return userService.findAll(); }
}
```
---

## 🔗 Связанные заметки

- [[ResponseBody, RequestBody, ResponseEntity]]
- [[REST-сервисы. Преимущества и недостатки]]
- [[Spring MVC ViewResolver]]
- [[Thymeleaf в Spring Boot]]

[[#^questions|Список вопросов]]
## Вопрос №14. RestTemplate и его методы ^question14

> [!def] Определение
> **RestTemplate** — синхронный HTTP-клиент из Spring Framework, предоставляющий высокоуровневый API для выполнения HTTP запросов к REST сервисам. Аналог `JdbcTemplate` для HTTP.

```mermaid
flowchart LR
    subgraph "RestTemplate Архитектура"
        A[RestTemplate] --> B[ClientHttpRequestFactory]
        B --> C[SimpleClientHttpRequestFactory<br>Java HttpURLConnection]
        B --> D[HttpComponentsClientHttpRequestFactory<br>Apache HttpClient]
        
        A --> E[ResponseErrorHandler]
        A --> F[ClientHttpRequestInterceptor]
    end
```
### Статус RestTemplate

> [!warning] Важно для собеседования  
> **RestTemplate объявлен устаревшим (deprecated) в Spring Framework 5.0** и будет удалён в будущих версиях. Рекомендуемая замена — **WebClient** (реактивный, неблокирующий).

|Версия Spring|Статус RestTemplate|Рекомендация|
|---|---|---|
|Spring 3-4|✅ Основной клиент|Использовать|
|Spring 5.0|⚠️ Deprecated (maintenance mode)|Мигрировать на WebClient|
|Spring 6.0|⚠️ Deprecated|Активно мигрировать|
|Future|❌ Будет удалён|Использовать WebClient|

---

## 📦 Создание и настройка RestTemplate

### Самый простой способ

```java
// Базовое создание
RestTemplate restTemplate = new RestTemplate();
// В Spring Boot — автоматически (через RestTemplateBuilder)
@Service
public class UserService {
    private final RestTemplate restTemplate;
    
    public UserService(RestTemplateBuilder builder) {
        this.restTemplate = builder.build();
    }
}
```
### Кастомизация RestTemplate

```java
@Configuration
public class RestTemplateConfig {
    
    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder
            // Базовый URL
            .rootUri("https://api.example.com")
            
            // Таймауты
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(10))
            
            // Перехватчики
            .additionalInterceptors(new LoggingInterceptor())
            .additionalInterceptors(new AuthInterceptor())
            
            // Обработчик ошибок
            .errorHandler(new CustomResponseErrorHandler())
            
            // Настройка Apache HttpClient
            .requestFactory(() -> {
                HttpComponentsClientHttpRequestFactory factory = 
                    new HttpComponentsClientHttpRequestFactory();
                factory.setConnectionRequestTimeout(5000);
                factory.setConnectTimeout(5000);
                factory.setReadTimeout(10000);
                
                // Pool соединений
                HttpClient httpClient = HttpClientBuilder.create()
                    .setMaxConnTotal(100)
                    .setMaxConnPerRoute(20)
                    .build();
                factory.setHttpClient(httpClient);
                
                return factory;
            })
            .build();
    }
}
```
### RestTemplateBuilder полная настройка

```yaml
# application.yml
external:
  api:
    url: https://api.example.com
    connect-timeout: 5s
    read-timeout: 10s
    max-total-connections: 100
    max-connections-per-route: 20
```

```java
@Service
@Slf4j
public class ExternalApiService {
    
    private final RestTemplate restTemplate;
    
    public ExternalApiService(
            @Value("${external.api.url}") String baseUrl,
            @Value("${external.api.connect-timeout}") Duration connectTimeout,
            @Value("${external.api.read-timeout}") Duration readTimeout,
            RestTemplateBuilder builder) {
        
        this.restTemplate = builder
            .rootUri(baseUrl)
            .setConnectTimeout(connectTimeout)
            .setReadTimeout(readTimeout)
            .additionalInterceptors((request, body, execution) -> {
                log.info("Request: {} {}", request.getMethod(), request.getURI());
                return execution.execute(request, body);
            })
            .build();
    }
}
```
---

## 📋 Полный список HTTP методов RestTemplate

|Метод|HTTP метод|Описание|Возвращает|
|---|---|---|---|
|`getForObject()`|GET|Получить объект напрямую|T (объект)|
|`getForEntity()`|GET|Получить объект + метаданные|`ResponseEntity<T>`|
|`postForObject()`|POST|Создать ресурс|T (объект)|
|`postForEntity()`|POST|Создать ресурс + метаданные|`ResponseEntity<T>`|
|`postForLocation()`|POST|Создать ресурс, вернуть Location|`URI`|
|`put()`|PUT|Полное обновление|void|
|`patchForObject()`|PATCH|Частичное обновление|T (объект)|
|`delete()`|DELETE|Удалить ресурс|void|
|`headForHeaders()`|HEAD|Получить заголовки|`HttpHeaders`|
|`optionsForAllow()`|OPTIONS|Получить разрешённые методы|`Set<HttpMethod>`|
|`exchange()`|Любой|Максимально гибкий метод|`ResponseEntity<T>`|
|`execute()`|Любой|Низкоуровневый контроль|T (объект)|

---

## 1️⃣ GET запросы

### getForObject() — простой вариант

```java
@Service
public class UserService {
    private final RestTemplate restTemplate;
    
    public UserService(RestTemplateBuilder builder) {
        this.restTemplate = builder.rootUri("https://jsonplaceholder.typicode.com").build();
    }
    
    // GET /users/1 → User
    public User getUserById(Long id) {
        // Вариант 1: конкатенация
        User user = restTemplate.getForObject("/users/" + id, User.class);
        
        // Вариант 2: placeholders
        user = restTemplate.getForObject("/users/{id}", User.class, id);
        
        // Вариант 3: Map параметров
        Map<String, Object> params = Map.of("id", id);
        user = restTemplate.getForObject("/users/{id}", User.class, params);
        
        return user;
    }
    
    // GET /users?page=1&size=10 → List<User>
    public List<User> getUsers(int page, int size) {
        String url = "/users?page={page}&size={size}";
        User[] users = restTemplate.getForObject(url, User[].class, page, size);
        return Arrays.asList(users);
        
        // Или с ParameterizedTypeReference для List<T>
        ParameterizedTypeReference<List<User>> typeRef = 
            new ParameterizedTypeReference<>() {};
        ResponseEntity<List<User>> response = restTemplate.exchange(
            "/users?page={page}&size={size}",
            HttpMethod.GET,
            null,
            typeRef,
            page, size
        );
        return response.getBody();
    }
}
```
### getForEntity() — с метаданными

```java
public UserWithMetadata getUserWithMetadata(Long id) {
    ResponseEntity<User> response = restTemplate.getForEntity(
        "/users/{id}", User.class, id
    );
    
    // Доступ к статусу и заголовкам
    HttpStatusCode status = response.getStatusCode();
    HttpHeaders headers = response.getHeaders();
    User user = response.getBody();
    
    // Проверка статуса
    if (response.getStatusCode().is2xxSuccessful()) {
        return UserWithMetadata.builder()
            .user(user)
            .etag(headers.getETag())
            .lastModified(headers.getLastModified())
            .build();
    } else {
        throw new ApiException("Failed: " + status);
    }
}
```
---

## 2️⃣ POST запросы

### postForObject() — создать и получить результат

```java
public User createUser(UserCreateRequest request) {
    // POST /users с телом запроса
    User createdUser = restTemplate.postForObject(
        "/users",
        request,           // тело запроса (автоматически в JSON)
        User.class         // тип ответа
    );
    return createdUser;
}
```
### postForEntity() — полный контроль ответа

```java
public ResponseEntity<User> createUserWithResponse(UserCreateRequest request) {
    return restTemplate.postForEntity(
        "/users",
        request,
        User.class
    );
    // response содержит статус, заголовки и тело
}
```
### postForLocation() — только Location заголовок

```java
public URI createUserAndGetLocation(UserCreateRequest request) {
    // POST /users, возвращает Location: /users/123
    URI location = restTemplate.postForLocation("/users", request);
    
    // location.toString() → "/users/123"
    return location;
}
// Использование: получить новый URI и сделать GET запрос
public User createAndFetch(UserCreateRequest request) {
    URI location = restTemplate.postForLocation("/users", request);
    return restTemplate.getForObject(location, User.class);
}
```
---

## 3️⃣ PUT и PATCH запросы

### PUT — полное обновление

```java
public void updateUser(Long id, UserUpdateRequest request) {
    // PUT /users/123 (полная замена)
    restTemplate.put("/users/{id}", request, id);
    // Возвращает void, статус 200/204
}
// С проверкой успешности
public boolean updateUserWithCheck(Long id, UserUpdateRequest request) {
    try {
        restTemplate.put("/users/{id}", request, id);
        return true;
    } catch (HttpClientErrorException.NotFound e) {
        return false;
    }
}
```
### PATCH — частичное обновление

```java
public User patchUser(Long id, Map<String, Object> updates) {
    // PATCH /users/123 (частичное обновление)
    return restTemplate.patchForObject(
        "/users/{id}",
        updates,
        User.class,
        id
    );
}
```
---

## 4️⃣ DELETE запрос

```java
public void deleteUser(Long id) {
    // DELETE /users/123
    restTemplate.delete("/users/{id}", id);
}
// С обработкой ошибок
public boolean deleteUserSafely(Long id) {
    try {
        restTemplate.delete("/users/{id}", id);
        return true;
    } catch (HttpClientErrorException.NotFound e) {
        log.warn("User {} not found", id);
        return false;
    } catch (RestClientException e) {
        log.error("Error deleting user {}", id, e);
        throw new RuntimeException("Failed to delete user", e);
    }
}
```
---

## 5️⃣ HEAD и OPTIONS запросы

### HEAD — получить только заголовки

```java
public boolean userExists(Long id) {
    // HEAD /users/123 (без тела ответа)
    HttpHeaders headers = restTemplate.headForHeaders("/users/{id}", id);
    
    // Проверяем наличие ресурса по заголовкам
    return headers.containsKey("ETag") || headers.containsKey("Last-Modified");
}
public Map<String, String> getResourceMetadata(Long id) {
    HttpHeaders headers = restTemplate.headForHeaders("/users/{id}", id);
    
    Map<String, String> metadata = new HashMap<>();
    metadata.put("content-type", headers.getContentType().toString());
    metadata.put("content-length", String.valueOf(headers.getContentLength()));
    metadata.put("etag", headers.getETag());
    metadata.put("last-modified", String.valueOf(headers.getLastModified()));
    
    return metadata;
}
```
### OPTIONS — узнать разрешённые методы

```java
public Set<HttpMethod> getAllowedMethods(String resourcePath) {
    // OPTIONS /users
    Set<HttpMethod> allowedMethods = restTemplate.optionsForAllow(resourcePath);
    
    // allowedMethods → [GET, POST, PUT, DELETE, PATCH]
    return allowedMethods;
}
// Проверка перед операцией
public boolean canDelete(Long id) {
    Set<HttpMethod> methods = restTemplate.optionsForAllow("/users");
    return methods.contains(HttpMethod.DELETE);
}
```
---

## 6️⃣ exchange() — универсальный метод

> [!tip] Самый гибкий метод  
> `exchange()` позволяет полностью контролировать запрос: метод, заголовки, тело, тип ответа.

### Базовый пример

```java
public ResponseEntity<User> getUserWithAuth(Long id, String token) {
    // Заголовки
    HttpHeaders headers = new HttpHeaders();
    headers.setBearerAuth(token);
    headers.setContentType(MediaType.APPLICATION_JSON);
    
    // Сущность запроса (тело + заголовки)
    HttpEntity<Void> entity = new HttpEntity<>(headers);
    
    // Выполнение запроса
    return restTemplate.exchange(
        "/users/{id}",
        HttpMethod.GET,
        entity,
        User.class,
        id
    );
}
```
### POST с кастомными заголовками

```java
public User createUserWithHeaders(UserCreateRequest request, String token) {
    HttpHeaders headers = new HttpHeaders();
    headers.setBearerAuth(token);
    headers.setContentType(MediaType.APPLICATION_JSON);
    headers.set("X-Request-ID", UUID.randomUUID().toString());
    headers.setAccept(List.of(MediaType.APPLICATION_JSON));
    
    HttpEntity<UserCreateRequest> entity = new HttpEntity<>(request, headers);
    
    ResponseEntity<User> response = restTemplate.exchange(
        "/users",
        HttpMethod.POST,
        entity,
        User.class
    );
    
    return response.getBody();
}
```
### Работа с ParameterizedTypeReference (generics)

```java
// Для List<User>, Page<User>, Map<String, User> и т.д.
public List<User> getAllUsers() {
    ParameterizedTypeReference<List<User>> typeRef = 
        new ParameterizedTypeReference<>() {};
    
    ResponseEntity<List<User>> response = restTemplate.exchange(
        "/users",
        HttpMethod.GET,
        null,
        typeRef
    );
    
    return response.getBody();
}
// Для Page<User>
public Page<User> getUsersPage(int page, int size) {
    ParameterizedTypeReference<RestPage<User>> typeRef = 
        new ParameterizedTypeReference<>() {};
    
    ResponseEntity<RestPage<User>> response = restTemplate.exchange(
        "/users?page={page}&size={size}",
        HttpMethod.GET,
        null,
        typeRef,
        page, size
    );
    
    return response.getBody();
}
// Кастомный класс для Page (если API возвращает Page)
public static class RestPage<T> extends PageImpl<T> {
    @JsonCreator(mode = JsonCreator.Mode.PROPERTIES)
    public RestPage(@JsonProperty("content") List<T> content,
                    @JsonProperty("number") int number,
                    @JsonProperty("size") int size,
                    @JsonProperty("totalElements") long totalElements) {
        super(content, PageRequest.of(number, size), totalElements);
    }
}
```
---

## 7️⃣ execute() — максимальный контроль

```java
public User executeCustomRequest(Long id) {
    return restTemplate.execute(
        "/users/{id}",
        HttpMethod.GET,
        requestCallback -> {
            // Настройка запроса перед отправкой
            requestCallback.getHeaders().set("X-Custom", "value");
        },
        responseExtractor -> {
            // Ручная обработка ответа
            if (responseExtractor.getRawStatusCode() == 200) {
                ObjectMapper mapper = new ObjectMapper();
                return mapper.readValue(responseExtractor.getBody(), User.class);
            }
            return null;
        },
        id
    );
}
```
---

## 🔧 Перехватчики (Interceptors)

### Логирующий перехватчик

```java
@Slf4j
public class LoggingInterceptor implements ClientHttpRequestInterceptor {
    
    @Override
    public ClientHttpResponse intercept(
            HttpRequest request, 
            byte[] body,
            ClientHttpRequestExecution execution) throws IOException {
        
        // Логируем запрос
        log.info("=== HTTP Request ===");
        log.info("Method: {}", request.getMethod());
        log.info("URI: {}", request.getURI());
        log.info("Headers: {}", request.getHeaders());
        log.info("Body: {}", new String(body, StandardCharsets.UTF_8));
        
        long startTime = System.currentTimeMillis();
        
        // Выполняем запрос
        ClientHttpResponse response = execution.execute(request, body);
        
        long duration = System.currentTimeMillis() - startTime;
        
        // Логируем ответ
        log.info("=== HTTP Response ===");
        log.info("Status: {}", response.getStatusCode());
        log.info("Duration: {} ms", duration);
        
        return response;
    }
}
// Регистрация
@Bean
public RestTemplate restTemplate(RestTemplateBuilder builder) {
    return builder
        .additionalInterceptors(new LoggingInterceptor())
        .build();
}
```
### Аутентификационный перехватчик

```java
public class AuthInterceptor implements ClientHttpRequestInterceptor {
    
    private final String token;
    
    public AuthInterceptor(String token) {
        this.token = token;
    }
    
    @Override
    public ClientHttpResponse intercept(
            HttpRequest request, 
            byte[] body,
            ClientHttpRequestExecution execution) throws IOException {
        
        request.getHeaders().setBearerAuth(token);
        request.getHeaders().set("X-API-Key", token);
        
        return execution.execute(request, body);
    }
}
```
### Retry перехватчик (повторные попытки)

```java
public class RetryInterceptor implements ClientHttpRequestInterceptor {
    
    private final int maxAttempts = 3;
    private final long delayMs = 1000;
    
    @Override
    public ClientHttpResponse intercept(
            HttpRequest request, 
            byte[] body,
            ClientHttpRequestExecution execution) throws IOException {
        
        IOException lastException = null;
        
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return execution.execute(request, body);
            } catch (IOException e) {
                lastException = e;
                log.warn("Attempt {} failed for {}: {}", 
                         attempt, request.getURI(), e.getMessage());
                
                if (attempt < maxAttempts) {
                    try {
                        Thread.sleep(delayMs * attempt);
                    } catch (InterruptedException ie) {
                        Thread.currentThread().interrupt();
                        throw e;
                    }
                }
            }
        }
        
        throw lastException;
    }
}
```
---

## 🚨 Обработка ошибок

### Стандартная обработка

```java
public User getUserSafely(Long id) {
    try {
        return restTemplate.getForObject("/users/{id}", User.class, id);
    } catch (HttpClientErrorException.NotFound e) {
        log.error("User {} not found", id);
        return null;
    } catch (HttpClientErrorException.BadRequest e) {
        log.error("Bad request for user {}: {}", id, e.getResponseBodyAsString());
        throw new BadRequestException("Invalid request");
    } catch (HttpServerErrorException e) {
        log.error("Server error for user {}: {}", id, e.getStatusCode());
        throw new ServiceUnavailableException("External service down");
    } catch (ResourceAccessException e) {
        log.error("Network error for user {}", id, e);
        throw new NetworkException("Connection timeout");
    } catch (RestClientException e) {
        log.error("Unexpected error", e);
        throw new RuntimeException("API call failed", e);
    }
}
```
### Кастомный ErrorHandler

```java
@Component
public class CustomResponseErrorHandler implements ResponseErrorHandler {
    
    @Override
    public boolean hasError(ClientHttpResponse response) throws IOException {
        // 4xx и 5xx считаем ошибками
        return response.getStatusCode().is4xxClientError() 
            || response.getStatusCode().is5xxServerError();
    }
    
    @Override
    public void handleError(ClientHttpResponse response) throws IOException {
        HttpStatusCode status = response.getStatusCode();
        String responseBody = new String(response.getBody().readAllBytes());
        
        if (status.is4xxClientError()) {
            if (status == HttpStatus.NOT_FOUND) {
                throw new NotFoundException("Resource not found");
            }
            if (status == HttpStatus.BAD_REQUEST) {
                throw new BadRequestException(responseBody);
            }
            if (status == HttpStatus.UNAUTHORIZED) {
                throw new UnauthorizedException("Authentication required");
            }
            if (status == HttpStatus.FORBIDDEN) {
                throw new ForbiddenException("Access denied");
            }
            throw new ClientErrorException(status, responseBody);
        }
        
        if (status.is5xxServerError()) {
            throw new ServerErrorException(status, responseBody);
        }
    }
}
```
---

## 📊 RestTemplate vs WebClient сравнение

|Характеристика|RestTemplate|WebClient|
|---|---|---|
|**Статус**|⚠️ Deprecated|✅ Активный|
|**Модель**|Синхронная (блокирующая)|Асинхронная (неблокирующая)|
|**Реактивные стримы**|❌ Нет|✅ Да (Flux, Mono)|
|**Backpressure**|❌ Нет|✅ Да|
|**HTTP/2**|⚠️ Ограниченно|✅ Да|
|**WebSocket**|❌ Нет|✅ Да|
|**Потоковая передача**|❌ Нет|✅ Да|
|**Простота использования**|✅ Простой|⚠️ Сложнее (нужны Mono/Flux)|
|**Производительность**|Средняя (блокирующий)|Высокая (неблокирующий)|

### Пример миграции на WebClient

```java
// RestTemplate (синхронный)
@Service
public class UserServiceRest {
    private final RestTemplate rest;
    
    public User getUser(Long id) {
        return rest.getForObject("/users/{id}", User.class, id);
    }
}
// WebClient (реактивный)
@Service
public class UserServiceWebClient {
    private final WebClient webClient;
    
    public Mono<User> getUser(Long id) {
        return webClient.get()
            .uri("/users/{id}", id)
            .retrieve()
            .bodyToMono(User.class);
    }
}
```
---

## 🧪 Полный пример сервиса с RestTemplate

```java
@Service
@Slf4j
public class JsonPlaceholderService {
    
    private final RestTemplate restTemplate;
    
    public JsonPlaceholderService(RestTemplateBuilder builder) {
        this.restTemplate = builder
            .rootUri("https://jsonplaceholder.typicode.com")
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(10))
            .additionalInterceptors(new LoggingInterceptor())
            .errorHandler(new CustomResponseErrorHandler())
            .build();
    }
    
    // GET /posts
    public List<Post> getAllPosts() {
        Post[] posts = restTemplate.getForObject("/posts", Post[].class);
        return Arrays.asList(posts);
    }
    
    // GET /posts/{id}
    public Optional<Post> getPostById(Long id) {
        try {
            Post post = restTemplate.getForObject("/posts/{id}", Post.class, id);
            return Optional.ofNullable(post);
        } catch (NotFoundException e) {
            return Optional.empty();
        }
    }
    
    // POST /posts
    public Post createPost(PostCreateRequest request) {
        return restTemplate.postForObject("/posts", request, Post.class);
    }
    
    // PUT /posts/{id}
    public void updatePost(Long id, PostUpdateRequest request) {
        restTemplate.put("/posts/{id}", request, id);
    }
    
    // DELETE /posts/{id}
    public boolean deletePost(Long id) {
        try {
            restTemplate.delete("/posts/{id}", id);
            return true;
        } catch (NotFoundException e) {
            return false;
        }
    }
    
    // GET /posts?userId={userId}
    public List<Post> getPostsByUser(Long userId) {
        ResponseEntity<Post[]> response = restTemplate.getForEntity(
            "/posts?userId={userId}", 
            Post[].class, 
            userId
        );
        return Arrays.asList(response.getBody());
    }
    
    // Сложный запрос с заголовками
    public PostWithComments getPostWithComments(Long postId, String token) {
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(token);
        HttpEntity<Void> entity = new HttpEntity<>(headers);
        
        ResponseEntity<Post> postResponse = restTemplate.exchange(
            "/posts/{id}",
            HttpMethod.GET,
            entity,
            Post.class,
            postId
        );
        
        ResponseEntity<Comment[]> commentsResponse = restTemplate.exchange(
            "/posts/{id}/comments",
            HttpMethod.GET,
            entity,
            Comment[].class,
            postId
        );
        
        return PostWithComments.builder()
            .post(postResponse.getBody())
            .comments(Arrays.asList(commentsResponse.getBody()))
            .build();
    }
}
```
---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: Почему RestTemplate объявлен deprecated?

**Ответ:**

1. **Синхронная природа** — блокирует поток до получения ответа
2. **Плохая масштабируемость** — требует много потоков
3. **Нет поддержки реактивных потоков** (Reactive Streams)
4. **Spring 5 сделал ставку на WebClient** — неблокирующий, реактивный клиент

### Вопрос 2: В чём разница между getForObject и getForEntity?

**Ответ:**

- `getForObject()` — возвращает только тело ответа (JSON → объект)
- `getForEntity()` — возвращает `ResponseEntity` с телом, статусом и заголовками

## Вопрос 3: Как обработать List<Т> в RestTemplate?

**Ответ:** Три способа:

```java
// Способ 1: Массив
User[] users = restTemplate.getForObject("/users", User[].class);
// Способ 2: ParameterizedTypeReference
ParameterizedTypeReference<List<User>> typeRef = new ParameterizedTypeReference<>() {};
ResponseEntity<List<User>> response = restTemplate.exchange("/users", HttpMethod.GET, null, typeRef);
// Способ 3: Вспомогательный класс-обёртка (если API возвращает обёртку)
ResponseEntity<UsersWrapper> response = restTemplate.getForEntity("/users", UsersWrapper.class);
```
### Вопрос 4: Как установить таймауты?

```java
@Bean
public RestTemplate restTemplate() {
    return new RestTemplateBuilder()
        .setConnectTimeout(Duration.ofSeconds(5))
        .setReadTimeout(Duration.ofSeconds(10))
        .build();
}
```
---

## 🔗 Связанные заметки

- [[WebClient — реактивный HTTP клиент]]
- [[ResponseBody, RequestBody, ResponseEntity]]
- [[REST-сервисы. Преимущества и недостатки]]
- [[Обработка ошибок в Spring]]

[[#^questions|Список вопросов]]
## Вопрос №15. HTTP протокол ^question15

> [!def] Определение
> **HTTP (HyperText Transfer Protocol)** — протокол прикладного уровня для передачи гипертекстовых документов (веб-страниц). Работает поверх TCP/IP и является основой обмена данными в Интернете.

```mermaid
flowchart LR
    subgraph "Клиент-Серверная модель"
        A[Клиент<br>Browser/App] -->|HTTP Request| B[Сервер<br>Web Server]
        B -->|HTTP Response| A
    end
    
    subgraph "Протокольный стек"
        C[HTTP] --> D[TLS/SSL<br>для HTTPS]
        D --> E[TCP]
        E --> F[IP]
    end
```
### Ключевые характеристики HTTP

|Характеристика|Описание|
|---|---|
|**Протокол прикладного уровня**|Работает поверх TCP (порт 80) или TLS (порт 443 для HTTPS)|
|**Текстовый**|Человеко-читаемый (можно читать telnet-ом)|
|**Stateless (без состояния)**|Сервер не хранит информацию о клиенте между запросами|
|**Клиент-серверный**|Клиент инициирует запрос, сервер отвечает|
|**Расширяемый**|Заголовки, методы, коды статуса можно расширять|

---

## 📜 Краткая история HTTP

|Версия|Год|Ключевые изменения|Статус|
|---|---|---|---|
|**HTTP/0.9**|1991|Только GET, только HTML|Исторический|
|**HTTP/1.0**|1996|Заголовки, POST, коды статуса|Устаревший|
|**HTTP/1.1**|1997|Keep-Alive, chunked, хостинг виртуальных хостов|✅ Актуален (60% трафика)|
|**HTTP/2**|2015|Мультиплексирование, бинарный, server push|✅ Актуален (40% трафика)|
|**HTTP/3**|2022|Поверх QUIC (UDP), 0-RTT|🌱 Набирает популярность|

---

## 🏗️ Структура HTTP сообщения

### HTTP Request (Запрос)

```http
POST /api/users HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Accept-Language: ru-RU,ru;q=0.9
Content-Type: application/json
Content-Length: 45
Authorization: Bearer token123
{
    "name": "John Doe",
    "email": "john@example.com"
}
```
**Части запроса:**

|Часть|Пример|Описание|
|---|---|---|
|**Request Line**|`POST /api/users HTTP/1.1`|Метод + URI + Версия|
|**Headers**|`Host: example.com`|Метаданные запроса|
|**Empty Line**|`\r\n`|Разделитель между заголовками и телом|
|**Body**|`{"name":"John"}`|Данные (для POST, PUT, PATCH)|

### HTTP Response (Ответ)

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 68
Location: /api/users/123
Cache-Control: max-age=3600
ETag: "33a64df551425fcc55e"
{
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
}
```
**Части ответа:**

|Часть|Пример|Описание|
|---|---|---|
|**Status Line**|`HTTP/1.1 201 Created`|Версия + Код + Фраза|
|**Headers**|`Content-Type: application/json`|Метаданные ответа|
|**Empty Line**|`\r\n`|Разделитель|
|**Body**|JSON/HTML/XML|Данные ответа|

---

## 📋 HTTP Методы

### Полный список методов

|Метод|Идемпотентный|Безопасный|С телом|Описание|
|---|---|---|---|---|
|**GET**|✅ Да|✅ Да|❌ Нет|Получение ресурса|
|**HEAD**|✅ Да|✅ Да|❌ Нет|Только заголовки GET|
|**POST**|❌ Нет|❌ Нет|✅ Да|Создание ресурса|
|**PUT**|✅ Да|❌ Нет|✅ Да|Полная замена ресурса|
|**PATCH**|⚠️ Зависит|❌ Нет|✅ Да|Частичное обновление|
|**DELETE**|✅ Да|❌ Нет|⚠️ Опционально|Удаление ресурса|
|**OPTIONS**|✅ Да|✅ Да|❌ Нет|Какие методы разрешены|
|**TRACE**|✅ Да|✅ Да|❌ Нет|Диагностика (echo)|
|**CONNECT**|❌ Нет|❌ Нет|✅ Да|Для прокси/TLS туннелей|

### Что такое идемпотентность?

> [!def] Определение  
> **Идемпотентный метод** — повторный вызов с теми же параметрами даёт тот же результат и не изменяет состояние сервера после первого вызова.

### Подробно о каждом методе

#### GET — получение данных

```http
GET /api/users?page=2&size=20 HTTP/1.1
Host: api.example.com
Accept: application/json
// Ответ
HTTP/1.1 200 OK
[
    {"id": 1, "name": "John"},
    {"id": 2, "name": "Jane"}
]
```
**Правила GET:**

- ❌ Не должен изменять состояние сервера
- ❌ Не должен иметь тела запроса

- ✅ Может кешироваться
- ✅ Может сохраняться в истории браузера
- ✅ Может быть добавлен в закладки

#### POST — создание ресурса

```http
POST /api/users HTTP/1.1
Content-Type: application/json
{
    "name": "John Doe",
    "email": "john@example.com"
}
// Ответ
HTTP/1.1 201 Created
Location: /api/users/123
Content-Type: application/json
{
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
}
```
#### PUT — полная замена

```http
PUT /api/users/123 HTTP/1.1
Content-Type: application/json
{
    "name": "John Smith",      // ← полностью заменяем
    "email": "john@example.com"
}
// Ответ
HTTP/1.1 200 OK
// или 204 No Content
```
#### PATCH — частичное обновление

```http
PATCH /api/users/123 HTTP/1.1
Content-Type: application/json
{
    "name": "John Smith"       // ← обновляем только name
}
// RFC 6902 (JSON Patch) тоже поддерживается
PATCH /api/users/123 HTTP/1.1
Content-Type: application/json-patch+json
[
    { "op": "replace", "path": "/name", "value": "John Smith" },
    { "op": "add", "path": "/tags/-", "value": "premium" }
]
```
#### DELETE — удаление

```http
DELETE /api/users/123 HTTP/1.1
// Варианты ответов:
HTTP/1.1 204 No Content   // успешно удалено, тело пустое
HTTP/1.1 200 OK           // с телом, подтверждающим удаление
HTTP/1.1 404 Not Found    // ресурса нет
```
#### HEAD — только заголовки

```http
HEAD /api/users/123 HTTP/1.1
// Ответ ТОЛЬКО с заголовками (без тела!)
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 124
ETag: "abc123"
Last-Modified: Wed, 15 Jan 2024 10:30:00 GMT
// (пустое тело)
```
#### OPTIONS — узнать возможности

```http
OPTIONS /api/users HTTP/1.1
HTTP/1.1 204 No Content
Allow: GET, POST, HEAD, OPTIONS   // ← разрешённые методы
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Origin: *
```
---

## 🔢 HTTP Коды статуса

### Структура кодов

|Диапазон|Категория|Примеры|
|---|---|---|
|**1xx**|Informational (информационные)|100 Continue, 101 Switching Protocols|
|**2xx**|Success (успех)|200 OK, 201 Created, 204 No Content|
|**3xx**|Redirection (редирект)|301 Moved, 302 Found, 304 Not Modified|
|**4xx**|Client Error (ошибка клиента)|400 Bad Request, 401 Unauthorized, 404 Not Found|
|**5xx**|Server Error (ошибка сервера)|500 Internal Server Error, 503 Service Unavailable|

### 1xx — Информационные

|Код|Фраза|Когда использовать|
|---|---|---|
|**100**|Continue|Клиент может продолжать отправку тела|
|**101**|Switching Protocols|Переключение на WebSocket|

### 2xx — Успех

|Код|Фраза|Когда использовать|
|---|---|---|
|**200**|OK|GET, PUT, PATCH успешны|
|**201**|Created|POST создал новый ресурс|
|**202**|Accepted|Запрос принят в обработку (асинхронно)|
|**204**|No Content|DELETE успешен, тело пустое|
|**206**|Partial Content|Range запрос (скачивание части файла)|

### 3xx — Редиректы

|Код|Фраза|Особенность|
|---|---|---|
|**301**|Moved Permanently|Постоянный редирект (кэшируется)|
|**302**|Found|Временный редирект (не кэшируется)|
|**304**|Not Modified|Клиент может использовать кэш (ETag/Last-Modified)|
|**307**|Temporary Redirect|Как 302, но сохраняет HTTP метод|
|**308**|Permanent Redirect|Как 301, но сохраняет HTTP метод|

```http
HTTP/1.1 301 Moved Permanently
Location: https://new-url.com/resource   // новый URL
Cache-Control: max-age=86400             // кэшировать редирект на сутки
```
### 4xx — Ошибки клиента

|Код|Фраза|Когда использовать|
|---|---|---|
|**400**|Bad Request|Невалидный JSON, отсутствуют обязательные поля|
|**401**|Unauthorized|Нет аутентификации (нужен логин)|
|**403**|Forbidden|Аутентификация есть, но недостаточно прав|
|**404**|Not Found|Ресурс не существует|
|**405**|Method Not Allowed|Метод не поддерживается для этого URL|
|**409**|Conflict|Конфликт версий (optimistic lock)|
|**422**|Unprocessable Entity|Валидация провалилась (формат правильный, но данные не годятся)|
|**429**|Too Many Requests|Превышен лимит запросов (rate limiting)|

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
{
    "errors": {
        "email": "must be a valid email address",
        "age": "must be at least 18"
    }
}
```
### 5xx — Ошибки сервера

|Код|Фраза|Когда использовать|
|---|---|---|
|**500**|Internal Server Error|Непредвиденная ошибка на сервере|
|**501**|Not Implemented|Метод не реализован|
|**502**|Bad Gateway|Прокси/шлюз не получил ответ от upstream|
|**503**|Service Unavailable|Сервер перегружен или на обслуживании|
|**504**|Gateway Timeout|Таймаут от upstream сервера|

---

## 📎 Важные HTTP Заголовки

### Заголовки запроса (Request Headers)

|Заголовок|Пример|Описание|
|---|---|---|
|**Host**|`Host: api.example.com`|Обязательный для HTTP/1.1 (виртуальный хостинг)|
|**User-Agent**|`User-Agent: Mozilla/5.0`|Идентификация клиента|
|**Accept**|`Accept: application/json`|Какие форматы данных предпочтительны|
|**Accept-Language**|`Accept-Language: ru-RU,ru;q=0.9`|Предпочитаемые языки|
|**Accept-Encoding**|`Accept-Encoding: gzip, deflate, br`|Поддерживаемые сжатия|
|**Authorization**|`Authorization: Bearer token123`|Аутентификация|
|**Content-Type**|`Content-Type: application/json`|Тип тела запроса|
|**Content-Length**|`Content-Length: 45`|Размер тела в байтах|
|**If-None-Match**|`If-None-Match: "abc123"`|Условный GET (кэш)|
|**If-Modified-Since**|`If-Modified-Since: Wed, 15 Jan 2024`|Условный GET (кэш)|
|**Cookie**|`Cookie: sessionId=xyz`|Отправка cookies|
|**Origin**|`Origin: https://myapp.com`|CORS запросы|
|**Referer**|`Referer: https://google.com`|Откуда пришёл пользователь|

### Заголовки ответа (Response Headers)

|Заголовок|Пример|Описание|
|---|---|---|
|**Content-Type**|`Content-Type: application/json`|Тип тела ответа|
|**Content-Length**|`Content-Length: 124`|Размер тела в байтах|
|**Content-Encoding**|`Content-Encoding: gzip`|Сжатие тела|
|**Location**|`Location: /api/users/123`|URL ресурса (201, 301, 302)|
|**Set-Cookie**|`Set-Cookie: sessionId=xyz`|Установка cookie|
|**Cache-Control**|`Cache-Control: max-age=3600`|Правила кэширования|
|**ETag**|`ETag: "33a64df55"`|Хеш ресурса для кэша|
|**Last-Modified**|`Last-Modified: Wed, 15 Jan 2024`|Дата изменения ресурса|
|**Allow**|`Allow: GET, POST, PUT`|Разрешённые методы (OPTIONS)|
|**Access-Control-Allow-Origin**|`Access-Control-Allow-Origin: *`|CORS политика|

---

## 🗄️ Кэширование в HTTP

### Cache-Control директивы

```http
// Клиентский кэш на 1 час
Cache-Control: max-age=3600
// Только для конкретного пользователя (не для CDN/прокси)
Cache-Control: private, max-age=3600
// Не кэшировать (всегда проверять)
Cache-Control: no-cache
// Никогда не сохранять (включая историю)
Cache-Control: no-store
// Клиент проверяет каждый раз через сервер
Cache-Control: must-revalidate
```
### ETag и If-None-Match

```http
// Первый запрос
GET /api/user/123
→ Response:
HTTP/1.1 200 OK
ETag: "abc123"
User: { ... }
// Второй запрос (с ETag)
GET /api/user/123
If-None-Match: "abc123"
→ Response (если не изменилось):
HTTP/1.1 304 Not Modified
(пустое тело)
// Если изменилось:
HTTP/1.1 200 OK
ETag: "def456"
User: { ... }  // обновлённые данные
```
---

## 🍪 Cookies и Сессии

### Как работают Cookies

### Cookie атрибуты

```http
Set-Cookie: sessionId=abc123; 
            Domain=.example.com;   // для всех поддоменов
            Path=/api;              // только для /api/*
            Max-Age=3600;          // срок жизни в секундах
            HttpOnly;              // недоступен из JavaScript
            Secure;                // только по HTTPS
            SameSite=Strict        // защита от CSRF
```
---

## 🔒 HTTPS (HTTP + TLS)

**Что даёт HTTPS:**

- **Шифрование** — данные не может прочитать сниффер
- **Аутентификация сервера** — проверка сертификата
- **Целостность данных** — защита от модификации в пути

**Порт:** 443 (HTTP 80)

---

## 📊 Сравнение версий HTTP

|Характеристика|HTTP/1.1|HTTP/2|HTTP/3|
|---|---|---|---|
|**Формат**|Текстовый|Бинарный|Бинарный|
|**Мультиплексирование**|❌ Нет (Head-of-line blocking)|✅ Да|✅ Да|
|**Server Push**|❌ Нет|✅ Да|✅ Да|
|**Сжатие заголовков**|❌ Нет|✅ HPACK|✅ QPACK|
|**Протокол транспорта**|TCP|TCP|QUIC (UDP)|
|**0-RTT подключения**|❌ Нет|❌ Нет|✅ Да|
|**Шифрование**|⚠️ Опционально (HTTPS)|⚠️ Опционально|✅ Обязательно|

### Пример запроса в разных версиях

```http
// HTTP/1.1 (текстовый, последовательный)
GET /style.css
GET /script.js
GET /image.png
(ждём завершения каждого)
// HTTP/2 (бинарный, мультиплексированный)
Stream 1: GET /style.css
Stream 3: GET /script.js  (одновременно!)
Stream 5: GET /image.png   (одновременно!)
(перемешаны в одном соединении)
```
---

## 🧪 Инструменты для работы с HTTP

### curl (командная строка)

```bash
# GET запрос
curl https://api.example.com/users
# POST с JSON
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
# С заголовками
curl -H "Authorization: Bearer token123" \
     -H "Accept: application/json" \
     https://api.example.com/users/123
# Только заголовки ответа
curl -I https://api.example.com/users/123
# Следовать редиректам
curl -L https://example.com/redirected
# Подробный вывод (включая заголовки)
curl -v https://api.example.com/users
```
### telnet (ручные запросы)

```bash
telnet example.com 80
GET / HTTP/1.1
Host: example.com
(нажать Enter дважды)
```
### В браузере (DevTools)

- **Network Tab** — просмотр всех запросов
- **Headers** — запрос и ответ заголовки
- **Preview/Response** — тело ответа
- **Timing** — временные характеристики

---

## 🎯 Типичные вопросы на собеседовании

### Вопрос 1: В чём разница между PUT и POST?

**Ответ:**

|Характеристика|POST|PUT|
|---|---|---|
|**Идемпотентность**|Нет|Да|
|**URI определяет**|Клиент не знает конечный URI|Клиент знает полный URI|
|**Результат**|Множественные вызовы → множество ресурсов|Один и тот же ресурс каждый раз|

### Вопрос 2: Чем отличается 401 Unauthorized от 403 Forbidden?

**Ответ:**

- **401** — пользователь не аутентифицирован (не предъявил учётные данные). Решение: показать форму логина.

- **403** — пользователь аутентифицирован, но у него нет прав на это действие. Решение: изменить права или ничего не делать.

### Вопрос 3: Что такое Content Negotiation?

**Ответ:** Механизм, позволяющий клиенту и серверу выбрать оптимальный формат данных. Клиент отправляет `Accept` заголовок, сервер выбирает подходящий `Content-Type`.

```http
GET /users/123
Accept: application/json, application/xml;q=0.8
```
### Вопрос 4: Чем отличается 301 от 302 редиректа?

**Ответ:**

- **301 Moved Permanently** — постоянный редирект (кэшируется браузером, поисковые системы передают вес)

- **302 Found** — временный редирект (не кэшируется, запросы продолжают идти на старый URL)

### Вопрос 5: Почему HTTP считается stateless протоколом?

**Ответ:** Каждый запрос обрабатывается независимо, сервер не хранит информацию о предыдущих запросах клиента. Для поддержания состояния используются механизмы поверх HTTP (cookies, сессии, JWT).

---

## 🔗 Связанные заметки

- [[REST-сервисы. Преимущества и недостатки]]
- [[Форматы данных в REST-сервисах]]
- [[HTTP Методы и коды статуса]]
- [[HTTPS и SSL/TLS]]