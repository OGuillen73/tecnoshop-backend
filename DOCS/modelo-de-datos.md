# Trabajo Práctico Intermedio — Diseño de Esquema (MongoDB)

**Curso de Backend Developer — Centro de e-Learning UTN BA**

---

## 1. Elección del dominio

**TecnoShop:** tienda online de productos de tecnología donde los **clientes** compran productos organizados por categorías y los **administradores** gestionan el catálogo, las categorías y el estado de los pedidos.

| Entidad obligatoria | En este dominio | Colección |
|---|---|---|
| Usuarios (con rol) | Clientes y administradores | `usuarios` |
| Entidad Principal | Productos del catálogo | `productos` |
| Entidad Referenciada | Categorías de productos | `categorias` |
| Entidad adicional | Pedidos de compra | `pedidos` |

Total: **4 colecciones**.

---

## 2. Diagrama del modelo

> El diagrama está escrito en Mermaid, que GitHub dibuja automáticamente al abrir este archivo.

```mermaid
erDiagram
    CATEGORIAS ||--o{ PRODUCTOS : "clasifica (1:N)"
    USUARIOS ||--o{ PRODUCTOS : "carga, solo admin (1:N)"
    USUARIOS ||--o{ PEDIDOS : "realiza (1:N)"
    PEDIDOS ||--|{ ITEMS_PEDIDO : "contiene, embebido"
    PRODUCTOS ||--o{ ITEMS_PEDIDO : "es referenciado por (1:N)"

    USUARIOS {
        ObjectId _id PK
        String nombre
        String email UK
        String password "hash, nunca texto plano"
        String rol "enum admin o cliente"
        Object direccion "embebido calle ciudad codigoPostal"
        Boolean activo
        Date createdAt
    }

    CATEGORIAS {
        ObjectId _id PK
        String nombre UK
        String descripcion
        Boolean activa
        Date createdAt
    }

    PRODUCTOS {
        ObjectId _id PK
        String nombre
        String descripcion
        Number precio
        Number stock
        ObjectId categoria FK "ref categorias"
        Array imagenes "lista de String con URLs"
        Boolean activo
        ObjectId creadoPor FK "ref usuarios"
        Date createdAt
    }

    PEDIDOS {
        ObjectId _id PK
        ObjectId usuario FK "ref usuarios"
        Array items "subdocumentos ITEMS_PEDIDO"
        Number total
        String estado "enum pendiente pagado enviado entregado cancelado"
        Date fechaPedido
    }

    ITEMS_PEDIDO {
        ObjectId producto FK "ref productos"
        String nombre "copia al momento de la compra"
        Number precioUnitario "copia al momento de la compra"
        Number cantidad
    }
```

**Cómo leer el diagrama:**

- `||--o{` significa "uno a muchos": una categoría tiene muchos productos; un producto pertenece a una sola categoría.
- `PK` es la clave primaria (`_id`, la genera MongoDB), `FK` es un campo que guarda el `_id` de otra colección (referencia con `ObjectId`) y `UK` es un campo único.
- `ITEMS_PEDIDO` **no es una colección**: es un subdocumento que vive embebido dentro de cada pedido (ver sección 3).

### Detalle de campos y tipos

**`usuarios`**

| Campo | Tipo | Reglas (Mongoose) |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | required, trim, minlength 3 |
| `email` | String | required, unique, lowercase, match de formato email |
| `password` | String | required, se guarda hasheado |
| `rol` | String | enum `["admin", "cliente"]`, default `"cliente"` |
| `direccion` | Object (embebido) | `{ calle: String, ciudad: String, codigoPostal: String }` |
| `activo` | Boolean | default `true` |
| `createdAt` | Date | default fecha actual |

**`categorias`** (Entidad Referenciada)

| Campo | Tipo | Reglas (Mongoose) |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | required, unique, trim |
| `descripcion` | String | opcional |
| `activa` | Boolean | default `true` |
| `createdAt` | Date | default fecha actual |

**`productos`** (Entidad Principal)

| Campo | Tipo | Reglas (Mongoose) |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | required, trim |
| `descripcion` | String | opcional |
| `precio` | Number | required, min 0 |
| `stock` | Number | required, min 0, default 0 |
| `categoria` | ObjectId | required, `ref: "Categoria"` |
| `imagenes` | Array de String | URLs de las fotos |
| `activo` | Boolean | default `true` |
| `creadoPor` | ObjectId | `ref: "Usuario"` (el admin que lo cargó) |
| `createdAt` | Date | default fecha actual |

**`pedidos`**

