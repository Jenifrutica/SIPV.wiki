# Sistema de Inventario y Punto de Venta (SIPV)

Backend para una tienda especializada en cómics y mangas. Separa estrictamente el **catálogo** (lo que se ofrece) del **inventario físico** (los ejemplares tangibles), controla el ciclo de vida de cada ejemplar mediante una máquina de estados y registra las operaciones de punto de venta y devoluciones.

> Proyecto final académico — backend tipo API REST con **Spring Boot 3.x** y **MongoDB Atlas**, aplicando arquitectura por capas y Programación Orientada a Objetos.

## Índice de la Wiki

| Página | Contenido |
|---|---|
| [00. Introducción](00.-Introducción) | Propósito, convenciones, audiencia, alcance, referencias |
| [01. Descripción General](01.-Descripción-General) | Vistas arquitectónicas 4+1 (contexto, funcional, lógica, desarrollo, despliegue) |
| [02. Características del Sistema](02.-Características-del-Sistema) | Módulos, historias de usuario y matriz de trazabilidad |
| [03. Requisitos no Funcionales](03.-Requisitos-no-Funcionales) | Objetivos, restricciones, RNF y atributos de calidad |
| [RESUMEN PROYECTO](RESUMEN-PROYECTO) | Resumen ejecutivo |

## Stack tecnológico

- **Lenguaje:** Java 17
- **Framework:** Spring Boot 3.x (Spring Web, Spring Data MongoDB)
- **Base de datos:** MongoDB Atlas (NoSQL, documental)
- **Build:** Maven
- **Arquitectura:** por capas (controller → service → repository → model)

## Problema que resuelve

La tienda gestionaba el inventario en hojas de cálculo y enfrentaba: venta duplicada de un mismo tomo (online vs. local), imposibilidad de rastrear de qué caja provino un ejemplar defectuoso, y falta de control sobre las reservas de títulos de alta demanda. El SIPV modela cada **Ejemplar** como un documento independiente con identidad propia (SKU) y estado controlado, lo que elimina esos problemas de raíz.
