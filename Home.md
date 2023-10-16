# Documentación del Proyecto

## Introducción

Este documento proporciona información esencial sobre el proyecto Spring Boot desarrollado por el equipo del proyecto [Nombre del Proyecto]. Este proyecto utiliza Java como lenguaje de programación principal, junto con el framework de persistencia Hibernate, una base de datos MySQL para almacenar datos y Maven para la gestión de dependencias. 

Desarrollado por los integrantes del grupo 13 de la cátedra Programación Avanzada en la Facultad Regional de Villa María.

## Entrega 1: Producto Mínimo Viable (PMV)

La primera entrega está programada para el 11 de septiembre y debe incluir las siguientes funcionalidades como parte del Producto Mínimo Viable (PMV):

1. **Alta, Baja y Modificación (ABM) de Marca**
   - **Descripción:** Permite gestionar marcas de vehículos, incluyendo la creación, eliminación y actualización de registros.

2. **Alta, Baja y Modificación (ABM) de Modelo**
   - **Descripción:** Permite gestionar modelos de vehículos, incluyendo la creación, eliminación y actualización de registros.

3. **Alta, Baja y Modificación (ABM) de Vehículo**
   - **Descripción:** Permite gestionar vehículos con datos mínimos, incluyendo patente, marca y modelo. Incluye la creación, eliminación y actualización de registros.

4. **Alta, Baja y Modificación (ABM) de Cliente**
   - **Descripción:** Permite gestionar clientes, incluyendo la creación, eliminación y actualización de registros.

5. **Alta, Baja y Modificación (ABM) de Técnico**
   - **Descripción:** Permite gestionar técnicos, incluyendo la creación, eliminación y actualización de registros.

## Entrega 2

**Requisitos Fundamentales:**

1. **Validaciones Necesarias:** El sistema debe contar con las validaciones necesarias para su correcto funcionamiento.
2. **Repositorio:** La entrega debe estar alojada en un repositorio para facilitar el acceso y la colaboración.
3. **Documentación Asociada:** Asegúrate de que la entrega incluya documentación asociada que describa la funcionalidad y cómo utilizar el sistema.

**Presentaciones Previas:**

Recuerda que puedes hacer presentaciones previas para asegurarte de que el progreso se ajusta a las expectativas.

## Anexo: Funcionalidades Requeridas

### Gestión de Clientes

**Historia de Usuario 1: Registro de Datos de Cliente**

- **Descripción:** Como usuario, quiero poder registrar los datos de un nuevo cliente en el sistema, incluyendo nombre, dirección, información de contacto y registros de servicios anteriores, para mantener un historial completo.

**Criterios de Aceptación:**

- El sistema debe permitir el registro de nuevos clientes, solicitando información como nombre, dirección, número de teléfono y dirección de correo electrónico.
- Debe ser posible acceder y modificar la información del cliente en cualquier momento.
- Los datos del cliente deben estar almacenados de manera segura y protegidos contra accesos no autorizados.

**Historia de Usuario 2: Información Adicional del Cliente**

- **Descripción:** Como usuario, quiero tener la capacidad de agregar información adicional del cliente, como su licencia de conducir o el modelo de su automóvil, para tener detalles relevantes a mano.

**Historia de Usuario 3: Búsqueda y Filtrado de Clientes**

- **Descripción:** Como usuario, quiero poder buscar y filtrar la lista de clientes según criterios como nombre o fecha de última visita, para acceder rápidamente a la información necesaria.

### Gestión de Registros de Vehículos

**Historia de Usuario 4: Creación de Órdenes de Trabajo**

- **Descripción:** Como usuario, quiero poder crear una orden de trabajo para cada vehículo que ingresa al taller, registrando los datos del cliente, los servicios solicitados y cualquier otra información relevante.

**Criterios de Aceptación:**

- El sistema debe permitir la creación de órdenes de trabajo, solicitando la información del vehículo, como la marca, modelo, año y patente.
- Debe ser posible registrar los servicios solicitados por el cliente, así como cualquier información adicional relevante, como problemas específicos o instrucciones especiales.
- El sistema debe generar automáticamente un número de orden de trabajo único para cada registro.

## Repositorio

[Enlace al Repositorio del Proyecto](https://github.com/AgustinBartoloni/Auto-S.A)

## Requisitos del Sistema

**BackEnd**

- Java JDK 17.0.8
- Maven 3.1.3
- Sistema Operativo: Windows, macOS o Linux.
- Servidor MySQL instalado y configurado.
- Hibernate, JPA
- XAMPP: Se recomienda instalar XAMPP para crear un entorno de desarrollo local completo que incluye Apache (para el servidor web), MySQL (para la base de datos).
- Postman (Para la prueba de las funcionalidades del backend).

**FrontEnd**

- HTML5
- CSS
- Bootstrap 5
- JavaScript

## Configuración de la Base de Datos

### Estructura del Proyecto

El proyecto sigue una estructura de paquetes y módulos estándar de Spring Boot. Aquí está la estructura principal del proyecto:

![image](https://github.com/gerbaudo19/Auto-S.A-main/assets/67245961/f7251c56-7637-4826-a7fd-7cb1f87ff545)


### Configuración de la Base de Datos y Creación Automática de Tablas

Para la gestión de la base de datos en este proyecto, se utiliza Hibernate en conjunto con JPA (Java Persistence API). Esto permite que las tablas de la base de datos se generen automáticamente en función de las clases de entidad de Java que hemos definido en el código. Solo se realiza la creación de la base de datos con el Gestor de base de datos MySQL para su conexión.

![image](https://github.com/gerbaudo19/Auto-S.A-main/assets/67245961/eaaa4369-f0ea-4e24-afbb-3b2b1b3cedb9)


### Diagrama de Entidad-Relación (DER)

![image](https://github.com/gerbaudo19/Auto-S.A-main/assets/67245961/e7ce9e65-b76e-4685-b7f0-efba4d7cce38)

### Pruebas

Para ejecutar las pruebas de integración que involucran la base de datos MySQL, asegúrate de tener una base de datos de prueba configurada correctamente y modifica la configuración de prueba en `application.properties`.

### Despliegue

Para desplegar la aplicación en un entorno de producción, sigue las prácticas recomendadas de empaquetado y despliegue de Spring Boot. Asegúrate de configurar la base de datos de producción según las necesidades específicas.

Esta documentación proporciona una visión general del proyecto Spring Boot y su configuración básica. Asegúrate de mantenerla actualizada a medida que el proyecto evoluciona y cambia.

## Dependencias de Maven

![image](https://github.com/gerbaudo19/Auto-S.A-main/assets/67245961/37246255-5247-4091-9a23-b0710813447b)


