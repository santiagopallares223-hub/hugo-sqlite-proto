# Migración de Hugo + SQLite a Chyrp Lite + SQLite (P1.2)

Este proyecto migra las entradas de un blog estático en Hugo/Markdown a una base de datos SQLite de **Chyrp Lite**.

## Qué se ha añadido y cambiado

- **`tools/migrar.py`**: script ETL en Python que lee los ficheros `.md` del blog, transforma sus metadatos y cuerpo al esquema de Chyrp Lite (`posts` y `post_attributes`) y los carga de forma idempotente y transaccional.
- **`tools/test_migrar.py`**: batería de 14 pruebas unitarias (`unittest`) para validar `slugify`, `fecha_chyrp`, `etiquetas_json` y `transformar` sin tocar disco ni SQLite.
- **`Makefile`**: objetivos `test` (ejecuta las pruebas) y `migrar` (lanza la migración con soporte para `DESTINO`, `SIMULACRO` y `AUTOR`).
- **Ejercicio 1 (Autor dinámico)**: lectura del campo opcional `author` en el *front matter* para asignar el `user_id` correspondiente si el usuario existe en Chyrp Lite.
- **Ejercicio 2 (Etiquetas numéricas)**: adaptación de `etiquetas_json` para replicar el comportamiento de `modules/tags/tags.php` anteponiendo `\ufe0e` a etiquetas numéricas y usando su hash MD5 como slug.
