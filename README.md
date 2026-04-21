# Automatización de Pruebas: SauceDemo con Selenium y JUnit 5

Este proyecto consiste en la automatización de flujos de trabajo críticos en la plataforma de pruebas **SauceDemo**, aplicando el patrón de diseño **Page Object Model (POM)**.

## Tecnologías Utilizadas
* **Java 17**
* **Selenium WebDriver** (Automatización del navegador)
* **JUnit 5** (Framework de pruebas y aserciones)
* **Maven** (Gestión de dependencias)

## Estructura del Proyecto (POM)
El proyecto se divide en dos capas principales para asegurar la mantenibilidad:
* `src/main/java/pages`: Contiene los localizadores y métodos que interactúan con la interfaz de usuario.
    * `LoginPage.java`
    * `InventoryPage.java`
* `src/test/java/tests`: Contiene la lógica de las pruebas y las validaciones (aserciones).
    * `LoginTest.java`
    * `InventoryTest.java`

## Pruebas Automatizadas
Se han implementado 5 casos de prueba:
1. **Login Correcto**: Verifica el acceso con credenciales válidas.
2. **Login Incorrecto**: Valida el mensaje de error ante credenciales fallidas.
3. **Añadir un producto**: Comprueba que el contador del carrito sube a 1.
4. **Añadir dos productos**: Comprueba que el contador del carrito sube a 2.
5. **Cambio de estado de botón**: Verifica que el botón "Add to cart" cambia a "Remove" al seleccionar un producto.

---

## Reflexión Personal sobre el Aprendizaje

Durante el desarrollo de esta tarea, he profundizado en el uso del patrón **Page Object Model (POM)**. Lo que más destaco de este aprendizaje es:

1. **Abstracción y Limpieza**: Separar los selectores (IDs, CSS) de los tests hace que el código sea mucho más legible. Los tests se leen casi como lenguaje natural.
2. **Mantenibilidad**: He comprendido que si la estructura de la web cambia, solo necesito actualizar la clase de la "Página" correspondiente en lugar de buscar y reemplazar el selector en múltiples archivos de test.
3. **Gestión del Ciclo de Vida**: El uso de anotaciones como `@BeforeEach` y `@AfterEach` me ha permitido automatizar tareas repetitivas como abrir el navegador y loguearme antes de cada prueba, asegurando que cada test sea independiente y se ejecute en un entorno limpio.
4. **Validación**: He aprendido a utilizar aserciones específicas (`assertTrue`, `assertEquals`) para confirmar que el comportamiento real de la aplicación coincide con el esperado.

Esta práctica me ha dado una base sólida para crear suites de pruebas escalables y profesionales.
