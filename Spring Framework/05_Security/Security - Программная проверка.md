
**Способ защиты контроллеров через явную проверку прав внутри метода.**
## Определение

Вместо аннотаций или URL-правил — ты сам пишешь код, который проверяет права пользователя и решает, разрешить доступ или нет.
## Базовый пример

```java
@RestController
public class OrderController {
    @GetMapping("/order/{id}")
    public Order getOrder(@PathVariable Long id) {
        
        // Получаем текущего пользователя
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        // Проверяем роль
        boolean isAdmin = auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
        
        if (!isAdmin && !isOwner(id)) {
            throw new AccessDeniedException("No access to order " + id);
        }
        
        return orderService.findById(id);
    }
}
```
## Основные способы получить текущего пользователя

### Способ 1: SecurityContextHolder (статический доступ)

```java
// Полный объект Authentication
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
// Имя пользователя
String username = auth.getName();
// Права
Collection<? extends GrantedAuthority> authorities = auth.getAuthorities();
// UserDetails (если использован)
Object principal = auth.getPrincipal();
if (principal instanceof UserDetails) {
    UserDetails userDetails = (UserDetails) principal;
}
```
### Способ 2: Внедрение в параметр метода

```java
@GetMapping("/profile")
public String getProfile(Authentication authentication) {
    // Spring сам подставит объект из SecurityContextHolder
    return "Hello " + authentication.getName();
}
```
### Способ 3: Через @AuthenticationPrincipal

```java
@GetMapping("/me")
public String getMe(@AuthenticationPrincipal UserDetails userDetails) {
    // Только если principal — это UserDetails
    return "Hello " + userDetails.getUsername();
}
```
### Способ 4: Через Principal (Java стандарт)

```java
@GetMapping("/whoami")
public String whoami(Principal principal) {
    return principal.getName();
}
```
## Утилитарные методы для проверки

### Простые проверки

```java
private boolean hasRole(String role) {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return auth.getAuthorities().stream()
        .anyMatch(a -> a.getAuthority().equals("ROLE_" + role));
}
private boolean hasAuthority(String authority) {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return auth.getAuthorities().stream()
        .anyMatch(a -> a.getAuthority().equals(authority));
}
private String getCurrentUsername() {
    return SecurityContextHolder.getContext().getAuthentication().getName();
}
```
### Сервис-хелпер (лучшая практика)

```java
@Service
public class SecurityService {
    
    public Authentication getAuthentication() {
        return SecurityContextHolder.getContext().getAuthentication();
    }
    
    public String getCurrentUsername() {
        Authentication auth = getAuthentication();
        return auth != null ? auth.getName() : "anonymous";
    }
    
    public boolean hasRole(String role) {
        Authentication auth = getAuthentication();
        return auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_" + role));
    }
    
    public boolean hasAuthority(String authority) {
        Authentication auth = getAuthentication();
        return auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals(authority));
    }
    
    public boolean isAuthenticated() {
        Authentication auth = getAuthentication();
        return auth != null && auth.isAuthenticated() && 
               !(auth.getPrincipal() instanceof String && "anonymousUser".equals(auth.getPrincipal()));
    }
    
    // Сложная бизнес-логика
    public boolean canAccessOrder(Long orderId, Long userId) {
        if (hasRole("ADMIN")) return true;
        if (hasAuthority("MANAGE_OWN_ORDERS") && isOwner(orderId, userId)) return true;
        return false;
    }
}
```
### Использование сервиса в контроллере

```java
@RestController
public class OrderController {
    
    @Autowired
    private SecurityService securityService;
    
    @GetMapping("/order/{id}")
    public Order getOrder(@PathVariable Long id) {
        if (!securityService.canAccessOrder(id, getCurrentUserId())) {
            throw new AccessDeniedException("Access denied");
        }
        return orderService.findById(id);
    }
}
```
## Выбрасывание исключений

```java
// Простой запрет доступа
throw new AccessDeniedException("You don't have permission");
// С кастомным сообщением
throw new AccessDeniedException("User " + username + " cannot access order " + orderId);
// Или вернуть 403 через ResponseEntity
@GetMapping("/sensitive")
public ResponseEntity<?> getSensitive() {
    if (!hasRole("ADMIN")) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
            .body(Map.of("error", "Admin access required"));
    }
    return ResponseEntity.ok("Sensitive data");
}
```
## Когда использовать программную проверку

|Сценарий|Аннотации|Программно|
|---|---|---|
|Простая проверка роли|✅|❌ (избыточно)|
|Проверка владельца ресурса|Сложно (SpEL)|✅ (идеально)|
|Несколько условий с БД|❌|✅|
|Динамические права (из БД)|❌|✅|
|Логирование факта проверки|❌|✅|

## Преимущества

- ✅ Максимальная гибкость (любая бизнес-логика)
- ✅ Можно обращаться к БД
- ✅ Можно логировать каждую проверку
- ✅ Не зависит от аннотаций

## Недостатки

- ❌ Код становится многословным
- ❌ Легко забыть проверить права в новом методе
- ❌ Нет декларативности (не видно сразу, что защищено)

## Связанные понятия

- [[Security - Аннотации (PreAuthorize)]]
- [[Security - URL-конфигурация (HttpSecurity)]]
- [[SecurityContextHolder]]
- [[Authentication (объект)]]
- [[AccessDeniedException]]

## Типичные вопросы на собеседовании

1. Как получить текущего пользователя в контроллере (4 способа)?
2. В чем разница между `@AuthenticationPrincipal` и внедрением `Authentication`?
3. Что хранится в `SecurityContextHolder`?
4. Почему `SecurityContextHolder` использует `ThreadLocal`?
5. Как программно проверить, есть ли у пользователя роль ADMIN?
6. Какое исключение нужно выбросить при запрете доступа?
7. В каких случаях программная проверка лучше аннотаций?