| Campo | Tipo | Reglas (Mongoose) |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `usuario` | ObjectId | required, `ref: "Usuario"` |
| `items` | Array de Object (embebido) | al menos 1 ítem |
| `items[].producto` | ObjectId | required, `ref: "Producto"` |
| `items[].nombre` | String | required (copia) |
| `items[].precioUnitario` | Number | required, min 0 (copia) |
| `items[].cantidad` | Number | required, min 1 |
| `total` | Number | required, min 0 |
| `estado` | String | enum `["pendiente", "pagado", "enviado", "entregado", "cancelado"]`, default `"pendiente"` |
| `fechaPedido` | Date | default fecha actual |

---

## 3. Justificación de embeber vs. referenciar

### Por qué `categorias` es una colección aparte (referencia) y no está embebida en `productos`

1. **Se reutiliza:** una misma categoría ("Periféricos") la comparten muchos productos. Si se embebiera, el mismo dato estaría copiado en cada producto.
2. **Independencia de actualización:** si se renombra una categoría, con referencia se cambia **un solo documento** en `categorias`. Embebida, habría que actualizar todos los productos que la contienen, y si alguno queda sin actualizar la base queda inconsistente (la misma categoría escrita de dos formas).
3. **Vida propia:** una categoría puede existir sin productos (en los ejemplos, "Almacenamiento" todavía no tiene ninguno) y el admin la crea, edita o desactiva por separado. Eso es imposible si solo existe adentro de un producto.
4. **Listados propios:** la aplicación necesita mostrar el menú de categorías y filtrar productos por categoría. Con colección aparte, el menú es un simple `find()` sobre `categorias`, y el filtro usa el `ObjectId` indexado.

La relación es **1:N**: una categoría → muchos productos. Como se vio en clase, la referencia va del lado "muchos": cada producto guarda el `_id` de su categoría en el campo `categoria`. Cuando hace falta mostrar el nombre de la categoría junto al producto se usa `populate("categoria")`, que hace una consulta extra por todos los productos de una vez (no dentro de un loop).

### Otras referencias del modelo

- **`productos.creadoPor` → `usuarios`:** el usuario es una entidad con vida propia (puede cambiar su nombre o email), así que no se copia: se guarda su `_id`.
- **`pedidos.usuario` → `usuarios`:** un cliente hace muchos pedidos (1:N). No se embeben los pedidos dentro del usuario porque crecen sin límite con el tiempo y se consultan por separado (por estado, por fecha, en el panel del admin).

### Lo que decidí embeber y por qué

1. **`usuarios.direccion` (Object embebido):** la dirección pertenece solo a ese usuario, es chica, no se reutiliza en otro documento y siempre se lee junto con el usuario. Es exactamente el caso "dato propio, chico, sin reutilizar".
2. **`pedidos.items` (array de subdocumentos embebidos):** los ítems de un pedido no existen fuera de ese pedido, siempre se leen junto con él (no tiene sentido mostrar un ítem suelto) y la cantidad está acotada (un pedido tiene pocos ítems). Cada ítem igual guarda la **referencia** al producto (`producto: ObjectId`) para poder ir a su ficha.
3. **Copia de `nombre` y `precioUnitario` en cada ítem (duplicación intencional):** el pedido es una "foto" del momento de la compra. Si mañana el producto sube de precio, el pedido viejo tiene que seguir mostrando lo que el cliente pagó. Si solo se guardara la referencia, el pedido mostraría el precio actual, que es incorrecto. En los ejemplos, el pedido de los auriculares se pagó $49.000 aunque hoy el producto vale $52.000.

---

## 4. Índices propuestos

| Colección | Índice | Para qué sirve |
|---|---|---|
| todas | `{ _id: 1 }` | Lo crea MongoDB solo; acelera las búsquedas por id (`findById`). |
| `usuarios` | `{ email: 1 }` **único** | No permitir dos usuarios con el mismo email y acelerar el login, que busca por email. Un duplicado da error 11000. |
| `categorias` | `{ nombre: 1 }` **único** | Evitar categorías repetidas con el mismo nombre. |
| `productos` | `{ categoria: 1, precio: 1 }` | Acelerar el filtro de productos por categoría (el caso más usado del catálogo) y, dentro de la categoría, ordenar o filtrar por rango de precio. Al empezar por `categoria`, también sirve para filtrar solo por categoría. |
| `productos` | `{ nombre: "text", descripcion: "text" }` | Habilitar el buscador de productos por palabras. |
| `pedidos` | `{ usuario: 1, fechaPedido: -1 }` | Mostrar rápido el historial de pedidos de un cliente, del más nuevo al más viejo. |
| `pedidos` | `{ estado: 1 }` | Que el admin filtre rápido los pedidos pendientes o por enviar. |

