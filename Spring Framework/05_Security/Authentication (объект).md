**Главный объект [[Spring Security]]**, хранящий всю информацию о пользователе в рамках одного запроса/сессии.
## Где живёт?
В `SecurityContextHolder.getContext().setAuthentication(...)` — привязан к текущему потоку через `ThreadLocal`.
## Интерфейс (основные методы)
```java
public interface Authentication extends Principal, Serializable {
    Object getPrincipal();        // кто? (UserDetails / String)
    Object getCredentials();      // пароль/токен (после успеха = null)
    Collection<? extends GrantedAuthority> getAuthorities(); // права
    boolean isAuthenticated();    // прошёл ли аутентификацию?
    void setAuthenticated(boolean isAuthenticated);
    String getName();             // имя пользователя
}
```
## Жизненный цикл

| Этап                  | Состояние `authenticated`  | `credentials` |
| --------------------- | -------------------------- | ------------- |
| До аутентификации     | `false`                    | пароль (raw)  |
| Процесс проверки      | `false`                    | пароль        |
| После успеха          | `true`                     | `null`        |
| В течение сессии      | `true`                     | `null`        |
| После выхода/таймаута | объект удалён из контекста |               |

## Почему `credentials` становится `null`?

> [!warning] Безопасность  
> Пароль больше не нужен после проверки. Хранить его в сессии опасно — это потенциальная уязвимость.

## Типичная реализация: `UsernamePasswordAuthenticationToken`

```java
// ДО аутентификации
var token = new UsernamePasswordAuthenticationToken("user", "password");
// authenticated = false
// ПОСЛЕ успешной аутентификации
// создаётся НОВЫЙ объект с authenticated = true, credentials = null
```
## Важные методы

|Метод|Возвращает|
|---|---|
|`getName()`|имя пользователя (обычно `principal.toString()`)|
|`getPrincipal()`|`UserDetails` (чаще всего) или `String`|
|`getAuthorities()`|коллекция `GrantedAuthority`|

## Связанные понятия

- [[Principal]]
- [[GrantedAuthority]]
- [[SecurityContextHolder]]
- [[UserDetails]]

## Типичные вопросы на собеседовании

1. Где хранится объект `Authentication`?
2. Почему после успешной аутентификации `credentials = null`?
3. Какие методы есть у интерфейса `Authentication`?
4. Как получить объект `Authentication` в контроллере?
5. В чем разница между `getName()` и `getPrincipal()`?