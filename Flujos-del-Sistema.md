# Índice

- [1. Flujos de Negocio (Préstamos)](#1-flujos-de-negocio-préstamos)
  - [1.1 Préstamos General](#11-préstamos-general)
  - [1.2 Préstamo en Juntas Masivas (Cajero)](#12-préstamo-en-juntas-masivas-cajero)
  - [1.3 Devolución y Revisión](#13-devolución-y-revisión)
  - [1.4 Juegos Externos](#14-juegos-externos)
  - [1.5 Solicitudes Web](#15-solicitudes-web)
- [2. Flujos Técnicos (Imágenes y BGG)](#2-flujos-técnicos-imágenes-y-bgg)
  - [2.1 Creación/Edición de un Juego con Portada](#21-creaciónedición-de-un-juego-con-portada)
  - [2.2 Auto-completado desde BGG](#22-auto-completado-desde-bgg)
  - [2.3 Lectura y Despliegue de Imágenes](#23-lectura-y-despliegue-de-imágenes)
- [3. Flujos de Administración (Usuarios y Moderación)](#3-flujos-de-administración-usuarios-y-moderación)
  - [3.1 Gestión de Usuarios del Staff](#31-gestión-de-usuarios-del-staff)
  - [3.2 Invitación y Alta de nuevo Staff](#32-invitación-y-alta-de-nuevo-staff)
  - [3.3 Permisos por rol](#33-permisos-por-rol)
  - [3.4 Baneo de Usuarios (temporal y permanente)](#34-baneo-de-usuarios-temporal-y-permanente)
- [4. Flujos de Datos (Exportables)](#4-flujos-de-datos-exportables)
  - [4.1 Exportación de Datos a CSV](#41-exportación-de-datos-a-csv)
  - [4.2 Métricas Rápidas (dashboard)](#42-métricas-rápidas-dashboard)

---

# 1. Flujos de Negocio (Prestamos)

Flujos que cubren el ciclo de vida operativo de los prestamos y solicitudes: desde que el sansano solicita por la web o se presenta en el mesón, hasta que el ejemplar vuelve a estar disponible. Formalizan el flujo humano descrito en [Introducción](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Introduccion), ahora con los estados y transiciones del [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos).

## 1.1 Prestamos General
## 1.2 Préstamo en Juntas Masivas (Cajero)
## 1.3 Devolución y Revisión
## 1.4 Juegos Externos
## 1.5 Solicitudes Web

# 2. Flujos Técnicos (Imágenes y BGG)

Los flujos técnicos describen cómo la plataforma maneja las imágenes de las portadas y la integración con la API de BGG. Se apoyan en una clara división de responsabilidades: el proxy BGG escribe/enriquece (autocompleta datos y carátulas), mientras que Supabase Storage (bucket público portadas) sirve las imágenes al navegador; la base de datos solo guarda la ruta relativa en `"Juego".pathImagen`.

## 2.1 Creación/Edición de un Juego con Portada
## 2.2 Auto-completado desde BGG
## 2.3 Lectura y Despliegue de Imágenes

# 3. Flujos de Administración (Usuarios y Moderación)

Flujos que gestionan el equipo humano del club y la seguridad del servicio: desde la invitación y alta de nuevo staff, pasando por la asignación de permisos por rol, hasta el baneo temporal o permanente de usuarios. Se respaldan en el [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos) (`Cargo`, `Permiso` y `Suspension`) y en las políticas de Row Level Security descritas en el Core.

## 3.1 Gestión de Usuarios del Staff
## 3.2 Invitación y Alta de nuevo Staff
## 3.3 Permisos por rol
## 3.4 Baneo de Usuarios (temporal y permanente)

# 4. Flujos de Datos (Exportables)

Flujos que transforman los datos operativos de la plataforma en insumos externos y vistas rápidas: la exportación a CSV para análisis con herramientas como NumPy/Pandas y las métricas rápidas del panel. Reutilizan la misma información de las secciones 1 y 3 sin escribir sobre ella.

## 4.1 Exportación de Datos a CSV
## 4.2 Métricas Rápidas (dashboard) 
