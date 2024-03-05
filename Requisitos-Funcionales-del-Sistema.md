<details>
<summary>1. Gestión de Clientes</summary>

- **Listar Clientes:** El sistema permitirá obtener la lista de todos los clientes registrados.
- **Crear Cliente:** Se podrá agregar un nuevo cliente al sistema con información como nombre, apellido, DNI, teléfono, email, domicilio y fecha de registro.
- **Actualizar Cliente:** Se permitirá modificar la información de un cliente existente mediante su identificador único.
- **Eliminar Cliente:** El sistema posibilitará la eliminación de un cliente existente a través de su identificador único.
- **Buscar Cliente por DNI:** Se podrá buscar un cliente por su número de DNI.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/d022ff50-368d-4919-9963-6bd72058475f)

</details>

<details>
<summary>2. Gestión de Vehículos</summary>

- **Listar Vehículos:** Se permitirá obtener la lista de todos los vehículos registrados.
- **Crear Vehículo:** El sistema permitirá agregar un nuevo vehículo asociado a un cliente, proporcionando información como modelo, año, kilometraje y patente.
- **Actualizar Vehículo:** Se podrá modificar la información de un vehículo existente mediante su identificador único.
- **Eliminar Vehículo:** Se permitirá la eliminación de un vehículo existente a través de su identificador único.
- **Buscar Vehículo por Patente:** Se podrá buscar un vehículo por su número de patente.
- **Listar Vehículos por Cliente:** El sistema permitirá obtener la lista de vehículos asociados a un cliente específico.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/918926cb-2cde-41a9-9d96-a58797efa504)

</details>

<details>
<summary>3. Gestión de Marcas y Modelos</summary>

- **Listar Marcas y Modelos:** Se permitirá obtener la lista de todas las marcas y modelos registrados.
- **Crear Marca:** El sistema permitirá agregar una nueva marca.
- **Actualizar Marca:** Se podrá modificar la información de una marca existente mediante su identificador único.
- **Eliminar Marca:** Se permitirá la eliminación de una marca existente a través de su identificador único.
- **Buscar Marca por Nombre:** Se podrá buscar una marca por su nombre.
- **Crear Modelo:** El sistema permitirá agregar un nuevo modelo asociado a una marca, proporcionando información como el nombre del modelo.
- **Actualizar Modelo:** Se podrá modificar la información de un modelo existente mediante su identificador único.
- **Eliminar Modelo:** Se permitirá la eliminación de un modelo existente a través de su identificador único.
- **Listar Modelos por Marca:** El sistema permitirá obtener la lista de modelos asociados a una marca específica.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/285401c9-10b8-47b1-ab68-0b1bc76d84e8)

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/d459005d-7569-4626-9d7b-0afa6296cc0b)

</details>

<details>
<summary>4. Gestión de Servicios</summary>

- **Listar Servicios:** Se permitirá obtener la lista de todos los servicios registrados.
- **Crear Servicio:** El sistema permitirá agregar un nuevo servicio, proporcionando información como nombre y descripción.
- **Actualizar Servicio:** Se podrá modificar la información de un servicio existente mediante su identificador único.
- **Eliminar Servicio:** Se permitirá la eliminación de un servicio existente a través de su identificador único.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/a9fe9973-3fb7-4165-a07f-c3750031f3f9)

</details>

<details>
<summary>5. Gestión de Órdenes de Trabajo</summary>

- **Listar Órdenes de Trabajo:** El sistema permitirá obtener la lista de todas las órdenes de trabajo registradas.
- **Crear Orden de Trabajo:** Se podrá agregar una nueva orden de trabajo asociada a un vehículo, proporcionando información como observaciones, fecha de creación, hora de creación y estado.
- **Actualizar Orden de Trabajo:** Se permitirá modificar la información de una orden de trabajo existente mediante su identificador único.
- **Eliminar Orden de Trabajo:** Se permitirá la eliminación de una orden de trabajo existente a través de su identificador único.
- **Buscar Orden de Trabajo por ID:** Se podrá buscar una orden de trabajo por su identificador único.
- **Obtener Última Orden de Trabajo:** El sistema permitirá obtener la información de la última orden de trabajo registrada.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/19cba2be-8229-4c34-a3e8-0ae96f37c49a)

</details>

<details>

<summary>6. Gestión de Personal de Trabajo</summary>

- **Listar Personal de Trabajo:** El sistema permitirá obtener la lista de todo el personal de trabajo registrado.
- **Crear Personal de Trabajo:** Se podrá agregar un nuevo registro de personal de trabajo asociado a un técnico y una orden de trabajo específicos.
- **Actualizar Personal de Trabajo:** Se permitirá modificar la información de un registro de personal de trabajo existente mediante su identificador único.
- **Eliminar Personal de Trabajo:** Se permitirá la eliminación de un registro de personal de trabajo existente a través de su identificador único.
</details>

<details>
<summary>7. Gestión de Técnicos</summary>

- **Listar Técnicos:** El sistema permitirá obtener la lista de todos los técnicos registrados.
- **Crear Técnico:** Se podrá agregar un nuevo técnico al sistema con información como nombre, apellido, DNI, teléfono, email y domicilio.
- **Actualizar Técnico:** Se permitirá modificar la información de un técnico existente mediante su identificador único.
- **Eliminar Técnico:** Se permitirá la eliminación de un técnico existente a través de su identificador único.
- **Buscar Técnico por DNI:** Se podrá buscar un técnico por su número de DNI.
- **Buscar Técnico por ID:** Se podrá buscar un técnico por su identificador único.
- **Buscar Técnicos por Nombre:** Se podrá buscar técnicos por su nombre.

![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/cd8b4207-63d8-41d4-ae9d-a554b7b4d02a)

</details>

<details>
<summary>8. Generación de Facturas</summary>

- **Crear Factura:** El sistema permitirá la creación de una factura asociada a una orden de trabajo específica.
- **Asociar Servicios a Factura:** Se podrán asociar servicios realizados en una orden de trabajo a la factura correspondiente, especificando el precio de cada servicio.
- **Calcular Total de Factura:** El sistema calculará automáticamente el total de la factura sumando los precios de los servicios asociados.
- **Aplicar Alícuota de Marca a la Factura:** 


![image](https://github.com/gerbaudo19/Auto-S.A-Testbed/assets/67245961/12d148db-39b0-4b36-b4a8-5e0db446c6b4)

</details>