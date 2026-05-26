**Базовый интерфейс Java** (из пакета `java.security`). Означает **«учётную запись»** — абстрактное представление субъекта (пользователя, системы, сервиса).
## Место в иерархии Spring Security

Principal (java.security)  
↑  
[[Authentication (объект)|Authentication]] (org.springframework.security.core)  
↑  
UsernamePasswordAuthenticationToken (конкретная реализация)

## В контексте Spring Security

- [[Authentication (объект)|Authentication]] **расширяет** `Principal`
- Объект аутентификации **сам является Principal**
- Метод `getPrincipal()` возвращает конкретную реализацию

## Что может вернуть `getPrincipal()`?
| Тип | Когда используется |
|-----|---------------------|
| `UserDetails` | **Самый частый случай** — кастомный пользователь из БД |
| `String` | Простая аутентификация (`InMemoryAuthentication`) |
| `null` | Пользователь не аутентифицирован |
| Другой `Principal` | При интеграции с другими security-фреймворками |
## Пример получения в коде
```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
Object principal = auth.getPrincipal();
if (principal instanceof UserDetails) {
    String username = ((UserDetails) principal).getUsername();
    // работа с UserDetails
} else if (principal instanceof String) {
    String username = (String) principal;
}
```
## Важные нюансы

> [!note]  
> `auth.getName()` обычно делегирует `principal.toString()` — удобно для получения имени пользователя без проверки типа.

> [!warning]  
> Не путайте `Principal` (интерфейс Java) и `UserDetails` (интерфейс Spring). `UserDetails` расширяет `Principal` и добавляет методы: `getPassword()`, `getAuthorities()`, `isAccountNonExpired()` и т.д.

## Связанные понятия

- [[Authentication (объект)]]
- [[GrantedAuthority]]
- [[UserDetails]]

## Типичные вопросы на собеседовании

1. Из какого пакета приходит интерфейс `Principal`?
2. Что возвращает метод `getPrincipal()`?
3. Чем отличается `Principal` от `UserDetails`?
4. Можно ли сохранить в `Principal` кастомный объект?
5. Почему `Authentication` расширяет `Principal`?