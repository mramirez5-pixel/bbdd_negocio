# bbdd_negocio# BBDD_NEGOCIO - Academia Online

## 1. Necesidad de negocio

Se desarrolla una base de datos para una academia online que necesita gestionar:
- Estudiantes
- Profesores
- Cursos
- Inscripciones
- Pagos

La base de datos permite controlar qué estudiantes están inscritos en qué cursos, 
qué profesor imparte cada curso y los pagos realizados.

## 2. Diseño de la base de datos

Se han seguido los siguientes pasos:

1. Identificación de entidades principales:
   - Estudiantes
   - Profesores
   - Cursos
   - Pagos

2. Identificación de relaciones:
   - Relación muchos a muchos entre estudiantes y cursos.
   - Se crea la tabla intermedia "inscripciones".

3. Definición de claves primarias y foráneas.
4. Normalización básica para evitar redundancia.
5. Creación del script en MariaDB compatible con XAMPP.

## 3. Requisitos cumplidos

- 5 tablas
- 1 tabla intermedia
- Mínimo 4 atributos por tabla
- Claves primarias y foráneas correctamente definidas
- Script ejecutable en MariaDB
