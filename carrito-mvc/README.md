# Carrito de compras – Testing manual

Tienda online desarrollada en **ASP.NET Core MVC** como proyecto académico en ORT.
Permite comprar productos con stock por sucursal, con tres roles: visitante, cliente y empleado.

## Mi rol
Participé del desarrollo y me encargué del testing manual de la aplicación.

## Qué se probó
Recorrido completo de la aplicación con los tres roles:
- **Visitante:** navegación, catálogo y agregado al carrito sin sesión.
- **Cliente:** carrito, compra, Mis compras y Mis datos.
- **Empleado:** ABM de productos, sucursales, categorías, marcas, empleados y clientes, y compras del mes.

## Resultados
- **10 pruebas OK**, entre ellas: menú según el rol, bloqueo de productos pausados,
  compra sin stock en ninguna sucursal y compra completa con código, fecha, sucursal y detalle.
- **18 observaciones** clasificadas por tipo y prioridad (P0 a P3):

| Tipo | Cantidad |
|---|---|
| Bug | 5 |
| Visual | 5 |
| Mejora | 4 |
| Seguridad | 1 |
| Requisito | 1 |
| Validación | 1 |
| Datos | 1 |

Algunos hallazgos destacados:
- **P0:** al agregar un producto sin sesión, después del login el producto no se agrega al carrito.
- **P0:** editar un empleado le rompe el login.
- **P1:** el botón "Inicializar Base de Datos" lo puede ver cualquier usuario.
- **P2:** el campo Teléfono acepta valores inválidos como "123".

## Registro de pruebas
- [Matriz de pruebas en Google Sheets]([PEGAR-LINK-DE-LA-HOJA](https://docs.google.com/spreadsheets/d/1IoOOt6mGZdQePGshtYU2hXMPiZUXDpZLWklqHd5PKb8/edit?usp=sharing)): casos, observaciones, prioridad y estado.
- [Tablero de Trello](https://trello.com/invite/b/6b207b9b42e2f5a8725e5427/ATTI2a572585557e2c6f8eb7434e48ba2017E3AE97BC/mvc-carrito-de-compras): seguimiento de bugs (pendientes, en análisis y hechos).
- `casos-de-prueba.csv`: copia de la matriz dentro del repo.
- [Mejoras implementadas](mejoras-implementadas.md): bugs corregidos con causa, solución y evidencia.

## Herramientas
Google Sheets · Trello · Postman · GitHub · Visual Studio
## Archivos
- `casos-de-prueba.csv`: observaciones y pruebas completas
- `evidencias/`: capturas
- ## Mejoras implementadas
Se corrigieron 10 observaciones, incluidos 2 bugs críticos (P0).
Ver el detalle en [mejoras-implementadas.md](mejoras-implementadas.md).
