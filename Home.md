# Sistema de Inventario y Punto de Venta (SIPV)

![Java](https://img.shields.io/badge/Java%2025-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%204.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB%20Atlas-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

Backend para una tienda especializada en cómics y mangas. El sistema separa el **catálogo** (lo que se ofrece) del **inventario físico** (los ejemplares tangibles), controla el ciclo de vida de cada ejemplar con una máquina de estados y registra las operaciones de punto de venta y devoluciones.

Es un proyecto final académico: una API REST hecha con Spring Boot y MongoDB Atlas, con arquitectura por capas y programación orientada a objetos.

## Índice de la wiki

| Página | Contenido |
|---|---|
| [00. Introducción](00.-Introducción) | Propósito, convenciones, audiencia, alcance y referencias |
| [01. Descripción general](01.-Descripción-General) | Vistas arquitectónicas 4+1 (contexto, funcional, lógica, desarrollo, despliegue) |
| [02. Características del sistema](02.-Características-del-Sistema) | Módulos, historias de usuario y matriz de trazabilidad |
| [03. Requisitos no funcionales](03.-Requisitos-no-Funcionales) | Objetivos, restricciones, RNF y atributos de calidad |

## Stack tecnológico

- **Lenguaje:** Java 25 (LTS)
- **Framework:** Spring Boot 4.0 (Spring Web, Spring Data MongoDB)
- **Base de datos:** MongoDB Atlas (NoSQL documental)
- **Build:** Maven
- **Arquitectura:** por capas (controller, service, repository, model)

## Problema que resuelve

La tienda gestionaba el inventario en hojas de cálculo y se topaba con tres problemas: vendía un mismo tomo dos veces (online y local), no podía rastrear de qué caja venía un ejemplar defectuoso y no controlaba las reservas de títulos muy pedidos. El SIPV modela cada **Ejemplar** como un documento con identidad propia (un SKU) y un estado controlado, y así corta esos problemas de raíz.
