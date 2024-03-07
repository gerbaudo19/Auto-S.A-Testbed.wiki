# Pruebas Unitarias

Las pruebas unitarias son una parte fundamental del desarrollo de software en nuestro proyecto. Permiten verificar el correcto funcionamiento de unidades individuales de código, como métodos y funciones, de manera aislada y repetible. Aquí se describen las prácticas y convenciones que seguimos al escribir y ejecutar pruebas unitarias en nuestro proyecto.

## Herramientas Utilizadas

En nuestro proyecto, utilizamos las siguientes herramientas para escribir y ejecutar pruebas unitarias:

- **JUnit**: Framework de pruebas unitarias para Java.
- **Mockito**: Biblioteca de Mockito para crear y verificar comportamientos de objetos simulados (mocks) en las pruebas.
- **Spring Boot Test**: Integración de Spring Boot con pruebas unitarias y de integración.
- **Maven**: Herramienta de gestión de proyectos para construir y administrar dependencias, incluidas las bibliotecas de pruebas.

## Convenciones de Nomenclatura

Seguimos las siguientes convenciones de nomenclatura al escribir pruebas unitarias:

- Los nombres de las clases de prueba deben tener el mismo nombre que la clase que están probando, seguido de "Test". Por ejemplo, `MiClaseTest`.
- Los métodos de prueba deben comenzar con el prefijo "test" seguido de una descripción del comportamiento que están probando.

## Ejemplo de Prueba Unitaria

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class MiClaseTest {

    @Test
    public void testSuma() {
        // Arrange
        MiClase miClase = new MiClase();

        // Act
        int resultado = miClase.suma(2, 3);

        // Assert
        assertEquals(5, resultado);
    }
}

