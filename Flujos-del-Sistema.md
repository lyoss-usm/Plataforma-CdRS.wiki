# Índice

- [1. Flujos de Negocio (Préstamos)](#1-flujos-de-negocio-préstamos)
  - [1.1 Solicitudes Web](#11-solicitudes-web)
  - [1.2 Préstamos General](#12-préstamos-general)
  - [1.3 Préstamo en Juntas Masivas (Cajero)](#13-préstamo-en-juntas-masivas-cajero)
  - [1.4 Devolución y Revisión](#14-devolución-y-revisión)
- [2. Flujos de Inventario](#2-flujos-de-inventario)
  - [2.1 Creación/Edición de un Juego y Ejemplar](#21-creaciónedición-de-un-juego-y-ejemplar)
  - [2.2 Auto-completado desde BGG](#22-auto-completado-desde-bgg)
  - [2.3 Juegos Externos](#23-juegos-externos)
  - [2.4 Lectura y Despliegue de Catálogo](#24-lectura-y-despliegue-de-catálogo)
- [3. Flujos de Administración (Usuarios y Moderación)](#3-flujos-de-administración-usuarios-y-moderación)
  - [3.1 Gestión de Usuarios del Staff](#31-gestión-de-usuarios-del-staff)
  - [3.2 Invitación y Alta de nuevo Staff](#32-invitación-y-alta-de-nuevo-staff)
  - [3.3 Permisos por rol](#33-permisos-por-rol)
  - [3.4 Baneo de Usuarios (temporal y permanente)](#34-baneo-de-usuarios-temporal-y-permanente)
- [4. Flujos de Datos (Exportables)](#4-flujos-de-datos-exportables)
  - [4.1 Exportación de Datos a CSV](#41-exportación-de-datos-a-csv)
  - [4.2 Métricas Rápidas (dashboard)](#42-métricas-rápidas-dashboard)

---

# 1. Flujos de Negocio (Préstamos)

Flujos que cubren el ciclo de vida operativo de los préstamos: desde que el sansano solicita por la
web o se presenta en el mesón, hasta que el ejemplar vuelve a estar disponible. Todos los préstamos
pasan por una `Solicitud` (único puente hacia el `Ejemplar`); la diferencia entre flujos está en el
**canal de origen** (web vs presencial) y en el **contexto operativo** (general vs junta). Formalizan
el flujo humano descrito en [Introducción](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Introduccion),
ahora con los estados y transiciones del [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos).

## 1.1 Solicitudes Web
## 1.2 Préstamos General
## 1.3 Préstamo en Juntas Masivas (Cajero)
## 1.4 Devolución y Revisión

# 2. Flujos de Inventario

Flujos que gestionan el catálogo interno y su despliegue: alta/edición de Juegos y Ejemplares,
autocompletado desde la API de BGG (con carátulas almacenadas en Supabase Storage), el tratamiento
de Juegos Externos y la lectura/despliegue del catálogo al público. Se apoyan en la división de
responsabilidades vigente: **el proxy BGG escribe/enriquece**, **Supabase Storage (bucket público
`portadas`) sirve las imágenes** y **la base de datos solo guarda la ruta relativa** en
`"Juego".pathImagen`.

## 2.1 Creación/Edición de un Juego y Ejemplar
## 2.2 Auto-completado desde BGG
## 2.3 Juegos Externos
## 2.4 Lectura y Despliegue de Catálogo

# 3. Flujos de Administración (Usuarios y Moderación)

Flujos que gestionan el equipo humano del club y la seguridad del servicio: desde la invitación y
alta de nuevo staff, pasando por la asignación de permisos por rol, hasta el baneo temporal o
permanente de usuarios. Se respaldan en el [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos)
(`Cargo`, `Permiso` y `Suspension`) y en las políticas de Row Level Security descritas en el Core.

## 3.1 Gestión de Usuarios del Staff
## 3.2 Invitación y Alta de nuevo Staff
## 3.3 Permisos por rol
## 3.4 Baneo de Usuarios (temporal y permanente)

# 4. Flujos de Datos (Exportables)

Flujos que transforman los datos operativos de la plataforma en insumos externos y vistas rápidas:
la exportación a CSV para análisis con herramientas como NumPy/Pandas y las métricas rápidas del
panel. Reutilizan la misma información de las secciones 1 y 3 sin escribir sobre ella.

## 4.1 Exportación de Datos a CSV
## 4.2 Métricas Rápidas (dashboard)