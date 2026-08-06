# Prueba Técnica #2 - Sistema de Gestión de Libros

**Duración:** 2 horas

## Objetivo

Desarrolla una aplicación para administrar una biblioteca.

La aplicación permitirá registrar libros, autores y realizar préstamos de libros.

Se debe implementar un backend con **Spring Boot**, una base de datos **PostgreSQL** y un frontend sencillo en **React**.

---

# Requisitos funcionales

## Autor

Cada autor tiene:

- id
- nombre
- nacionalidad

Un autor puede tener varios libros.

---

## Libro

Cada libro tiene:

- id
- titulo
- isbn
- añoPublicacion
- disponible (boolean)
- autor

Cada libro pertenece a un único autor.

---

## Préstamo

Cada préstamo tiene:

- id
- nombreCliente
- fechaPrestamo
- fechaDevolucion
- libro

Un libro solo puede tener un préstamo activo a la vez.

---

# Relaciones

```
Autor
 1
 |
 |------< Libro
            1
            |
            |------< Prestamo
```

---

# Backend

Implementa los siguientes endpoints.

## Autor

```
GET     /autores

GET     /autores/{id}

POST    /autores

PUT     /autores/{id}

DELETE  /autores/{id}
```

---

## Libro

```
GET     /libros

GET     /libros/{id}

POST    /libros

PUT     /libros/{id}

DELETE  /libros/{id}
```

---

## Préstamos

```
GET     /prestamos

POST    /prestamos

PUT     /prestamos/{id}/devolver
```

---

# Reglas de negocio

## Crear libro

El autor debe existir.

Si no existe:

```
404
Autor no encontrado
```

---

## ISBN

Debe ser único.

---

## Registrar préstamo

Solo puede prestarse un libro que esté disponible.

Cuando un libro se presta:

```
disponible = false
```

---

## Devolver libro

Cuando un préstamo se marca como devuelto:

```
fechaDevolucion = hoy
```

y

```
disponible = true
```

---

## Eliminar autor

No puede eliminarse un autor que tenga libros registrados.

Responder:

```
409 Conflict
```

---

# Validaciones

Autor

- nombre obligatorio

Libro

- titulo obligatorio
- isbn obligatorio
- año mayor que 1900

Préstamo

- nombreCliente obligatorio

---

# Frontend

No necesitas hacer tres páginas.

Con una sola basta.

Debe permitir:

## Libros

Mostrar

```
Título

Autor

ISBN

Disponible

Editar

Eliminar
```

---

## Formulario

Registrar libro.

El autor debe seleccionarse desde un `<select>`.

---

## Préstamos

Mostrar únicamente los libros disponibles en otro `<select>`.

Botón

```
Prestar
```

---

## Lista de préstamos

Mostrar

```
Cliente

Libro

Fecha préstamo

Fecha devolución

Estado
```

Si el préstamo sigue activo:

```
Botón

Devolver
```