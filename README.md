# Menú Maven

Aplicación Java de consola para gestionar alumnos y materias y calcular promedios. El código incluye servicios de alumnos/promedios y una utilidad para guardar información en archivo.

## Tecnologías

- Java y Maven.
- JUnit 5 y Mockito para pruebas (versiones declaradas en `pom.xml`).
- Maven Wrapper incluido.

## Construcción y pruebas

```bash
./mvnw test
./mvnw package
```

El punto de entrada es `com.college.menu.App`; ejecútalo desde un IDE con la clase compilada y las dependencias del proyecto.

## Estructura

- `src/main/java/com/college/menu/modelos/`: alumnos y materias.
- `src/main/java/com/college/menu/servicios/`: gestión, promedios y archivo.
- `src/main/java/com/college/menu/vistas/`: menú de consola.
- `src/test/`: pruebas de la aplicación y servicios.
