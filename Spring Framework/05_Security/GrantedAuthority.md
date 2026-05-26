**Самый простой интерфейс Spring Security** — представляет одно право или роль пользователя.
## Интерфейс
```java
public interface GrantedAuthority extends Serializable {
    String getAuthority();  // например: "ROLE_ADMIN", "READ_PRIVILEGES"
}
```
## Роли vs Права (важно для собеседования!)

|Термин|Префикс|Пример|Проверка в аннотации|
|---|---|---|---|
|**Роль (Role)**|`ROLE_`|`ROLE_ADMIN`, `ROLE_USER`|`hasRole('ADMIN')`|
|**Право (Authority)**|без префикса|`READ`, `WRITE`, `DELETE`|`hasAuthority('READ')`|

> 🧠 **Под капотом `hasRole('ADMIN')`** → превращается в `hasAuthority('ROLE_ADMIN')` — просто добавляется префикс.

## Пример создания

```java

// Через SimpleGrantedAuthority (основная реализация)
List<GrantedAuthority> authorities = List.of(
    new SimpleGrantedAuthority("ROLE_ADMIN"),
    new SimpleGrantedAuthority("ROLE_USER"),
    new SimpleGrantedAuthority("WRITE_PRIVILEGE")
);
```
## Где хранятся?

Внутри объекта `Authentication`:

```text
Authentication
    └── getAuthorities()
        └── Collection<? extends GrantedAuthority>
            ├── "ROLE_ADMIN"
            ├── "ROLE_USER"  
            └── "READ_PRIVILEGE"
```
## Как проверить права в коде?

### Через аннотации (рекомендуется)

```java
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasAuthority('WRITE_PRIVILEGE')")
@PreAuthorize("hasAnyRole('USER', 'ADMIN')")
```
### Программно

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
boolean isAdmin = auth.getAuthorities().stream()
    .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
```
## Производительность

> [!note]  
> `SimpleGrantedAuthority` переопределяет `equals()` и `hashCode()` — можно безопасно использовать в `Set` и для сравнения.

## Связанные понятия

- [[Authentication (объект)]]
- [[Principal]]
- [[UserDetails]]
- [[@PreAuthorize]]

## Типичные вопросы на собеседовании

1. В чем разница между `hasRole` и `hasAuthority`?
2. Какой префикс добавляется к ролям?
3. Что вернёт `getAuthority()` для роли `ADMIN`?
4. Какая основная реализация `GrantedAuthority`?
5. Можно ли хранить права в `Set`?
6. Как получить все права пользователя в контроллере?