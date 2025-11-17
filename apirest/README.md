No puedo generar un archivo directamente, pero aquí tienes el **texto completo y listo** para que lo copies y lo pegues en tu archivo `README.md`.

Simplemente copia todo el contenido del bloque de código de abajo.

````markdown
# API REST - PC Shop

Bienvenido a la documentación de la API REST para el sistema de PC Shop. Esta API proporciona acceso programático a todas las funcionalidades del sistema de inventario y ventas.

## 🚀 URL Base

Todas las URLs de los endpoints comienzan con el siguiente prefijo:
`http://localhost:8000/apirest/`

---

## 🔐 Autenticación

La API utiliza **JWT (JSON Web Tokens)** para la autenticación. Todos los endpoints (excepto registro y login) requieren un token de acceso.

### 1. Registrar un Nuevo Usuario

```bash
POST /apirest/auth/register/
````

**Cuerpo (JSON):**

```json
{
    "username": "nuevo_usuario",
    "password": "contraseña123",
    "password_confirm": "contraseña123",
    "email": "usuario@email.com",
    "first_name": "Nombre",
    "last_name": "Apellido"
}
```

### 2\. Obtener Token (Login)

```bash
POST /apirest/auth/login/
```

**Cuerpo (JSON):**

```json
{
    "username": "tu_usuario",
    "password": "tu_contraseña"
}
```

**Respuesta (JSON):**

```json
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

### 3\. Usar el Token de Acceso

Debes incluir el token `access` en el *header* de todas las peticiones protegidas:

`Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...`

### 4\. Renovar Token de Acceso

```bash
POST /apirest/auth/refresh/
```

**Cuerpo (JSON):**

```json
{
    "refresh": "tu_token_de_refresco"
}
```

-----

## 📖 Referencia de Endpoints

### 👤 Usuarios

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/usuarios/` | Lista todos los usuarios. |
| `GET` | `/apirest/usuarios/{id}/` | Obtiene un usuario específico. |

### 📦 Inventario

#### Marcas

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/marcas/` | Lista todas las marcas. |
| `POST` | `/apirest/marcas/` | Crea una nueva marca. |
| `GET` | `/apirest/marcas/{id}/` | Obtiene una marca específica. |
| `PUT` | `/apirest/marcas/{id}/` | Actualiza una marca específica. |
| `DELETE` | `/apirest/marcas/{id}/` | Elimina una marca específica. |
| `GET` | `/apirest/marcas/{id}/productos/` | Lista los productos de una marca. |

#### Proveedores

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/proveedores/` | Lista todos los proveedores. |
| `POST` | `/apirest/proveedores/` | Crea un nuevo proveedor. |
| `GET` | `/apirest/proveedores/{id}/` | Obtiene un proveedor específico. |
| `PUT` | `/apirest/proveedores/{id}/` | Actualiza un proveedor específico. |
| `DELETE` | `/apirest/proveedores/{id}/` | Elimina un proveedor específico. |
| `GET` | `/apirest/proveedores/{id}/productos/`| Lista los productos de un proveedor. |

#### Categorías

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/categorias/` | Lista todas las categorías. |
| `POST` | `/apirest/categorias/` | Crea una nueva categoría. |
| `GET` | `/apirest/categorias/{id}/` | Obtiene una categoría específica. |
| `PUT` | `/apirest/categorias/{id}/` | Actualiza una categoría específica. |
| `DELETE` | `/apirest/categorias/{id}/` | Elimina una categoría específica. |
| `GET` | `/apirest/categorias/{id}/productos/`| Lista los productos de una categoría. |

#### Productos

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/productos/` | Lista todos los productos. |
| `POST` | `/apirest/productos/` | Crea un nuevo producto. |
| `GET` | `/apirest/productos/{id}/` | Obtiene un producto específico. |
| `PUT` | `/apirest/productos/{id}/` | Actualiza un producto específico. |
| `DELETE` | `/apirest/productos/{id}/` | Elimina un producto específico. |
| `GET` | `/apirest/productos/estadisticas/` | Obtiene estadísticas de productos. |

### 💰 Ventas

#### Clientes

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/clientes/` | Lista todos los clientes. |
| `POST` | `/apirest/clientes/` | Crea un nuevo cliente. |
| `GET` | `/apirest/clientes/{id}/` | Obtiene un cliente específico. |
| `PUT` | `/apirest/clientes/{id}/` | Actualiza un cliente específico. |
| `DELETE` | `/apirest/clientes/{id}/` | Elimina un cliente específico. |
| `GET` | `/apirest/clientes/{id}/compras/` | Lista las compras de un cliente. |

