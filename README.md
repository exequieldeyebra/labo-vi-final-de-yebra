Diseño UI/UX (Figma)

Ver prototipo interactivo en Figma

https://www.figma.com/make/l2JbPsq43iCquN5BDRJUpR/Gesti%C3%B3n-de-Food-Truck?t=1zA0kg8oWC6wlorj-0

Requerimientos de Dominio

- El carro-bar opera en una ubicación dinámica o fija y requiere definir su punto de geolocalización y radio de cobertura para habilitar o restringir pedidos con delivery.
- El sistema debe controlar el stock en tiempo real: al confirmarse un pedido, se debe descontar automáticamente la cantidad disponible y ocultar o marcar como "Agotado" el producto en el menú si el stock llega a cero.
- Los pagos de los pedidos deben admitir efectivo, transferencia o pago combinado, registrando el comprobante o método para el cierre de caja diario.
- Todo pedido debe atravesar un flujo de estados trazable (Pendiente → En preparación → En camino / Listo para retirar → Entregado / Cancelado) notificando los cambios al cliente y al administrador.
- La gestión comercial debe incluir un apartado de estadísticas visuales (gráficos de torta y barras) para analizar ingresos por medio de pago, volumen de ventas por franja horaria y productos más demandados.
- La aplicación debe garantizar la disponibilidad de consulta de menú y registro temporal de operaciones mediante almacenamiento local (Room) sincronizado de forma asíncrona con la base de datos remota.

1. Módulo de Gestión de Productos, Menú y Stock

Requerimiento de Usuario: El Administrador debe poder administrar el catálogo de productos del menú, controlar el inventario disponible y pausar ítems de forma inmediata ante faltantes.

- Requerimiento de sistema: Alta de Producto

Entrada: Nombre del producto, descripción, categoría (Hamburguesas, Panchos, Bebidas, Promos), precio unitario, stock inicial, stock mínimo de alerta e imagen (opcional).

Proceso: El sistema valida que los campos obligatorios estén completos y que precio y stock sean valores numéricos positivos, almacena el registro en la base de datos remota y actualiza la caché local.

Salida: Confirmación de alta del producto en pantalla emergente y publicación inmediata en el menú activo.


- Requerimiento de sistema: Modificación de Producto y Ajuste de Stock

Entrada: ID del producto y nuevos valores (precio, descripción, cantidad de stock a sumar/restar o estado disponible/pausado).

Proceso: El sistema verifica la existencia del producto, actualiza los atributos y evalúa si el stock actual es igual o menor al stock mínimo configurado.

Salida: Confirmación de actualización en pantalla y disparo de alerta visual/notificación si el stock ingresó en nivel crítico.


- Requerimiento de sistema: Baja Lógica de Producto

Entrada: ID del producto seleccionado.

Proceso: El sistema valida los permisos de Administrador y cambia el estado del producto a "inactivo" para preservar la integridad del historial de ventas.

Salida: Confirmación de baja en pantalla y remoción del ítem de la vista del cliente.


- Requerimiento de sistema: Listado y Filtrado de Catálogo

Entrada: Parámetros opcionales de búsqueda (nombre, categoría, estado: disponible, agotado o inactivo).

Proceso: El sistema consulta los registros locales/remotos aplicando los filtros seleccionados.

Salida: Despliegue en pantalla del listado de productos mostrando foto, nombre, precio, stock actual y estado.



2. Módulo de Gestión de Pedidos y Ventas

Requerimiento de Usuario: El Administrador debe recibir los pedidos realizados por los clientes en tiempo real, gestionar sus estados de preparación y registrar ventas presenciales.

- Requerimiento de sistema: Recepción y Confirmación de Pedido

Entrada: Solicitud de pedido proveniente del cliente (ID cliente, lista de productos y cantidades, modalidad: Retiro en carro o Delivery, ubicación de entrega y método de pago).

Proceso: El sistema valida la disponibilidad de stock de cada ítem, calcula el subtotal, suma el costo de envío (si corresponde), descuenta el stock y cambia el estado del pedido a "En preparación".

Salida: Notificación push/sonora al Administrador, actualización de la cola de cocina y envío de confirmación al cliente.

- Requerimiento de sistema: Actualización de Estado del Pedido

Entrada: ID del pedido y nuevo estado (En preparación, Listo para retirar, En camino, Entregado o Cancelado).

