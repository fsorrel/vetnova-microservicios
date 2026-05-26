

### 1. Autenticación

```bash
cd vetnova-auth-service
mvn spring-boot:run
```

Servicio disponible en:

```text
http://localhost:8081
```

### 2. Soporte y reclamos

```bash
cd vetnova-soporte-service
mvn spring-boot:run
```

Servicio disponible en:

```text
http://localhost:8088
```

### 3. Laboratorio y exámenes

```bash
cd vetnova-laboratorio-service
mvn spring-boot:run
```

Servicio disponible en:

```text
http://localhost:8089
```

## Consola H2 Esto lo estivimos usando caleta en taller de programacion

| Servicio | URL |
|---|---|
| Auth | `http://localhost:8081/h2-console` |
| Soporte | `http://localhost:8088/h2-console` |
| Laboratorio | `http://localhost:8089/h2-console` |

Datos de acceso:

```text
Usuario: sa
Password: dejar vacío
```

## Datos iniciales de prueba

| ID | Nombre | Email | Rol | Contraseña |
|---:|---|---|---|---|
| 1 | Admin VetNova | admin@vetnova.cl | ADMIN_SISTEMA | Admin1234 |
| 2 | Cliente Demo | cliente@vetnova.cl | CLIENTE | Cliente1234 |
| 3 | Recepcionista Demo | recepcion@vetnova.cl | RECEPCIONISTA | Recep1234 |
| 4 | Veterinario Demo | vet@vetnova.cl | VETERINARIO | Vet1234 |

## Endpoints principales

### Microservicio 1: Autenticación e identidad

```text
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout?token={token}
GET    /api/auth/validate?token={token}
GET    /api/usuarios
GET    /api/usuarios/{id}
GET    /api/usuarios/{id}/existe
GET    /api/usuarios/{id}/rol
PATCH  /api/usuarios/{id}/desactivar
PATCH  /api/usuarios/{id}/activar
GET    /api/roles
POST   /api/roles
```

### Microservicio 8: Soporte y reclamos

```text
GET    /api/tickets
POST   /api/tickets
GET    /api/tickets/{id}
PUT    /api/tickets/{id}
POST   /api/tickets/{id}/respuestas
POST   /api/tickets/{id}/derivar
POST   /api/tickets/{id}/escalar
POST   /api/tickets/{id}/cerrar
GET    /api/categorias-ticket
POST   /api/categorias-ticket
```

### Microservicio 9: Laboratorio y exámenes

```text
GET    /api/tipos-examen
POST   /api/tipos-examen
GET    /api/ordenes-examen
POST   /api/ordenes-examen
POST   /api/ordenes-examen/{id}/programar
POST   /api/ordenes-examen/{id}/muestra
POST   /api/ordenes-examen/{id}/procesamiento/iniciar
POST   /api/ordenes-examen/{id}/procesamiento/completar
POST   /api/ordenes-examen/{id}/resultado
POST   /api/ordenes-examen/{id}/cancelar
```


Login de usuario administrador:

```http
POST http://localhost:8081/api/auth/login
```

```json
{
  "email": "admin@vetnova.cl",
  "password": "Admin1234"
}
```

Crear ticket de soporte:

```http
POST http://localhost:8088/api/tickets
```

```json
{
  "clienteId": 2,
  "motivo": "Consulta por atención",
  "descripcion": "Cliente solicita revisión de información asociada a una atención veterinaria.",
  "categoriaId": 1,
  "prioridad": "MEDIA",
  "sucursal": "Chillán"
}
```

Crear orden de examen:

```http
POST http://localhost:8089/api/ordenes-examen
```

```json
{
  "mascotaId": 1,
  "veterinarioId": 4,
  "recepcionistaId": 3,
  "tipoExamenId": 1,
  "descripcion": "Solicitud de hemograma general para control preventivo.",
  "sucursal": "Chillán"
}
```