---

## 5. Documentos de ejemplo

> Los ejemplos están en **Extended JSON** (`$oid` para ObjectId y `$date` para Date), el formato que usan MongoDB Compass y `mongoimport`, así se pueden importar tal cual. Todos los `_id` referenciados existen en su colección.

### `usuarios` (4 documentos)

```json
[
  {
    "_id": { "$oid": "66a100000000000000000001" },
    "nombre": "Laura Fernández",
    "email": "laura.admin@tecnoshop.com",
    "password": "$2b$10$hashDeEjemploAdmin0000000000000000000000000000000",
    "rol": "admin",
    "direccion": { "calle": "Av. Corrientes 1234", "ciudad": "CABA", "codigoPostal": "C1043" },
    "activo": true,
    "createdAt": { "$date": "2026-01-10T10:00:00Z" }
  },
  {
    "_id": { "$oid": "66a100000000000000000002" },
    "nombre": "Martín Gómez",
    "email": "martin.gomez@mail.com",
    "password": "$2b$10$hashDeEjemploCliente1000000000000000000000000000",
    "rol": "cliente",
    "direccion": { "calle": "San Martín 450", "ciudad": "Córdoba", "codigoPostal": "X5000" },
    "activo": true,
    "createdAt": { "$date": "2026-02-03T14:20:00Z" }
  },
  {
    "_id": { "$oid": "66a100000000000000000003" },
    "nombre": "Sofía Ruiz",
    "email": "sofia.ruiz@mail.com",
    "password": "$2b$10$hashDeEjemploCliente2000000000000000000000000000",
    "rol": "cliente",
    "direccion": { "calle": "Belgrano 980", "ciudad": "Rosario", "codigoPostal": "S2000" },
    "activo": true,
    "createdAt": { "$date": "2026-03-15T09:45:00Z" }
  },
  {
    "_id": { "$oid": "66a100000000000000000004" },
    "nombre": "Diego Pérez",
    "email": "diego.perez@mail.com",
    "password": "$2b$10$hashDeEjemploCliente3000000000000000000000000000",
    "rol": "cliente",
    "direccion": { "calle": "Mitre 77", "ciudad": "Mendoza", "codigoPostal": "M5500" },
    "activo": false,
    "createdAt": { "$date": "2026-04-22T18:05:00Z" }
  }
]
```

### `categorias` (4 documentos)

```json
[
  {
    "_id": { "$oid": "66b100000000000000000001" },
    "nombre": "Periféricos",
    "descripcion": "Teclados, mouses y accesorios para la PC",
    "activa": true,
    "createdAt": { "$date": "2026-01-10T10:30:00Z" }
  },
  {
    "_id": { "$oid": "66b100000000000000000002" },
    "nombre": "Monitores",
    "descripcion": "Pantallas para oficina y gaming",
    "activa": true,
    "createdAt": { "$date": "2026-01-10T10:31:00Z" }
  },
  {
    "_id": { "$oid": "66b100000000000000000003" },
    "nombre": "Audio",
    "descripcion": "Auriculares y parlantes",
    "activa": true,
    "createdAt": { "$date": "2026-01-10T10:32:00Z" }
  },
  {
    "_id": { "$oid": "66b100000000000000000004" },
    "nombre": "Almacenamiento",
    "descripcion": "Discos SSD, pendrives y memorias (todavía sin productos cargados)",
    "activa": true,
    "createdAt": { "$date": "2026-05-02T12:00:00Z" }
  }
]
```

### `productos` (5 documentos)

