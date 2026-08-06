# 1. Entity 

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


# React


