Esta sección describe las entidades principales del sistema y sus relaciones, acompañada de un diagrama de dominio.

## Entidades principales
- **Usuario**: contiene datos de perfil y credenciales.
- **Pedido**: agrupa productos o servicios solicitados por un cliente.
- **Producto/Servicio**: representa los bienes o servicios gestionados en el sistema.

## Relación entre entidades
- Un **Usuario** puede generar varios **Pedidos**.
- Un **Pedido** contiene uno o más **Productos/Servicios**.
- El **Administrador** tiene privilegios sobre todas las entidades.

## Diagrama de dominio
![Modelo de dominio](./imagenes/modelo-dominio.png)