```json
[
  {
    "_id": { "$oid": "66c100000000000000000001" },
    "nombre": "Teclado mecánico TKL",
    "descripcion": "Teclado mecánico compacto con switches rojos e iluminación RGB",
    "precio": 45000,
    "stock": 20,
    "categoria": { "$oid": "66b100000000000000000001" },
    "imagenes": ["https://tecnoshop.com/img/teclado-tkl-1.jpg", "https://tecnoshop.com/img/teclado-tkl-2.jpg"],
    "activo": true,
    "creadoPor": { "$oid": "66a100000000000000000001" },
    "createdAt": { "$date": "2026-01-12T11:00:00Z" }
  },
  {
    "_id": { "$oid": "66c100000000000000000002" },
    "nombre": "Mouse inalámbrico",
    "descripcion": "Mouse inalámbrico de 1600 DPI con receptor USB",
    "precio": 18000,
    "stock": 35,
    "categoria": { "$oid": "66b100000000000000000001" },
    "imagenes": ["https://tecnoshop.com/img/mouse-inalambrico.jpg"],
    "activo": true,
    "creadoPor": { "$oid": "66a100000000000000000001" },
    "createdAt": { "$date": "2026-01-12T11:10:00Z" }
  },
  {
    "_id": { "$oid": "66c100000000000000000003" },
    "nombre": "Monitor 24 pulgadas Full HD",
    "descripcion": "Monitor IPS de 24 pulgadas, 75 Hz",
    "precio": 210000,
    "stock": 8,
    "categoria": { "$oid": "66b100000000000000000002" },
    "imagenes": ["https://tecnoshop.com/img/monitor-24.jpg"],
    "activo": true,
    "creadoPor": { "$oid": "66a100000000000000000001" },
    "createdAt": { "$date": "2026-01-13T09:00:00Z" }
  },
  {
    "_id": { "$oid": "66c100000000000000000004" },
    "nombre": "Auriculares gamer con micrófono",
    "descripcion": "Auriculares over-ear con sonido envolvente y micrófono desmontable",
    "precio": 52000,
    "stock": 15,
    "categoria": { "$oid": "66b100000000000000000003" },
    "imagenes": ["https://tecnoshop.com/img/auriculares-gamer.jpg"],
    "activo": true,
    "creadoPor": { "$oid": "66a100000000000000000001" },
    "createdAt": { "$date": "2026-01-14T16:30:00Z" }
  },
  {
    "_id": { "$oid": "66c100000000000000000005" },
    "nombre": "Parlante Bluetooth portátil",
    "descripcion": "Parlante resistente al agua con 12 horas de batería",
    "precio": 39000,
    "stock": 0,
    "categoria": { "$oid": "66b100000000000000000003" },
    "imagenes": [],
    "activo": true,
    "creadoPor": { "$oid": "66a100000000000000000001" },
    "createdAt": { "$date": "2026-02-01T13:15:00Z" }
  }
]
```

### `pedidos` (4 documentos)

```json
[
  {
    "_id": { "$oid": "66d100000000000000000001" },
    "usuario": { "$oid": "66a100000000000000000002" },
    "items": [
      { "producto": { "$oid": "66c100000000000000000001" }, "nombre": "Teclado mecánico TKL", "precioUnitario": 45000, "cantidad": 1 },
      { "producto": { "$oid": "66c100000000000000000002" }, "nombre": "Mouse inalámbrico", "precioUnitario": 18000, "cantidad": 2 }
    ],
    "total": 81000,
    "estado": "entregado",
    "fechaPedido": { "$date": "2026-03-01T15:00:00Z" }
  },
  {
    "_id": { "$oid": "66d100000000000000000002" },
    "usuario": { "$oid": "66a100000000000000000003" },
    "items": [
      { "producto": { "$oid": "66c100000000000000000003" }, "nombre": "Monitor 24 pulgadas Full HD", "precioUnitario": 210000, "cantidad": 1 }
    ],
    "total": 210000,
    "estado": "pagado",
    "fechaPedido": { "$date": "2026-04-10T19:30:00Z" }
  },
  {
    "_id": { "$oid": "66d100000000000000000003" },
    "usuario": { "$oid": "66a100000000000000000002" },
    "items": [
      { "producto": { "$oid": "66c100000000000000000004" }, "nombre": "Auriculares gamer con micrófono", "precioUnitario": 49000, "cantidad": 1 }
    ],
    "total": 49000,
    "estado": "enviado",
    "fechaPedido": { "$date": "2026-04-18T08:45:00Z" }
  },
  {
    "_id": { "$oid": "66d100000000000000000004" },
    "usuario": { "$oid": "66a100000000000000000003" },
    "items": [
      { "producto": { "$oid": "66c100000000000000000005" }, "nombre": "Parlante Bluetooth portátil", "precioUnitario": 39000, "cantidad": 2 }
    ],
    "total": 78000,
    "estado": "cancelado",
    "fechaPedido": { "$date": "2026-05-05T21:10:00Z" }
  }
]
```

**Chequeo de coherencia de los ejemplos:**

- Cada `productos.categoria` apunta a un `_id` que existe en `categorias`; "Almacenamiento" no tiene productos y existe igual (muestra que la categoría tiene vida propia).
- Cada `productos.creadoPor` apunta a Laura, que tiene `rol: "admin"`.
- Cada `pedidos.usuario` apunta a un cliente existente y cada `items[].producto` apunta a un producto existente.
- Cada `total` es la suma de `precioUnitario × cantidad` de sus ítems.
- El pedido de los auriculares guarda `precioUnitario: 49000` aunque el producto hoy cuesta 52000: es la copia intencional explicada en la sección 3.
