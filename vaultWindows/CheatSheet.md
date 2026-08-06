``` java
spring.datasource.url=jdbc:postgresql://localhost:5432/empresa
spring.datasource.username=postgres
spring.datasource.password=123456789
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

- @Valid
    
- @NotNull
    
- @NotBlank
    
- @Email
    
- @Size
    
- @Positive
    
- @Min
    
- @Max
    
- @Pattern

```
@ResponseStatus(HttpStatus.NOT_FOUND)
public class RecursoNoEncontradoException extends RuntimeException{
    public RecursoNoEncontradoException(String message){
        super(message);
    }
}
```

- RuntimeException → excepción personalizada
    
- @ResponseStatus → código HTTP
    

Comunes:

- ResourceNotFoundException →404
    
- IllegalArgumentException →400
    
- MethodArgumentNotValidException →validación
    
- DataIntegrityViolationException →restricciones BD
    
- HttpMessageNotReadableException →JSON inválido
    
- RuntimeException →genérica
## Estructura de Carpetas
## 1. Entity 

Empieza por la entidad, ya que representa la tabla de la base de datos.

```
entity/
    Empleado.java
```

Aquí van:

- `@Entity`
- `@Table`
- `@Id`
- `@GeneratedValue`
- atributos
- relaciones (`@OneToMany`, etc., si existen)

Ejemplo:

``` java
@Entity
@Table(name = "empleados")
public class Empleado {
    ...
}
```

---
# 2. Repository 

No veo la carpeta `repository` en tu lista. Es imprescindible para Spring Data JPA.

```
repository/
    EmpleadoRepository.java
```

Aquí solo va:

```
public interface EmpleadoRepository
        extends JpaRepository<Empleado, Long> {
}
```


# 3. DTO

Aquí defines los objetos que viajarán por la API.

Por ejemplo:

```
dto/

EmpleadoRequestDTO

EmpleadoResponseDTO
```

Request:

```
public class EmpleadoRequestDTO {

    @NotBlank
    private String nombre;

    @Email
    private String email;

}
```
# 4. Service

Aquí va toda la lógica.

Nunca pongas lógica en el Controller.

Debe tener métodos como:

```
crear()

listar()

buscar()

actualizar()

eliminar()
```

Ejemplo

```
@Service
public class EmpleadoService {

}
```

# 5. Controller

Aquí únicamente recibes la petición HTTP y llamas al Service.

Ejemplo

```
@GetMapping
```

↓

```
service.listar();
```

↓

```
return ResponseEntity.ok(...);
```

No debería haber consultas al repositorio directamente.


# 6. Exception

Aquí van tus excepciones personalizadas.

Por ejemplo

```
ResourceNotFoundException

EmailAlreadyExistsException
```

Y un manejador global

```
GlobalExceptionHandler
```

Con

```
@RestControllerAdvice
```

# 7. Config

Aquí van configuraciones.

Por ejemplo

- CORS
- Swagger
- Beans
- Security (si existiera)

Para un CRUD sencillo probablemente solo necesites:

```
CorsConfig.java
```

# 8. Model

Aquí depende de cómo organices el proyecto.

En muchos proyectos **no existe**.

Generalmente:

- **entity** = modelo persistente (JPA).
- **model** = modelos de negocio que no son tablas.

Si ya tienes `entity`, probablemente **no necesites `model`**.


# Dependencias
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

# Flujo

## Paso 1

Configura la conexión a PostgreSQL.

Comprueba que la aplicación inicia.

---

## Paso 2

Crea la Entity.

"Cuendo la cree, debo iniciar la app para ver si se crea la tabla"

---

## Paso 3

Levanta la aplicación.

Verifica que Hibernate cree la tabla.

---

## Paso 4

Crea el Repository.

---

## Paso 5

Haz el Service.

Implementa:

```
findAll()

findById()

save()

update()

delete()
```

---

## Paso 6

Haz el Controller.

Prueba todos los endpoints con Postman.

---

## Paso 7

Agrega DTO.

Haz que el Controller reciba DTO y no Entities directamente.

---

## Paso 8

Agrega validaciones.

```
@NotBlank

@Email

@Positive

@Valid
```

---

## Paso 9

Agrega manejo de excepciones.


# React

```
npx create-react-app frontend
npm install axios
npm install bootstrap react-bootstrap
```

Eliminar:

- App.test.js
    
- setupTests.js
    
- logo.svg
    
- reportWebVitals.js
    

Importar CSS

```
import 'bootstrap/dist/css/bootstrap.min.css';
```

# Axios

```jsx
import axios from "axios";

// GET
const r=await axios.get("/api/empleados");

// GET BY ID
const r2=await axios.get(`/api/empleados/${id}`);

// POST
await axios.post("/api/empleados",empleado);

// PUT
await axios.put(`/api/empleados/${id}`,empleado);

// DELETE
await axios.delete(`/api/empleados/${id}`);
```

```jsx
  import axios from 'axios';
import { useState, useEffect } from 'react';
import { Container, Table, Button, Alert, Spinner, Badge } from 'react-bootstrap';
  
  const [empleados, setEmpleados] = useState([]);
  const [cargando, setCargando] = useState(true);
  const [error, setError] = useState(null);

  const obtenerEmpleados = async () => {
    try {
      setCargando(true);
      // ✅ CORREGIDO: Agregué /api/ a la URL
      const respuesta = await axios.get('http://localhost:8080/api/empleados');
      setEmpleados(respuesta.data);
      setError(null);
    } catch (err) {
      // ✅ Mejor mensaje de error
      setError(`Error al obtener los empleados: ${err.message}`);
      console.error('Error:', err);
    } finally {
      setCargando(false);
    }
  }
  
  
  
```


# Clases CSS de Bootstrap más comunes

## Márgenes

```
mt-3
mb-3
ms-3
me-3
mx-auto
```

Ejemplo

```
<div className="mt-3 mb-4">
```

---

## Padding

```
p-3
pt-2
pb-4
px-5
py-3
```

---

## Flex

```
d-flex
justify-content-center
justify-content-between
align-items-center
```

Ejemplo

```
<div className="d-flex justify-content-between">
```

---

## Texto

```
text-center
text-start
text-end
text-primary
text-danger
text-success
text-warning
```

---

## Colores

```
bg-primary
bg-success
bg-danger
bg-warning
bg-dark
bg-light
```

---

## Tamaño

```
w-100
h-100
```

---

## Bordes

```
rounded
rounded-circle
border
border-0
```

---

## Sombras

```
shadow
shadow-sm
shadow-lg
```


# Spinner
<Spinner animation="border" />
```jsx
<Spinner animation="border" />
```
<Spinner animation="grow" /> 
## Table

```
<Table striped bordered hover responsive>
```

Props más usadas

- `striped`
- `bordered`
- `hover`
- `responsive`
- `dark`
- `size="sm"`

---

## Form.Control

```
<Form.Control
    type="text"
    placeholder="Nombre"
/>
```

Tipos comunes

- text
- email
- password
- number
- date