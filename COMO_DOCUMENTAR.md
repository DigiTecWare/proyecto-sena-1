# Guía de Documentación del Proyecto

## Propósito

Este documento explica cómo deben mantenerse y actualizarse los archivos de documentación del proyecto.

Los documentos que deben mantenerse son:

- README.md
- ESTRUCTURA_PROYECTO.md
- HISTORIAL_CAMBIOS.md

Cada archivo tiene una responsabilidad específica y no deben mezclarse funciones entre ellos.

---

# README.md

## ¿Para qué sirve?

Es el documento principal del repositorio.

Permite que cualquier persona entienda rápidamente:

- Qué es el proyecto.
- Cuál es su objetivo.
- En qué estado se encuentra.
- Qué se realizó en la versión actual.

---

## Qué debe contener

- Nombre del proyecto.
- Descripción.
- Objetivo.
- Estado actual.
- Autor.
- Institución.
- Versión actual.
- Fecha de la versión actual.
- Resumen de cambios realizados en la versión actual.

---

## Qué NO debe contener

- Historial completo de versiones.
- Ubicación de archivos.
- Información de versiones antiguas.

---

## Regla importante

Cada vez que se cree una nueva versión, la sección de cambios deberá actualizarse para mostrar únicamente los cambios de esa versión.

Ejemplo:

Versión actual: 0.2

Cambios realizados:

- Se creó la carpeta Documentacion.
- Se movieron los archivos PDF.

Cuando exista la versión 0.3, esta información deberá reemplazarse por los cambios correspondientes a la versión 0.3.

---

# ESTRUCTURA_PROYECTO.md

## ¿Para qué sirve?

Mostrar la organización oficial de carpetas y archivos del proyecto.

Debe servir como guía para reconstruir la estructura original si los archivos son movidos o desorganizados.

---

## Qué debe contener

- Árbol de carpetas.
- Ubicación actual de cada archivo.
- Ubicación actual de cada carpeta.

Ejemplo:

```text
Proyecto/
│
├── README.md
├── ESTRUCTURA_PROYECTO.md
├── HISTORIAL_CAMBIOS.md
│
└── Documentacion/
    ├── Archivo1.pdf
    ├── Archivo2.pdf
    └── Archivo3.pdf
```

---

## Qué NO debe contener

- Historial de cambios.
- Versiones.
- Comentarios.
- Explicaciones de modificaciones.

---

## Cuándo actualizarlo

Actualizar únicamente cuando:

- Se cree una carpeta.
- Se elimine una carpeta.
- Se mueva un archivo.
- Se cambie el nombre de un archivo.
- Se reorganice la estructura del proyecto.

---

# HISTORIAL_CAMBIOS.md

## ¿Para qué sirve?

Registrar toda la evolución del proyecto desde la versión inicial.

---

## Qué debe contener

Cada versión registrada debe incluir:

- Número de versión.
- Fecha.
- Archivos agregados.
- Archivos modificados.
- Archivos eliminados.
- Archivos renombrados.
- Correcciones realizadas.
- Comentarios generales de la versión.

---

## Qué NO debe contener

- Información futura.
- Cambios pendientes.
- Suposiciones.

---

## Regla importante

Nunca eliminar información histórica.

Cada nueva versión debe agregarse al final del documento.

Ejemplo:

Versión 0.1

...

Versión 0.2

...

Versión 0.3

...

---

# Control de Versiones

## Versión inicial

La primera versión del proyecto será:

```text
0.1
```

---

## Incremento automático

Si no se especifica una versión, utilizar la siguiente disponible.

Ejemplos:

```text
0.1 → 0.2
0.2 → 0.3
0.3 → 0.4
...
```

---

# Resumen Rápido

| Archivo | Función |
|----------|----------|
| README.md | Información general del proyecto y cambios de la versión actual |
| ESTRUCTURA_PROYECTO.md | Ubicación de archivos y carpetas |
| HISTORIAL_CAMBIOS.md | Historial completo desde la versión 0.1 |
| COMO_DOCUMENTAR.md | Instrucciones para mantener la documentación |