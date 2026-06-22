---
name: escribir-tests
description: Escribe tests unitarios y de integración para el proyecto com.ada.company
  siguiendo sus convenciones exactas. Úsalo SIEMPRE que se pida crear, añadir o
  ampliar tests para cualquier clase del proyecto (controller, service, mapper,
  repository, exception handler), incluso si no se menciona la palabra "test"
  explícitamente — por ejemplo "cubre el método update", "faltan pruebas del
  service", "añade casos para el delete". También al testear el manejo de
  excepciones custom vía GlobalExceptionHandler.
---

# Escribir tests (proyecto Company)

Genera tests que sean indistinguibles de los ya escritos a mano en este proyecto.
La prioridad #1 es la CONSISTENCIA con el ejemplo canónico de abajo, por encima de
cualquier "mejor práctica" general.

## Stack de testing
- JUnit 5 (Jupiter)                         ⚠️ confirmar
- Mockito (@Mock / @InjectMocks)            ⚠️ confirmar
- AssertJ (assertThat)                      ⚠️ confirmar
- MockMvc para controllers (@WebMvcTest)    ⚠️ confirmar
- Maven (./mvnw test) para ejecutar

## Convenciones del proyecto (heredadas del código de producción)
- Inyección por constructor (Lombok @AllArgsConstructor), nunca @Autowired en campos.
- DTOs son records: se accede con metodo(), p.ej. companyDto.codigoCompany().
- Mapper es estático y manual (CompanyMapper.mapToX(...)), NO MapStruct.
- Códigos de estado y mensajes viven en CompanyConstants: úsalos en las aserciones,
  no hardcodees strings/numeros que ya estén ahí (p.ej. el 417 en update/delete).
- Javadoc y nombres descriptivos en ESPAÑOL.

## Estructura de cada test
ALWAYS sigue el patrón Arrange–Act–Assert (o Given/When/Then). Un assert lógico por test.

⚠️ [Aquí va el nombre y estructura reales tomados de tu test:
   - ¿Cómo se llama la clase? p.ej. CompanyServiceImplTest
   - ¿Cómo nombras los métodos? p.ej. should_crearCompany_when_codigoValido()
   - ¿Usas @DisplayName? ¿en español?]

## Qué cubrir por capa
- service/impl: camino feliz + cada excepción custom que lanza
  (CompanyAlreadyExists, ResourceNotFound, etc.) verificando que se invoca el
  repository con findByCodigoCompany.
- controller: cada endpoint (/create 201, /fetch body, /update 200|417,
  /delete 200|417) con MockMvc, mockeando el service.
- mapper: ida y vuelta entity<->dto, campos mapeados correctamente.
- GlobalExceptionHandler: que cada excepción se traduce al status y ErrorResponseDto
  correctos.

## Ejemplo canónico (NO inventar otro estilo — copia este)
⚠️ [PEGAR AQUÍ TU TEST EXISTENTE TAL CUAL]

## Ejecutar
./mvnw test -Dtest=NombreClaseTest