#### Ventas

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/ventas/` | Lista todas las ventas. |
| `POST` | `/apirest/ventas/` | Crea una nueva venta. |
| `GET` | `/apirest/ventas/{id}/` | Obtiene una venta específica. |
| `PUT` | `/apirest/ventas/{id}/` | Actualiza una venta específica. |
| `DELETE` | `/apirest/ventas/{id}/` | Elimina una venta específica. |
| `GET` | `/apirest/ventas/estadisticas/` | Obtiene estadísticas de ventas. |

#### Detalles de Venta

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/apirest/detalle-ventas/` | Lista todos los detalles de venta. |
| `POST` | `/apirest/detalle-ventas/` | Crea un nuevo detalle de venta. |
| `GET` | `/apirest/detalle-ventas/{id}/` | Obtiene un detalle específico. |
| `PUT` | `/apirest/detalle-ventas/{id}/` | Actualiza un detalle específico. |
| `DELETE` | `/apirest/detalle-ventas/{id}/` | Elimina un detalle específico. |

-----

## 🔍 Búsquedas y Filtros (Query Parameters)

Añade estos parámetros al final de las URLs de listado (ej. `/apirest/productos/?search=laptop`).

| Endpoint | Parámetro | Descripción |
| :--- | :--- | :--- |
| **Productos** | `?search=texto` | Busca en nombre y descripción. |
| | `?marca=id` | Filtra por ID de marca. |
| | `?proveedor=id` | Filtra por ID de proveedor. |
| | `?categoria=id` | Filtra por ID de categoría. |
| | `?precio_min=valor`| Filtra por precio mínimo. |
| | `?precio_max=valor`| Filtra por precio máximo. |
| **Proveedores** | `?search=texto` | Busca en nombre y email. |
| **Clientes** | `?search=texto` | Busca en nombre, apellido, RUT y email. |
| **Ventas** | `?vendedor=id` | Filtra por ID de vendedor. |
| | `?cliente=id` | Filtra por ID de cliente. |
| | `?producto=id` | Filtra por ID de producto. |
| | `?fecha_desde=YYYY-MM-DD`| Filtra por fecha de inicio. |
| | `?fecha_hasta=YYYY-MM-DD`| Filtra por fecha de fin. |
| **Detalle-Ventas**| `?venta=id` | Filtra por ID de venta. |

-----

## 📊 Paginación

Todas las respuestas de listado (GET) están paginadas. La respuesta incluirá un objeto con las siguientes claves:

```json
{
    "count": 120,
    "next": "http://localhost:8000/apirest/productos/?page=2",
    "previous": null,
    "results": [
        ... // Aquí viene la lista de objetos
    ]
}
```

-----

## ⚠️ Códigos de Respuesta Comunes

| Código | Significado |
| :--- | :--- |
| `200 OK` | La solicitud fue exitosa. |
| `201 Created` | El recurso fue creado exitosamente. |
| `204 No Content` | El recurso fue eliminado exitosamente. |
| `400 Bad Request`| La solicitud está mal formada (ej. falta un campo). |
| `401 Unauthorized`| No autenticado (falta token o es inválido). |
| `403 Forbidden` | No tienes permisos para esta acción. |
| `404 Not Found` | El recurso o la URL no fue encontrado. |

-----

## 🛠️ Ejemplo de Uso (cURL)

Un flujo de trabajo completo usando cURL en la terminal.

**1. Registrar un usuario (opcional)**

```bash
curl -X POST http://localhost:8000/apirest/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "username":"admin",
    "password":"admin123",
    "password_confirm":"admin123",
    "email":"admin@pcshop.com"
  }'
```

**2. Obtener el Token de Acceso**

```bash
curl -X POST http://localhost:8000/apirest/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'
```

*Copia el token "access" de la respuesta.*

**3. Almacenar el Token (conceptual)**

```bash
# (En Mac/Linux)
export TOKEN="eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."

# (En Windows CMD)
set TOKEN="eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
```

**4. Obtener Productos (Usando el Token)**

```bash
curl -X GET http://localhost:8000/apirest/productos/ \
  -H "Authorization: Bearer $TOKEN"
```

**5. Crear una Marca (Usando el Token)**

```bash
curl -X POST http://localhost:8000/apirest/marcas/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Nueva Marca de Ejemplo"}'
```

**6. Crear un Producto (Usando el Token y la Marca creada)**

```bash
# Asumiendo que la marca creada tiene el ID 1
curl -X POST http://localhost:8000/apirest/productos/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre":"Producto de Ejemplo",
    "precio":"199.99",
    "marca":1,
    "proveedor":1,
    "categoria":1
  }'
```

```
```
