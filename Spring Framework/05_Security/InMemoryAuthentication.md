**Способ хранения пользователей в оперативной памяти приложения.**
## Определение

InMemoryAuthentication — это **источник данных пользователей** (логины, пароли, роли/права), который хранится в RAM. При перезапуске приложения все учётные записи теряются.
## В двух словах

Где живут пользователи? → В памяти (RAM)  
Когда исчезают? → При перезапуске сервера  
Для чего нужен? → Для тестов, прототипов, быстрого старта

## Как выглядит в коде
### Минимальная конфигурация
```java
@Bean
public UserDetailsService userDetailsService() {
    UserDetails user = User.builder()
        .username("user")
        .password("{noop}password")  // {noop} = без шифрования
        .roles("USER")
        .build();
    
    return new InMemoryUserDetailsManager(user);
}
```
### С несколькими пользователями

```java

@Bean
public UserDetailsService userDetailsService() {
    UserDetails admin = User.builder()
        .username("admin")
        .password("{bcrypt}$2a$10$...")  // зашифрованный пароль
        .roles("ADMIN", "USER")
        .build();
    
    UserDetails user = User.builder()
        .username("user")
        .password("{bcrypt}$2a$10$...")
        .roles("USER")
        .build();
    
    return new InMemoryUserDetailsManager(admin, user);
}
```
## Под капотом

`InMemoryUserDetailsManager` внутри использует `Map`:

```java
public class InMemoryUserDetailsManager implements UserDetailsManager {
    // Внутреннее хранилище
    private final Map<String, MutableUserDetails> users = new ConcurrentHashMap<>();
    
    @Override
    public UserDetails loadUserByUsername(String username) {
        UserDetails user = users.get(username);
        if (user == null) {
            throw new UsernameNotFoundException(username);
        }
        return user;
    }
}
```
## Когда использовать?

|Сценарий|Использовать?|
|---|---|
|Разработка и локальное тестирование|✅ Да (быстро и просто)|
|Демо-прототип|✅ Да|
|Unit-тесты|✅ Да (вместе с `@WithMockUser`)|
|Продакшен (реальное приложение)|❌ Нет (данные пропадут при перезапуске)|

## Сравнение с другими способами хранения

|Способ хранения|Класс в Spring|Где хранятся данные|
|---|---|---|
|**InMemory**|`InMemoryUserDetailsManager`|RAM (оперативная память)|
|JDBC (база данных)|`JdbcUserDetailsManager`|Реляционная БД (PostgreSQL, MySQL)|
|LDAP|`LdapUserDetailsManager`|LDAP-сервер|
|Кастомный|своя реализация `UserDetailsService`|Любое место (API, файл, NoSQL)|

## Преимущества

- ✅ Простая настройка (не нужно подключать БД)
- ✅ Быстрый доступ (данные в памяти)
- ✅ Идеально для тестов и прототипов

## Недостатки

- ❌ При перезапуске приложения данные теряются
- ❌ Нельзя изменить пользователей на лету без перекомпиляции
- ❌ Не подходит для продакшена (кроме тривиальных случаев)
- ❌ Данные занимают оперативную память

## Важные нюансы

> [!warning]  
> В продакшене никогда не храни реальных пользователей в памяти! Используй базу данных.

> [!note]  
> `{noop}` в пароле означает NoOpPasswordEncoder — не шифрует пароль. Только для разработки!

## Связанные понятия

- [[UserDetails]]
- [[UserDetailsService]]
- [[BasicAuthentication]]
- [[PasswordEncoder]]

## Типичные вопросы на собеседовании

1. Где хранятся пользователи при `InMemoryAuthentication`?
2. Что происходит с пользователями при перезапуске приложения?
3. Какой класс используется под капотом?
4. В каких случаях используют `InMemoryAuthentication` в продакшене?
5. Чем отличается от `JdbcUserDetailsManager`?
6. Как добавить пользователя в InMemory хранилище программно?