Proceso: El sistema valida la transición de estado, registra la marca de tiempo del cambio y, en caso de cancelación, reintegra el stock descontado.

Salida: Actualización visual en el tablero de pedidos y notificación automática al cliente.

- Requerimiento de sistema: Registro de Venta Presencial (Mostrador)

Entrada: Selección de productos del menú, cantidades y medio de pago (efectivo, transferencia o ambos).

Proceso: El sistema calcula el total, verifica y descuenta el stock, genera un número de ticket y registra la venta como "Entregada".

Salida: Comprobante digital resumido en pantalla y actualización inmediata del balance de caja.


3. Módulo de Geolocalización y Delivery (Maps)
 
Requerimiento de Usuario: El Administrador debe poder configurar la ubicación operativa del carro-bar y visualizar en un mapa las entregas pendientes junto con sus rutas y distancias.

- Requerimiento de sistema: Configuración de Ubicación del Carro-Bar

Entrada: Coordenadas GPS actuales del dispositivo (o selección manual de pin en el mapa) y radio máximo de delivery en kilómetros.

Proceso: El sistema obtiene la latitud y longitud mediante los servicios de ubicación del dispositivo, geocodifica la dirección aproximada mediante API externa y guarda el punto base.

Salida: Visualización del marcador del carro-bar y el círculo de cobertura en el mapa del Administrador.

- Requerimiento de sistema: Visualización y Cálculo de Ruta de Delivery

Entrada: Selección de un pedido activo con modalidad "Delivery".

Proceso: El sistema toma las coordenadas del carro-bar y las coordenadas de destino del cliente, consulta la API externa de rutas (Directions / Distance Matrix) para calcular distancia, tiempo estimado y trazado de ruta.

Salida: Despliegue en Maps de ambos marcadores, la polilínea de la ruta sugerida, distancia en km y tiempo estimado de llegada.


4. Módulo de Gestión de Empleados

Requerimiento de Usuario: El Administrador debe tener control sobre el personal a cargo del carro-bar, asignando roles operativos y restringiendo los permisos de acceso según su función.

- Requerimiento de sistema: Alta de Empleado

Entrada: Datos personales del empleado (DNI, nombre, apellido, teléfono, correo electrónico, contraseña, contacto de emergencia y fotografía opcional) y rol asignado (Administrador, Cocinero, Cajero, Repartidor).

Proceso: El sistema valida los datos ingresados, verifica que no exista duplicidad de DNI/correo, genera las credenciales de acceso y almacena el perfil.

Salida: Confirmación de alta del empleado en una pantalla emergente.

- Requerimiento de sistema: Modificación de Empleado y Rol

Entrada: DNI del empleado y datos a modificar (teléfono, contacto de emergencia o cambio de rol operativo).

Proceso: El sistema valida los permisos del Administrador, busca el registro del empleado y actualiza sus datos y permisos asociados.

Salida: Confirmación de modificación del empleado en pantalla emergente.

- Requerimiento de sistema: Baja Lógica de Empleado

Entrada: DNI del empleado.

Proceso: El sistema verifica los permisos del Administrador, revoca el acceso activo del usuario y cambia su estado a "inactivo".

Salida: Confirmación de baja del empleado en pantalla emergente.

- Requerimiento de sistema: Listado de Personal

Entrada: Parámetros opcionales de filtrado (DNI, rol operativo o estado: activo / inactivo).

Proceso: El sistema consulta la base de datos aplicando los filtros seleccionados.

Salida: Despliegue en pantalla del listado de empleados con su DNI, nombre completo, teléfono, rol asignado y estado.

5. Módulo de Control de Caja y Gastos Operativos

Requerimiento de Usuario: El Administrador necesita registrar los egresos operativos del carro-bar y realizar la apertura y cierre de caja para conocer el saldo neto de cada jornada.

- Requerimiento de sistema: Apertura y Cierre de Caja Diaria

Entrada: Monto inicial de cambio en efectivo (en apertura) o monto físico contado en caja (en cierre).

Proceso: El sistema registra la fecha/hora de apertura, totaliza durante la jornada los ingresos por ventas (discriminando efectivo y transferencias) menos los gastos pagados en efectivo, y calcula posibles diferencias al cierre.

Salida: Resumen de arqueo de caja en pantalla indicando saldo inicial, total ingresos, total egresos, saldo teórico y diferencia de caja.

