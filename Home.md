# Sistema de Inventario y Punto de Venta (SIPV)

![Java](https://img.shields.io/badge/Java%2025-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%204.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

El presente repositorio consiste en un backend para una tienda especializada en cómics y mangas. El sistema automatiza el control del catálogo de obras, la recepción de mercancía física, el ciclo de vida de cada ejemplar en tienda, la facturación y devoluciones, y la seguridad por roles de usuario.

Es un proyecto final académico a cargo de Jenifer Daniela Urbano Córdoba, los requisitos básicos a tener en cuenta son: una API REST hecha con Java y Spring Boot, persistencia en MongoDB y, de manera opcional, se implementa documentación con Swagger. Se prioriza la programación orientada a objetos para modelar el dominio y sus reglas, con arquitectura limpia por capas.

## Índice de la wiki

| Página | Contenido |
|---|---|
| [00. Introducción](00.-Introducción) | Propósito, convenciones, audiencia, alcance y referencias |
| [01. Descripción general](01.-Descripción-General) | Vistas arquitectónicas 4+1 (contexto, funcional, lógica, desarrollo, despliegue) |
| [02. Características del sistema](02.-Características-del-Sistema) | Módulos, historias de usuario y matriz de trazabilidad |
| [03. Requisitos no funcionales](03.-Requisitos-no-Funcionales) | Objetivos, restricciones, RNF y atributos de calidad |

## Módulos

Tres módulos de arquitectura (diagrama de componentes), desglosados en siete módulos funcionales:

- **Autenticación:** autenticación y usuarios (login, roles Administrador o Empleado).
- **Inventario:** catálogo (obras), recepción de mercancía y ciclo de vida del ejemplar (estados y disponibilidad).
- **Ventas:** punto de venta, devoluciones y gestión de clientes.

## Stack tecnológico

- **Lenguaje:** Java 25 (LTS)
- **Framework:** Spring Boot 4.0 (Spring Web, Spring Data MongoDB)
- **Base de datos:** MongoDB (NoSQL documental)
- **Documentación de API:** Swagger UI (springdoc)
- **Build:** Maven
- **Arquitectura:** limpia por capas (controller, service, repository, model)

## Problema que resuelve

La tienda gestionaba el inventario en hojas de cálculo y se topaba con tres problemas: vendía un mismo tomo dos veces, no podía rastrear de qué caja venía un ejemplar defectuoso y no controlaba las reservas de títulos muy pedidos. El SIPV modela cada **Ejemplar** como un documento con identidad propia (un SKU) y un estado controlado, y así corta esos problemas de raíz.
