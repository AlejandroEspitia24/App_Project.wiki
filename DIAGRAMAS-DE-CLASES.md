
![DIAGRAMA_CLASES](https://github.com/user-attachments/assets/29b098c5-bd2d-4a7b-a30a-504c6b97a464)
# Diagrama de Clases - Aplicación Móvil

Este diagrama de clases representa la estructura principal de la aplicación móvil, mostrando las relaciones entre los usuarios, administradores, prendas, tiendas, y otras entidades clave del sistema.

## Clases

### Usuario
La clase **Usuario** representa a los usuarios regulares de la aplicación, quienes pueden buscar prendas, consultar mapas de tiendas y dejar reseñas sobre las tiendas.

- **Atributos**:
  - `id: int` - Identificador único del usuario.
  - `nombre: String` - Nombre del usuario.
  - `email: String` - Correo electrónico del usuario.
  - `password: String` - Contraseña para iniciar sesión.

- **Métodos**:
  - `iniciarSesion(): boolean` - Permite al usuario iniciar sesión en la aplicación.
  - `seleccionarPrenda(prenda: Prenda): void` - Permite al usuario seleccionar una prenda para visualizar más detalles.
  - `consultarMapa(prenda: Prenda): List<Tienda>` - Devuelve una lista de tiendas que ofrecen la prenda seleccionada.
  - `verDetallesTienda(tienda: Tienda): void` - Muestra los detalles de una tienda específica.
  - `agregarReseña(tienda: Tienda, reseña: Reseña): void` - Permite al usuario agregar una reseña sobre una tienda.
  - `editarReseña(resena: Reseña): void` - Permite al usuario editar una reseña previamente escrita.

### Administrador
La clase **Administrador** representa a los usuarios con privilegios para gestionar tiendas dentro del sistema.

- **Atributos**:
  - `id: int` - Identificador único del administrador.
  - `nombre: String` - Nombre del administrador.
  - `email: String` - Correo electrónico del administrador.
  - `password: String` - Contraseña del administrador.

- **Métodos**:
  - `gestionarTienda(tienda: Tienda): void` - Permite al administrador gestionar una tienda en la aplicación.

### Prenda
La clase **Prenda** representa los productos (prendas de vestir) disponibles en las tiendas.

- **Atributos**:
  - `id: int` - Identificador único de la prenda.
  - `nombre: String` - Nombre de la prenda.
  - `tipo: String` - Tipo de prenda (camisa, pantalón, etc.).
  - `talla: String` - Talla de la prenda.
  - `color: String` - Color de la prenda.
  - `precio: float` - Precio de la prenda.

### Tienda
La clase **Tienda** representa las tiendas que forman parte de la plataforma.

- **Atributos**:
  - `id: int` - Identificador único de la tienda.
  - `nombre: String` - Nombre de la tienda.
  - `ubicacion: String` - Ubicación de la tienda.
  - `horario: String` - Horario de atención de la tienda.

- **Métodos**:
  - `listaPrendas(): List<Prenda>` - Devuelve una lista de las prendas disponibles en la tienda.
  - `obtenerDetalles(): void` - Muestra los detalles de la tienda, como ubicación y horario.

### Mapa
La clase **Mapa** es responsable de mostrar las tiendas que ofrecen las prendas seleccionadas por el usuario.

- **Atributos**:
  - `tiendasDisponibles: List<Tienda>` - Lista de tiendas que tienen la prenda seleccionada.
  
- **Métodos**:
  - `mostrarTiendas(prenda: Prenda): void` - Muestra las tiendas en el mapa que ofrecen la prenda seleccionada.

### Reseña
La clase **Reseña** representa las reseñas que los usuarios pueden dejar sobre las tiendas.

- **Atributos**:
  - `id: int` - Identificador único de la reseña.
  - `calificacion: int` - Calificación otorgada por el usuario (por ejemplo, de 1 a 5 estrellas).
  - `comentario: String` - Comentario escrito por el usuario sobre su experiencia con la tienda.
  - `fecha: Date` - Fecha en que se escribió la reseña.
  - `usuario: Usuario` - Usuario que escribió la reseña.

### Sistema
La clase **Sistema** es la clase principal que gestiona a todos los usuarios, administradores, tiendas y el mapa.

- **Atributos**:
  - `usuarios: List<Usuario>` - Lista de todos los usuarios registrados en la aplicación.
  - `administradores: List<Administrador>` - Lista de todos los administradores del sistema.
  - `tiendas: List<Tienda>` - Lista de todas las tiendas registradas.
  - `mapa: Mapa` - El mapa interactivo que muestra las tiendas.

- **Métodos**:
  - `autenticarUsuario(email: String, password: String): Usuario` - Autentica al usuario y le permite acceder a su cuenta.
  - `buscarPrenda(prenda: Prenda): List<Tienda>` - Busca tiendas que ofrezcan una prenda específica.

## Relaciones entre Clases
- **Usuario escribe Reseña**: Un usuario puede escribir múltiples reseñas sobre tiendas.
- **Usuario selecciona Prenda**: Un usuario puede seleccionar múltiples prendas.
- **Usuario consulta Mapa**: Un usuario puede consultar el mapa para ver las tiendas disponibles.
- **Administrador gestiona Tienda**: Un administrador puede gestionar varias tiendas.
- **Tienda ofrece Prenda**: Una tienda puede ofrecer múltiples prendas.
- **Tienda recibe Reseña**: Una tienda puede recibir múltiples reseñas.
- **Mapa muestra Tienda**: El mapa puede mostrar múltiples tiendas.
- **Sistema gestiona Usuario**: El sistema contiene y gestiona a todos los usuarios registrados.
- **Sistema gestiona Administrador**: El sistema contiene y gestiona a todos los administradores.
- **Sistema administra Tienda**: El sistema gestiona y administra todas las tiendas registradas.
- **Sistema contiene Mapa**: El sistema contiene el mapa que muestra las tiendas y prendas.

Este diagrama de clases muestra cómo están organizadas las entidades principales de la aplicación, sus atributos, métodos y las relaciones que existen entre ellas.


