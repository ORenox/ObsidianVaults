
## 1. **Spring Web**
**¿Qué es?**  
Es el módulo que te permite construir aplicaciones web y RESTful APIs. Incluye el framework **Spring MVC** y el servidor embebido **Tomcat** (por defecto).

- Maneja peticiones HTTP a través de controladores (`@RestController`, `@Controller`).
    
- Soporta la inyección de dependencias en los controladores.
    
- Ofrece anotaciones como `@GetMapping`, `@PostMapping`, `@RequestBody`, `@PathVariable`, etc.
    
- Permite devolver respuestas en JSON/XML gracias a la serialización automática con Jackson.


```java
@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {
    @GetMapping
    public List<Usuario> listar() {
        return usuarioService.findAll();
    }
```

## 2. **Spring Data JPA**
Es un módulo que abstrae el acceso a bases de datos relacionales usando el estándar **JPA** (Java Persistence API). Implementa el patrón **Repository** para reducir drásticamente el código boilerplate (CRUD, paginación, ordenamiento).

- Te permite definir interfaces que extienden `JpaRepository` y Spring implementa automáticamente los métodos.
    
- Maneja el mapeo objeto-relacional (ORM) con anotaciones como `@Entity`, `@Id`, `@OneToMany`, etc.
    
- Soporta consultas derivadas del nombre del método (`findByNombre`, `findByEmailAndActivo`).
    
- Permite consultas nativas o JPQL con `@Query`.

```java
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {
    List<Usuario> findByNombreContainingIgnoreCase(String nombre);
}
```

Con `JpaRepository` ya tienes implementados:

- `findAll()`
- `findById()`
- `save()`
- `deleteById()`
- `existsById()`
- `count()`

No hace falta declararlos.

## 3. **PostgreSQL Driver**

Es el driver JDBC que permite a tu aplicación comunicarse con una base de datos **PostgreSQL**.

- Proporciona la implementación del contrato JDBC para PostgreSQL.
    
- Se configura automáticamente con Spring Boot usando propiedades en `application.properties` o `application.yml`.
    
- Permite usar todas las características de PostgreSQL (índices, JSONB, particionamiento, etc.).

```
spring.datasource.url=jdbc:postgresql://localhost:5432/mibd
spring.datasource.username=postgres
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

## 4. **Validation**

Es el módulo de **Jakarta Bean Validation** (antes javax.validation) que te permite validar datos de entrada de forma declarativa usando anotaciones.

- Valida automáticamente objetos en controladores con `@Valid` o `@Validated`.
    
- Ofrece anotaciones comunes: `@NotNull`, `@Size`, `@Email`, `@Min`, `@Max`, `@Pattern`, etc.
    
- Puedes crear validadores personalizados.
    
- Se integra con Spring para capturar errores y devolver respuestas claras (usando `BindingResult` o `@ControllerAdvice`).
```JAVA
public class UsuarioRequest {
    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 3, max = 50)
    private String nombre;
    
    @Email
    @NotBlank
    private String email;
}
@PostMapping
public ResponseEntity<?> crear(@Valid @RequestBody UsuarioRequest request) {
    // Si falla la validación, Spring lanza MethodArgumentNotValidException
}
```

## 5. **Lombok (opcional, pero recomendado)**

Es una biblioteca que reduce código repetitivo (getters, setters, constructores, toString, etc.) mediante anotaciones que se procesan en tiempo de compilación.

- `@Data`: genera getters, setters, equals, hashCode y toString.
    
- `@NoArgsConstructor`, `@AllArgsConstructor`: constructores.
    
- `@Builder`: patrón builder.
    
- `@Slf4j`: inyecta un logger automáticamente.
```JAVA
@Entity
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Usuario {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;
    private String email;
}
```

## 6. **Spring Boot DevTools (opcional, facilita el desarrollo)**

Es un conjunto de herramientas para agilizar el desarrollo en entornos locales.

- **Reinicio automático:** cuando detecta cambios en el classpath, reinicia la aplicación automáticamente (sin necesidad de detener y ejecutar manualmente).
    
- **LiveReload:** refresca automáticamente el navegador cuando cambias recursos estáticos (HTML, CSS, JS).
    
- Configuraciones predeterminadas para desarrollo (como desactivar cachés de Thymeleaf).
    
- Se desactiva automáticamente en producción (no afecta al rendimiento).

```JAVA
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```

Flujo típico en tu aplicación:

1. **Spring Web** recibe una petición HTTP → la enruta a un controlador.
    
2. El controlador recibe un objeto con `@Valid` → **Validation** valida los datos.
    
3. Si es válido, el controlador llama al **Service** que usa **Spring Data JPA** para guardar/consultar en la BD.
    
4. **Spring Data JPA** traduce las operaciones a SQL y usa el **PostgreSQL Driver** para ejecutarlas.
    
5. **Lombok** reduce el boilerplate en tus entidades y DTOs.
    
6. **DevTools** reinicia la app automáticamente cuando haces cambios en el código.