- Requerimiento de sistema: Alta de Gasto Operativo

Entrada: Monto del gasto, fecha, descripción, medio de pago utilizado y categoría (Insumos/Mercadería, Gas/Combustible, Limpieza/Descartables, Mantenimiento, Permisos/Impuestos).

Proceso: El sistema valida que el monto sea un valor numérico positivo, genera un identificador único de comprobante, almacena el registro y lo descuenta del flujo de caja correspondiente.

Salida: Confirmación de registro del gasto en pantalla emergente con el desglose cargado.

- Requerimiento de sistema: Modificación y Baja de Gasto

Entrada: ID del gasto a modificar o dar de baja.

Proceso: El sistema valida los permisos de Administrador, actualiza los campos modificados o aplica una baja lógica recalculando los balances del período.

Salida: Notificación en pantalla confirmando la actualización o anulación del gasto.

- Requerimiento de sistema: Consulta e Informe de Gastos

Entrada: Rango de fechas (desde/hasta) y filtro opcional por categoría de gasto.

Proceso: El sistema recupera los gastos activos del período, los agrupa por categoría y calcula el total egresado y el promedio por gasto.

Salida: Listado detallado en pantalla con fecha, categoría, descripción, monto y total acumulado del período.

6. Módulo de Estadísticas y Reportes Comerciales

Requerimiento de Usuario: El Administrador desea visualizar métricas clave y gráficos del rendimiento comercial del carro-bar para tomar decisiones sobre compras, precios y horarios de atención.

- Requerimiento de sistema: Estadísticas de Ventas e Ingresos (Gráfico de Torta)

Entrada: Rango de fechas a analizar (diario, semanal, mensual o personalizado).

Proceso: El sistema recupera todas las ventas entregadas en el período, suma los montos totales, calcula el ticket promedio y agrupa los ingresos según el medio de pago (Efectivo vs. Transferencia).

Salida: Panel visual con indicadores numéricos (recaudación bruta, ganancia neta descontando gastos, ticket promedio) y un gráfico de torta con la distribución porcentual por medio de pago.

- Requerimiento de sistema: Ranking de Productos Más Vendidos (Gráfico de Barras)

Entrada: Rango de fechas y cantidad límite del ranking (ej. Top 5 o Top 10 productos).

Proceso: El sistema procesa el detalle de ítems de las ventas entregadas, agrupa por producto, suma las unidades vendidas y el monto generado por cada uno, ordenándolos de mayor a menor.

Salida: Visualización en pantalla de un gráfico de barras y tabla complementaria indicando posición, nombre del producto, unidades vendidas y porcentaje sobre el total.

- Requerimiento de sistema: Análisis de Franjas Horarias Pico

Entrada: Rango de fechas a evaluar.

Proceso: El sistema agrupa los pedidos entregados por franja horaria (ej. intervalos de 1 hora) y por modalidad (Mostrador vs. Delivery) para identificar los momentos de mayor demanda.

Salida: Despliegue gráfico de la curva de demanda por hora señalando el horario pico de ventas.

7. Módulo de Gestión de Notificaciones y Alertas

Requerimiento de Usuario: El Administrador requiere recibir alertas inmediatas ante eventos críticos de la operación y contar con un historial donde consultarlas.

- Requerimiento de sistema: Disparo de Notificación Push por Eventos

Entrada: Evento disparador del sistema (ingreso de nuevo pedido online, cancelación de pedido por parte del cliente o caída de stock de un producto por debajo del mínimo).

Proceso: El sistema construye el payload de notificación con título, descripción y prioridad, lo envía mediante el servicio de mensajería (FCM / canal de notificaciones Android) y guarda una copia en la base de datos local (Room).

Salida: Notificación emergente con alerta sonora/vibración en el dispositivo del Administrador que al pulsarse redirige a la pantalla correspondiente (Pedido o Producto).

- Requerimiento de sistema: Listado y Gestión de Centro de Notificaciones

Entrada: Acceso del Administrador al panel de notificaciones y filtro opcional (Todas / No leídas).

Proceso: El sistema recupera el historial de alertas almacenadas localmente, las ordena de más reciente a más antigua y permite marcarlas como leídas o limpiar el historial.

Salida: Listado en pantalla con ícono según tipo de alerta, mensaje, fecha/hora del evento y estado de lectura.
