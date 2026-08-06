# Orden recomendado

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

---

## Paso 10

Haz el frontend.

---

# Arquitectura final

```
HTTP Request
      │
      ▼
Controller
      │
      ▼
Service
      │
      ▼
Repository
      │
      ▼
PostgreSQL
```

---

# Lo que buscaría un entrevistador

Cuando abras el proyecto debería verse algo así:

```
src/main/java
│
├── config
│
├── controller
│     └── EmpleadoController
│
├── dto
│     ├── EmpleadoRequestDTO
│     └── EmpleadoResponseDTO
│
├── entity
│     └── Empleado
│
├── exception
│     ├── ResourceNotFoundException
│     └── GlobalExceptionHandler
│
├── repository
│     └── EmpleadoRepository
│
├── service
│     └── EmpleadoService
│
└── RenoxApplication
```

Ese flujo (`Entity → Repository → Service → Controller → DTO → Exceptions → Frontend`) es el más eficiente para una prueba técnica, porque en cualquier momento puedes detenerte y ya tendrás un backend funcional que podrás demostrar.