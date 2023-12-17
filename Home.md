### <details><summary>Introducción</summary>

Este documento proporciona información esencial sobre el proyecto Spring Boot desarrollado para AutoSA por el equipo del grupo 13 de la cátedra de Programación Avanzada en la Facultad Regional de Villa María.
</details>

### <details><summary>Requisitos Funcionales del Sistema</summary>

1. **Gestión de Clientes:**
   - Listar Clientes
   - Crear Cliente
   - Actualizar Cliente
   - Eliminar Cliente
   - Buscar Cliente por DNI

2. **Gestión de Vehículos:**
   - Listar Vehículos
   - Crear Vehículo
   - Actualizar Vehículo
   - Eliminar Vehículo
   - Buscar Vehículo por Patente
   - Listar Vehículos por Cliente

3. **Gestión de Marcas y Modelos:**
   - Listar Marcas y Modelos
   - Crear Marca
   - Actualizar Marca
   - Eliminar Marca
   - Buscar Marca por Nombre
   - Crear Modelo
   - Actualizar Modelo
   - Eliminar Modelo
   - Listar Modelos por Marca

4. **Gestión de Servicios:**
   - Listar Servicios
   - Crear Servicio
   - Actualizar Servicio
   - Eliminar Servicio

5. **Gestión de Órdenes de Trabajo:**
   - Listar Órdenes de Trabajo
   - Crear Orden de Trabajo
   - Actualizar Orden de Trabajo
   - Eliminar Orden de Trabajo
   - Buscar Orden de Trabajo por ID
   - Obtener Última Orden de Trabajo

6. **Gestión de Detalles de Órdenes de Trabajo:**
   - Listar Detalles de Órdenes de Trabajo
   - Crear Detalle de Orden de Trabajo
   - Actualizar Detalle de Orden de Trabajo
   - Eliminar Detalle de Orden de Trabajo

7. **Gestión de Personal de Trabajo:**
   - Listar Personal de Trabajo
   - Crear Personal de Trabajo
   - Actualizar Personal de Trabajo
   - Eliminar Personal de Trabajo

8. **Gestión de Técnicos:**
   - Listar Técnicos
   - Crear Técnico
   - Actualizar Técnico
   - Eliminar Técnico
   - Buscar Técnico por DNI
   - Buscar Técnico por ID
   - Buscar Técnicos por Nombre

9. **Generación de Facturas:**
   - Crear Factura
   - Asociar Servicios a Factura
   - Calcular Total de Factura
   - Aplicar Alícuota de Marca a la Factura
   - Visualizar Detalles de Factura
   - Descargar Factura
</details>

### <details><summary>Repositorio</summary>

[Enlace al Repositorio en GitHub](https://github.com/AgustinBartoloni/Auto-S.A)
</details>

### <details><summary>Configuración y Tecnologías Utilizadas</summary>

**BackEnd:**
- Java JDK 17
- Maven 3.1.3
- Sistema Operativo: Windows, macOS o Linux
- Servidor MySQL
- Hibernate, JPA
- XAMPP

**Pruebas del BackEnd:**
- JUnit 5
- Mockito

**Herramientas de Testing del BackEnd:**
- Postman

**FrontEnd:**
- HTML5, CSS, Bootstrap 5, JavaScript
</details>

### <details><summary>Configuración de la base de datos</summary>

*La configuración de la base de datos se realiza utilizando Hibernate en conjunto con JPA, generando automáticamente las tablas a partir de las clases de entidad de Java.*
</details>

### <details><summary>Estructura del Proyecto</summary>

El proyecto sigue una estructura estándar de paquetes y módulos de Spring Boot.
</details>

### <details><summary>Configuración de la Base de Datos y Creación Automática de Tablas</summary>

La gestión de la base de datos se realiza con Hibernate y JPA. Las tablas se generan automáticamente a partir de las clases de entidad de Java. La creación se efectúa utilizando el Gestor de base de datos MySQL.
</details>

### <details><summary>Diagrama de Entidad-Relación (DER)</summary>

[Insertar Diagrama de Entidad-Relación aquí]
</details>

### <details><summary>Pruebas</summary>

Para ejecutar pruebas de integración con la base de datos MySQL, asegúrate de configurar una base de datos de prueba y ajustar la configuración en "application.properties".
</details>

### <details><summary>Despliegue</summary>

Para el despliegue en entorno de producción, sigue las prácticas recomendadas de empaquetado y despliegue de Spring Boot. Configura la base de datos de producción según las necesidades específicas.
</details>

### <details><summary>Dependencias de Maven</summary>

Asegúrate de que las dependencias en el archivo `pom.xml` estén correctamente configuradas y actualizadas.
</details>

### <details><summary>Pruebas Unitarias para Controladores y Servicios</summary>

**ClienteControllerTest:**
1. createCliente
2. findAll
3. updateCliente
4. deleteCliente
5. findById
6. findByDni
7. findByNombre

**MarcaControllerTest, ModeloControllerTest, ServicioControllerTest, TecnicoControllerTest:**
1. findAll
2. create
3. update
4. delete
5. findByNombre (si aplica)
</details>

### <details><summary>Ejecución del Proyecto</summary>

1. Clonar el repositorio del proyecto:
   ```
   git clone https://github.com/AgustinBartoloni/Auto-S.A.git
   ```

2. Navegar al directorio raíz del proyecto:
   ```
   cd Auto-S.A
   ```

3. Ejecutar el siguiente comando Maven para compilar y ejecutar la aplicación:
   ```
   mvn spring-boot:run
   ```
</details>


