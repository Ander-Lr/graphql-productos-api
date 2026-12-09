# GraphQL Products API

Product management GraphQL API (CRUD) built with Node.js and Apollo Server, featuring queries and mutations to create, read, update and delete products.

## Tech Stack

- **Node.js** (ES Modules)
- **Apollo Server 5**
- **GraphQL**
- **Docker**

## Getting Started

### Prerequisites

- Node.js 20 or higher
- npm

### Installation

```bash
git clone https://github.com/<your-username>/graphql-products-api.git
cd graphql-products-api
npm install
```

### Running the server

```bash
# Development mode (auto-reload with nodemon)
npm run dev

# Production mode
npm start
```

The server runs at `http://localhost:4000/` by default. You can change the port with the `PORT` environment variable:

```bash
PORT=5000 npm start
```

Open the URL in your browser to use **Apollo Sandbox** and explore the API interactively.

### Running with Docker

```bash
docker build -t graphql-products-api .
docker run -p 4000:4000 graphql-products-api
```

## Schema

```graphql
type Producto {
  id: ID!
  nombre: String!
  precio: Float!
  stock: Int!
}

input ProductoInput {
  nombre: String!
  precio: Float!
  stock: Int!
}

type Query {
  obtenerProductos: [Producto!]!
  obtenerProducto(id: ID!): Producto
}

type Mutation {
  crearProducto(datos: ProductoInput!): Producto!
  actualizarProducto(id: ID!, datos: ProductoInput!): Producto
  eliminarProducto(id: ID!): Boolean!
}
```

## Usage Examples

### Get all products

```graphql
query {
  obtenerProductos {
    id
    nombre
    precio
    stock
  }
}
```

### Get a product by ID

```graphql
query {
  obtenerProducto(id: "PRODUCT_ID") {
    nombre
    precio
    stock
  }
}
```

### Create a product

```graphql
mutation {
  crearProducto(datos: { nombre: "Keyboard", precio: 40, stock: 15 }) {
    id
    nombre
  }
}
```

### Update a product

```graphql
mutation {
  actualizarProducto(id: "PRODUCT_ID", datos: { nombre: "Wireless Mouse", precio: 30, stock: 20 }) {
    id
    nombre
    precio
    stock
  }
}
```

Returns `null` if the product does not exist.

### Delete a product

```graphql
mutation {
  eliminarProducto(id: "PRODUCT_ID")
}
```

Returns `true` if the product was deleted, `false` if it was not found.

### Using curl

```bash
curl -X POST http://localhost:4000/ \
  -H "Content-Type: application/json" \
  -d '{"query": "{ obtenerProductos { id nombre precio stock } }"}'
```

## Notes

- Data is stored **in memory**, so all changes are lost when the server restarts.
- Product IDs are generated with `crypto.randomUUID()`.
- Field and operation names are in Spanish (`nombre` = name, `precio` = price, `stock` = stock).
