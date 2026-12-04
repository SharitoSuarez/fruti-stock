# Base de datos y DER – FrutiStock

La base de datos es **no relacional** (JSON Server, archivo `backend/db.json`) y tiene dos colecciones. No hay llaves foráneas entre ellas: el administrador gestiona ambas, pero los datos no se enlazan.

```mermaid
erDiagram
    USUARIOS {
        int id PK
        string nombre
        string email
        string usuario
        string clave
        string rol "admin o usuario"
    }
    ARTICULOS {
        int id PK
        string descripcion
        int precio
        int stock
    }
```

## Colecciones

**usuarios**
| Campo | Tipo | Descripción |
|---|---|---|
| id | número | Identificador único (lo asigna JSON Server) |
| nombre | texto | Nombre completo |
| email | texto | Correo |
| usuario | texto | Nombre de usuario para el login (único) |
| clave | texto | Contraseña |
| rol | texto | `admin` o `usuario` |

**articulos**
| Campo | Tipo | Descripción |
|---|---|---|
| id | número | Identificador único |
| descripcion | texto | Nombre de la fruta |
| precio | número | Precio en pesos |
| stock | número | Unidades disponibles |
