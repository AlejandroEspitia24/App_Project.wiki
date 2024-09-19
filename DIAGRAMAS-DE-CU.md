# Diagrama de Casos de Uso - Aplicación Móvil

Este diagrama de casos de uso representa las interacciones entre los usuarios (tanto regulares como administradores) y las funcionalidades clave de la aplicación móvil. Se describen los principales casos de uso disponibles para ambos tipos de actores.

## Actores
1. **Usuario**:
   - El usuario representa cualquier persona que usa la aplicación para buscar y comprar productos. Los casos de uso relacionados con este actor incluyen tareas básicas como registrarse, iniciar sesión, buscar prendas, y agregar reseñas.

2. **Administrador**:
   - El administrador es el responsable de gestionar el contenido dentro de la aplicación, incluyendo la disponibilidad de prendas y la administración de tiendas y usuarios.

## Casos de Uso
### Casos de Uso del Usuario
1. **Registrarse**: 
   - El usuario puede crear una nueva cuenta en la aplicación para poder acceder a todas sus funcionalidades.
   
2. **Iniciar Sesión**: 
   - El usuario introduce sus credenciales (correo electrónico y contraseña) para acceder a su cuenta.
   
3. **Recuperar Contraseña**: 
   - En caso de que el usuario olvide su contraseña, puede solicitar un proceso de recuperación para restablecerla.
   
4. **Buscar Prenda**: 
   - El usuario puede buscar prendas o accesorios específicos dentro de la plataforma, utilizando diversos filtros (categoría, precio, tamaño, etc.).

5. **Ver Mapa de Tiendas**: 
   - Una vez que el usuario ha buscado una prenda, se muestra un mapa con las tiendas cercanas que tienen la prenda disponible.
   
6. **Ver Detalles de Tienda**: 
   - El usuario puede seleccionar una tienda del mapa y ver detalles sobre la misma, como la dirección, horario de atención, y prendas disponibles.
   
7. **Agregar Reseña**: 
   - El usuario puede dejar una reseña sobre una prenda o una tienda tras realizar una compra.
   
8. **Editar Reseña**: 
   - El usuario puede modificar una reseña que ha dejado previamente, en caso de que quiera actualizar su opinión.
   
9. **Eliminar Reseña**: 
   - El usuario también tiene la opción de eliminar una reseña que haya dejado.

### Casos de Uso del Administrador
1. **Gestionar Tiendas**: 
   - El administrador puede gestionar las tiendas que aparecen en la aplicación, añadiendo, editando o eliminando tiendas según sea necesario.

2. **Actualizar Disponibilidad de Prendas**: 
   - Este caso de uso permite al administrador actualizar la disponibilidad de prendas en las tiendas, asegurándose de que la información mostrada a los usuarios esté al día. Este caso de uso **incluye** la gestión de tiendas, ya que depende de la administración de las mismas.

3. **Gestionar Usuarios**: 
   - El administrador también tiene la capacidad de gestionar a los usuarios de la aplicación, controlando su acceso, permisos y moderando el contenido como las reseñas.

## Relaciones entre Casos de Uso
- **Buscar Prenda** → **Ver Mapa de Tiendas**: Una vez que el usuario busca una prenda, se muestra un mapa con las tiendas que tienen disponible dicha prenda.
  
- **Ver Mapa de Tiendas** → **Ver Detalles de Tienda**: Al seleccionar una tienda en el mapa, el usuario puede ver sus detalles específicos, como ubicación y productos.

- **Gestionar Tiendas** <|-- **Actualizar Disponibilidad de Prendas**: El caso de uso de actualizar la disponibilidad de prendas **incluye** la gestión de las tiendas, ya que el administrador necesita tener acceso a la administración de las mismas para realizar cambios en las prendas.

- **Gestionar Tiendas** <|-- **Ver Detalles de Tienda**: El caso de uso de ver los detalles de las tiendas **extiende** la gestión de tiendas, ya que depende de que las tiendas estén correctamente administradas para mostrar información válida a los usuarios.

## Notas
Este diagrama refleja cómo los diferentes casos de uso se relacionan con los actores clave y muestra cómo la funcionalidad de la aplicación está organizada de forma modular, permitiendo a los usuarios interactuar de manera intuitiva con las prendas y las tiendas, mientras los administradores mantienen todo actualizado.
![image](https://github.com/user-attachments/assets/7e8e87f7-609d-461b-b3b0-39ade6ef8adc)
