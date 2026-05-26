**Интерфейс** [[Spring Security]], представляющий **пользователя системы** — его учётные данные, права, статус аккаунта.

## Место в архитектуре

```text
Spring Security  
│  
├── UserDetails (интерфейс пользователя)  
├── UserDetailsService (интерфейс для загрузки UserDetails)  
└── Authentication (содержит UserDetails в getPrincipal())
```


## Интерфейс (все методы)

```java
public interface UserDetails extends Principal {
    Collection<? extends GrantedAuthority> getAuthorities(); // права/роли
    String getPassword(); // пароль (зашифрованный)
    String getUsername(); // логин
    
    // Статусы аккаунта (4 метода)
    boolean isAccountNonExpired();      // не просрочен?
    boolean isAccountNonLocked();       // не заблокирован?
    boolean isCredentialsNonExpired();  // пароль не просрочен?
    boolean isEnabled();                // активен?
}
```
## Зачем нужен этот интерфейс?

Spring Security **не работает напрямую с твоими сущностями из БД** (`User`, `Employee`). Вместо этого:

1. Ты создаёшь класс, который реализует `UserDetails`
2. Заполняешь его данными из своей сущности
3. Spring Security использует этот объект для:
    - Аутентификации (сравнение паролей)
    - Авторизации (проверка прав)
    - Управления сессией

## Пример реализации (своя сущность User из БД)

```java
@Entity
public class User {
    @Id
    private Long id;
    private String login;
    private String passwordHash;
    private boolean active;
    private String role;  // "ROLE_ADMIN"
}
// Адаптер для Spring Security
public class SecurityUser implements UserDetails {
    private final User user;
    
    public SecurityUser(User user) {
        this.user = user;
    }
    
    @Override
    public String getUsername() {
        return user.getLogin();
    }
    
    @Override
    public String getPassword() {
        return user.getPasswordHash();
    }
    
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(user.getRole()));
    }
    
    @Override
    public boolean isAccountNonExpired() { return true; }
    
    @Override
    public boolean isAccountNonLocked() { return true; }
    
    @Override
    public boolean isCredentialsNonExpired() { return true; }
    
    @Override
    public boolean isEnabled() { return user.isActive(); }
}
```
## Встроенные реализации

### 1. `User` (класс, а не интерфейс)

```java
UserDetails user = User.builder()
    .username("john")
    .password("{bcrypt}$2a$10$...")  // зашифрованный
    .roles("ADMIN", "USER")            // автоматически добавит ROLE_
    .authorities("READ", "WRITE")      // без префикса
    .accountExpired(false)
    .accountLocked(false)
    .disabled(false)
    .build();
```
### 2. `UserBuilder` (через статические методы)

```java
UserDetails user = User.withDefaultPasswordEncoder()
    .username("john")
    .password("password")
    .roles("USER")
    .build();
```
> [!warning]  
> `withDefaultPasswordEncoder()` — только для прототипов! В продакшене используй `PasswordEncoder` отдельно.

## Как Spring использует UserDetails?

```text
1. Пользователь вводит логин/пароль
         ↓
2. UserDetailsService.loadUserByUsername(login)
         ↓
3. Возвращает UserDetails (с зашифрованным паролем)
         ↓
4. PasswordEncoder сравнивает:
   пароль из формы (raw) vs UserDetails.getPassword()
         ↓
5. При успехе → создаётся Authentication
   с principal = UserDetails
```
## Что находится в `Authentication.getPrincipal()`?

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
Object principal = auth.getPrincipal();  // это UserDetails!
if (principal instanceof UserDetails) {
    String username = ((UserDetails) principal).getUsername();
}
```
## UserDetails vs Principal

|Аспект|Principal|UserDetails|
|---|---|---|
|Пакет|`java.security`|`org.springframework.security.core`|
|Методы|только `getName()`|+ `getPassword()`, `getAuthorities()`, статусы|
|Использование|базовый Java-интерфейс|стандарт Spring Security|

## UserDetails vs UserDetailsService

|Интерфейс|Назначение|
|---|---|
|`UserDetails`|Хранит **данные одного пользователя**|
|`UserDetailsService`|Загружает `UserDetails` **по логину** (обычно из БД)|

## Пример UserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) 
            throws UsernameNotFoundException {
        User user = userRepository.findByLogin(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
        return new SecurityUser(user);  // твоя реализация UserDetails
    }
}
```
## Важные нюансы для собеседования

> [!note]  
> Пароль в `UserDetails` всегда должен быть **зашифрованным**. Spring никогда не хранит raw-пароль.

> [!warning]  
> Методы статусов (`isAccountNonLocked` и др.) позволяют отклонить аутентификацию без выбрасывания исключений — Spring выдаст соответствующее сообщение.

> [!tip]  
> Если не нужны эти статусы — просто возвращай `true`.

## Связанные понятия

- [[Authentication (объект)]]
- [[Principal]]
- [[GrantedAuthority]]
- [[UserDetailsService]]
- [[PasswordEncoder]]

## Типичные вопросы на собеседовании

1. Какие методы есть в интерфейсе `UserDetails`?
2. Зачем нужен `UserDetails`, если у меня уже есть своя сущность `User`?
3. Где в Spring Security хранится зашифрованный пароль пользователя?
4. Что вернёт `Authentication.getPrincipal()` после успешной аутентификации?
5. Чем отличается `UserDetails` от `Principal`?
6. Что произойдёт, если `isAccountNonLocked()` вернёт `false`?
7. Как связаны `UserDetails` и `UserDetailsService`?
8. Можно ли использовать `UserDetails` без `UserDetailsService`? (спойлер: да, например, `InMemoryUserDetailsManager`)