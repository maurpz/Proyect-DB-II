# Informe de avance del proyecto

## 1. Formación, lenguaje y entorno
- Grupo de trabajo conformado para el desarrollo del proyecto de base de datos.
- Se eligió C++ como lenguaje principal por su control de memoria, manejo de punteros y estructuras de datos de bajo nivel.
- El entorno de desarrollo es Linux con VS Code, organizando el código en `src/` y separando pruebas en `test/`.

## 2. Repositorio Git
- El proyecto está versionado con Git desde el inicio para controlar cambios y colaboración.
- La estructura del repositorio distingue claramente el código fuente (`src/`), los datos de prueba (`data/`), y el almacenamiento persistente (`db_storage/`).
- La carpeta `test/` contiene casos de prueba específicos para validación de lectura y escritura en disco.

## 3. Persistencia básica
- La persistencia se implementó principalmente en `src/disck/DisckManager.cpp` y `src/disck/Disck.cpp`.
- `DisckManager::saveFile` escribe datos en bloques de disco, mientras que `DisckManager::getBlockByNumber` permite recuperar bloques almacenados.
- La implementación incluye manejo de espacio libre y actualización de bloques con `updateFile`.
- Este módulo también administra índices de archivos y ubicación de bloques en disco, apoyando la persistencia de estructuras mayores.

## 4. Estructura de páginas de tamaño fijo
- El diseño de páginas está definido en `src/storage/Page.h`, con un encabezado `Header` que registra:
  - `elements`: número de elementos en la página.
  - `pd_lower` y `pd_upper`: límites del espacio libre dentro de la página.
- El tamaño de página es gestionado en `src/buffer/Buffer.h` mediante `PAGE_SIZE`.
- En `src/buffer/BufferManager.cpp` se implementan funciones para:
  - cargar páginas desde disco (`loadPage`),
  - crear nuevas páginas (`newPage`),
  - sincronizar páginas sucias con disco (`flushPage`).
- `BufferManager` también incluye un esquema inicial de política LRU para expulsar páginas cuando el buffer está lleno.

## 5. Pruebas funcionales y verificación
- La carpeta `test/` contiene pruebas de bajo nivel para verificar lectura y escritura en binarios:
  - `01_read_write_bin_files.cpp`
  - `02_write_header_page.cpp`
  - `03_read_header_page.cpp`
  - `04_write_line_pointer.cpp`
  - `t01.moving_in_binary_file.cpp`
- Estas pruebas se enfocan en la estructura interna de páginas y en la validación de los offsets y metadatos de cada registro.
- En `test/bin/` y `test/out/` se guardan archivos de prueba y resultados generados:
  - `test/bin/t01.bin`: datos binarios de prueba.
  - `test/out/t01.out`: salida funcional resultante de la prueba.
- La existencia de estos archivos demuestra que el proyecto ya realiza pruebas concretas de escritura y lectura en disco.

## 6. Avance general
- El proyecto ya cuenta con una implementación inicial de persistencia en disco y una estructura de páginas fijas.
- Se ha validado el flujo de escritura/lectura de páginas mediante pruebas en `test/` y archivos de salida asociados.
- El siguiente paso lógico es integrar estas pruebas con las capas superiores del sistema (buffer, catálogo e índices), y ampliar la cobertura de validación para operaciones de inserción, borrado y actualización.

## 7. Observaciones
- Aunque el código ya gestiona bloques de disco y páginas de tamaño fijo, algunas áreas pueden requerir refinamiento, como la gestión de errores y la documentación interna.
- El reporte de avance está diseñado para mostrar el estado actual del prototipo sin entrar en detalles de implementación excesivos.
