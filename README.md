# StudyPlanner

Sistema integral para la gestión y organización de actividades académicas universitarias.

## Introducción / Contexto

Descripción del problema: Los estudiantes enfrentan dificultades para centralizar y organizar múltiples tareas, materias y fechas de entrega, lo que deriva en una gestión ineficiente del tiempo académico.

Justificación: Es relevante para optimizar el rendimiento académico, reducir la carga cognitiva y asegurar el cumplimiento de los compromisos escolares mediante una herramienta digital centralizada.

Descripción del dominio: El sistema actúa como un organizador académico que permite a los estudiantes gestionar su perfil, sus asignaturas (materias) y el seguimiento detallado de las tareas asociadas a cada una.

## Objetivos

**Objetivo General**

Implementar una aplicación web para la gestión eficiente de tareas académicas que permita a los estudiantes organizar y priorizar sus actividades escolares.

**Objetivos Específicos**

- Diseñar un modelo de datos basado en entidades relacionales (Estudiante, Materia, Tarea).

- Desarrollar servicios de backend con Spring Boot para el manejo de operaciones CRUD.

- Implementar auditoría automática mediante timestamps en todas las entidades del dominio.

- Documentar la arquitectura del sistema mediante diagramas de clases UML v1.

## Alcance del Proyecto (Scope)

**Qué se va a desarrollar:**

- Módulos de registro y gestión de usuarios (Estudiantes).

- Gestión de asignaturas y su relación con el estudiante.

- CRUD completo para tareas académicas con validaciones.

**Qué NO se va a desarrollar:**

- Sistemas de autenticación externa (OAuth).

- Módulos de analítica avanzada o gráficos de rendimiento.

- Integración con plataformas de terceros o calendarios externos.

## Tecnologías y Herramientas (Tech Stack)

**Backend:** Spring Boot 3.4.x, Java 21, Spring Data JPA.

**Frontend:** React, javaScript, HTML, CSS

**Base de datos:** H2 (Desarrollo) / PostgreSQL (Producción).

**Otras herramientas:** Git, GitHub, Postman.

## Integrantes del Equipo

*Nombre:* David Andrés Marín Cano

*Rol principal:* Líder / Backend

*Usuario GitHub:* david98m

*Nombre:* Manuela Sánchez Sepúlveda

*Rol principal:* Frontend Lead

*Usuario GitHub:* manusanchez777

## Diagrama de Clases del Dominio (v1)

*Diagrama inicial del modelo de dominio – versión 1. Se actualizará en futuras entregas.*

![alt text](diagrama-dominio-v1.png)

## Instrucciones de Instalación y Ejecución (para desarrolladores)

1. Clonar el repositorio

git clone https://github.com/david98m/sistema-gestor-tareas-grupo-3.git

2. Entrar al directorio

cd sistema-gestor-tareas-grupo-3

3. Configurar base de datos en src/main/resources/application-dev.properties

spring.datasource.url=jdbc:postgresql://db.prisma.io:5432/postgres?sslmode=require
spring.datasource.username=786b56df47a08e468d9873973b1d526609826b20b54f587ff77fe8a9284198f1
spring.datasource.password=sk_UjU-_0N5-A4cqOdPyO4UJ
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update

4. Ejecutar la aplicación

./mvnw spring-boot:run

O desde el IDE: Run -> GestorTareasGrupo3Application.java 