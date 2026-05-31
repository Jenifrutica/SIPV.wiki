# RESUMEN PROYECTO

## Visión general

El **SIPV** es el backend de una tienda de cómics y mangas que reemplaza la gestión en hojas de cálculo. Su idea central: **separar el catálogo del inventario físico** y dar a cada libro físico identidad propia (un **Ejemplar** con **SKU**) y un **estado** controlado.

## Problema → Solución

| Problema actual | Solución del SIPV |
|---|---|
| Se vende online un tomo ya vendido en local. | Cada Ejemplar es un documento con estado; solo los `EN_EXHIBICION` se cuentan como disponibles. |
| No se rastrea de qué caja vino un defectuoso. | Entidad `Recepcion` (lote/caja); cada Ejemplar guarda su `loteId`. |
| Sin control de reservas. | Estado `RESERVADO_CLIENTE` ligado a un `clienteId`; no se vende a otro cliente. |
| Stock manual y propenso a error. | Disponibilidad por **conteo dinámico** (`countByObraIdAndEstado`), sin aritmética. |

## Decisiones de diseño clave

1. **Dominio rico para el estado:** el Ejemplar expone `exhibir()`, `reservar()`, `procesarVenta()`, etc.; **no** existe `setEstado()` público.
2. **Recibo inmutable + Devolución separada:** la devolución crea su propio documento y no muta el recibo.
3. **Colecciones independientes** en MongoDB (Obra ≠ Ejemplar), sin embeber.
4. **POO básica:** herencia `Usuario → Administrador / Empleado` con polimorfismo en los permisos.
5. **Arquitectura por capas** idéntica al material del curso (controller / dto / service / repository / model).

## Stack

`Java 17` · `Spring Boot 3.x` · `Spring Data MongoDB` · `MongoDB Atlas` · `Maven`

## Diagramas (UML 2.5.1)

| Vista | Diagrama |
|---|---|
| Funcional | [Componentes](https://raw.githubusercontent.com/wiki/NicoalsD/JENIREFFIJOEFIJOAFIOD/diagrams/componentes.png) |
| Lógica | [Clases](https://raw.githubusercontent.com/wiki/NicoalsD/JENIREFFIJOEFIJOAFIOD/diagrams/clases.png) |
| Desarrollo | [Capas](https://raw.githubusercontent.com/wiki/NicoalsD/JENIREFFIJOEFIJOAFIOD/diagrams/desarrollo.png) |
| Despliegue | [Producción](https://raw.githubusercontent.com/wiki/NicoalsD/JENIREFFIJOEFIJOAFIOD/diagrams/despliegue.png) |

## Alcance

- **Incluye:** catálogo, recepción/trazabilidad, máquina de estados, punto de venta, devoluciones, clientes, usuarios y roles.
- **Excluye:** pagos reales, factura electrónica, envíos, frontend y control de concurrencia avanzado.

## Estado del proyecto

Fase actual: **diseño** (wiki + diagramas UML). Siguiente fase: implementación del backend siguiendo estas vistas.
