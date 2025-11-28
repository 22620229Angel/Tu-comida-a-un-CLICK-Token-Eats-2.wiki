### Actores

| ID      | Actor        | Descripción                                                                 |
|---------|--------------|-----------------------------------------------------------------------------|
| A01     | Administrador| Dueño del contrato. Gestiona productos, stock y estados de pedidos.        |
| A02     | Cliente      | Usuario final. Ve menú, arma carrito, crea pedidos y paga con Freighter.   |
| A03     | Contrato     | Lógica on-chain: productos, stock, pedidos, validaciones y estados.        |


### Gestión de productos

| ID     | Nombre                      | Actor         | Descripción funcional                                                                                                  |
|--------|----------------------------|---------------|------------------------------------------------------------------------------------------------------------------------|
| RF-01  | Inicializar contrato       | Administrador | Inicializa el contrato con la cuenta admin, los estados válidos del pedido y el contador de IDs de pedido en 0.       |
| RF-02  | Registrar producto         | Administrador | Permite crear un producto nuevo con nombre, cantidad y precio. Evita duplicados y solo puede ser ejecutado por admin. |
| RF-03  | Consultar producto         | Cliente/Admin | Permite obtener stock y precio de un producto dado su nombre. Si no existe, devuelve un vector vacío.                 |
| RF-04  | Listar productos           | Cliente/Admin | Devuelve la lista de nombres de todos los productos registrados en el contrato.                                       |
| RF-05  | Actualizar producto        | Administrador | Permite cambiar stock y precio de un producto existente. Solo admin; falla si el producto no existe.                  |
| RF-06  | Eliminar producto          | Administrador | Permite eliminar un producto solo si existe y su stock es 0. Falla si tiene stock distinto de cero.                   |
| RF-07  | Ajuste manual de stock     | Administrador | Permite incrementar o decrementar stock de un producto. En decremento valida que haya stock suficiente.               |

### Gestión de pedidos (on-chain)

| ID     | Nombre                            | Actor              | Descripción funcional                                                                                                                            |
|--------|------------------------------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| RF-08  | Crear pedido desde el carrito     | Cliente/Contrato   | Crea un pedido con una lista de productos. Agrupa cantidades por nombre, valida stock y descuenta stock automáticamente en una sola transacción. |
| RF-09  | Cobrar total en XLM (Freighter)   | Cliente/UI         | Calcula el total en XLM, construye una transacción de pago hacia la cuenta del negocio y la firma/envía mediante Freighter en Testnet.          |
| RF-10  | Consultar pedido                  | Cliente/Admin      | Permite obtener los productos asociados a un `order_id`. Si el pedido no existe, devuelve un vector vacío.                                      |
| RF-11  | Listar pedidos                    | Cliente/Admin      | Devuelve la lista de IDs de todos los pedidos registrados en el contrato.                                                                       |
| RF-12  | Actualizar estado de pedido       | Administrador      | Permite cambiar el estado de un pedido (creado, preparando, listo, entregado, cancelado) y registrar el nuevo estado en el historial.          |
| RF-19  | Transferir administrador          | Administrador      | Permite cambiar la cuenta admin del contrato a una nueva dirección. Solo lo puede ejecutar el admin actual.                                     |

### Catálogo y carrito (Frontend)

| ID     | Nombre                               | Actor   | Descripción funcional                                                                                                                    |
|--------|--------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------|
| RF-13  | Visualizar catálogo de productos     | Cliente | Muestra el listado de productos en tarjetas con nombre, stock y precio, consultando al contrato (list_products + get_product/fetch).    |
| RF-14  | Añadir producto al carrito           | Cliente | Permite añadir productos al carrito desde las tarjetas, validando que no se supere el stock disponible (stock - cantidad en carrito).   |
| RF-15  | Ver y editar contenido del carrito   | Cliente | Muestra los productos agregados, sus cantidades, subtotales y total. Permite disminuir unidades o vaciar el carrito completo.           |
| RF-16  | Confirmar pedido desde el carrito    | Cliente | Ejecuta el flujo completo: crea el pedido en el contrato, y si es exitoso, lanza el pago total en XLM con Freighter. Limpia el carrito.|

### Pedidos y ticket PDF (Frontend)

| ID     | Nombre                      | Actor         | Descripción funcional                                                                                                                             |
|--------|-----------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| RF-17  | Listar pedidos en la UI     | Cliente/Admin | Muestra una pantalla de pedidos que lista los IDs (list_orders), permite seleccionar uno y ver sus productos y estado actual.                    |
| RF-18  | Generar ticket PDF          | Cliente/Admin | Genera y descarga un ticket PDF del pedido con productos agrupados, cantidades, precios unitarios, subtotales y total en XLM usando jsPDF.      |
