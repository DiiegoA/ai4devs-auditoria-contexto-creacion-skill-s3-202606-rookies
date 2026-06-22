---
name: escribir-tests
description: Escribe tests unitarios y de integración para el proyecto com.ada.company
  siguiendo sus convenciones exactas. Úsalo SIEMPRE que se pida crear, añadir o
  ampliar tests para cualquier clase del proyecto (controller, service, mapper,
  repository, exception handler), incluso si no se menciona la palabra "test"
  explícitamente — por ejemplo "cubre el método update", "faltan pruebas del
  service", "añade casos para el delete", "crea tests exhaustivos para el proyecto".
  También al testear el manejo de excepciones custom vía GlobalExceptionHandler.
---

# Escribir tests (proyecto Company)

Genera tests que sean indistinguibles entre sí y coherentes con el código de
producción de este proyecto. La prioridad #1 es la CONSISTENCIA con los ejemplos
canónicos de abajo, por encima de cualquier "mejor práctica" genérica.

> Nota: el proyecto solo tenía el `CompanyApplicationTests.contextLoads()` que
> genera Spring Boot. Este skill ESTABLECE las convenciones de testing; los
> ejemplos de abajo son el patrón canónico de ahora en adelante.

## Reglas antes de escribir (IMPORTANTE)
No inventes nombres. Antes de generar cualquier test, lee del repositorio:
- Las firmas reales de `service/ICompanyService` y su impl (nombres exactos de
  métodos, p.ej. `createNewCompany`, `fetchCompany`, `updateCompany`, `deleteCompany`).
- Las excepciones reales en `exception/` (nombre de clase exacto, no asumas
  `CompanyAlreadyExistsException` si se llama distinto).
- Las constantes de `constants/CompanyConstants` (códigos y mensajes). Úsalas en las
  aserciones; NO hardcodees strings ni números (status 201, 417, etc.) que ya estén ahí.
- La forma real de los DTOs (`CompanyDto`, `CompanyDtoGet`, `ResponseDto`,
  `ErrorResponseDto`). Son records: se accede con `dto.campo()`, no con getters.

## Stack de testing (Spring Boot 3.4.4 + Java 21)
- JUnit 5 (Jupiter): `org.junit.jupiter.api.*`.
- Mockito para tests unitarios de service: `@ExtendWith(MockitoExtension.class)`,
  `@Mock`, `@InjectMocks`.
- `@WebMvcTest` + `MockMvc` para controllers, mockeando el service con `@MockitoBean`.
  ⚠️ Usa `@MockitoBean` (import `org.springframework.test.context.bean.override.mockito.MockitoBean`).
  NO uses `@MockBean`: está deprecado desde Spring Boot 3.4 y se eliminará en 4.0.
- AssertJ para aserciones: `assertThat(...)`, `assertThatThrownBy(...)` (ya viene en
  `spring-boot-starter-test`). Evita `assertEquals` de JUnit salvo casos triviales.
- Ejecutar con Maven wrapper: `./mvnw test`.

## Convenciones del proyecto (heredadas del código de producción)
- Inyección por constructor (Lombok `@AllArgsConstructor`), nunca `@Autowired` en campos
  del código de producción. En los tests, los mocks se inyectan con `@InjectMocks`.
- DTOs son records: `companyDto.codigoCompany()`, no `getCodigoCompany()`.
- Mapper estático y manual: `CompanyMapper.mapToX(...)`, NO MapStruct.
- Javadoc y nombres de tests descriptivos en ESPAÑOL.

## Estructura de cada test
- Patrón Arrange–Act–Assert (Given/When/Then). Un assert lógico por test.
- Nombre de clase: `<ClaseProbada>Test` (p.ej. `CompanyServiceImplTest`,
  `CompanyControllerTest`).
- Nombre de método en español describiendo comportamiento:
  `deberia<Resultado>_cuando<Condicion>()`.
- `@DisplayName` en la clase y en cada método, en español, legible.

## Qué cubrir por capa ("exhaustivo" = esto)
- **service/impl**: camino feliz + CADA excepción custom que lanza, verificando que se
  invoca el repository con `findByCodigoCompany` y, según el caso, `save`/`deleteById`.
  Verifica también que NO se guarda cuando debe fallar (`verify(..., never())`).
- **controller**: cada endpoint con `MockMvc` y el service mockeado:
  `POST /api/create` → 201, `GET /api/fetch` → 200 + body, `PUT /api/update` → 200|417,
  `DELETE /api/delete` → 200|417.
- **mapper**: ida y vuelta entity↔dto; comprueba campo a campo que el mapeo es correcto.
- **GlobalExceptionHandler**: cada excepción custom se traduce al status y al
  `ErrorResponseDto` correctos.

## Ejemplo canónico — SERVICE (copia este estilo)
```java
package com.ada.company.service;

import com.ada.company.constants.CompanyConstants;
import com.ada.company.dto.CompanyDtoGet;
import com.ada.company.entity.Company;
import com.ada.company.exception.CompanyAlreadyExistsException; // usa el nombre REAL
import com.ada.company.repository.CompanyRepository;
import com.ada.company.service.impl.CompanyServiceImpl;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
@DisplayName("CompanyServiceImpl")
class CompanyServiceImplTest {

    @Mock
    private CompanyRepository companyRepository;

    @InjectMocks
    private CompanyServiceImpl companyService;

    @Test
    @DisplayName("crea la company cuando el código aún no existe")
    void deberiaCrearCompany_cuandoCodigoNoExiste() {
        // Arrange
        String codigo = "ADA001";
        when(companyRepository.findByCodigoCompany(codigo)).thenReturn(Optional.empty());

        // Act
        companyService.createNewCompany(codigo);

        // Assert
        verify(companyRepository).save(any(Company.class));
    }

    @Test
    @DisplayName("lanza excepción cuando la company ya existe")
    void deberiaLanzarExcepcion_cuandoCompanyYaExiste() {
        // Arrange
        String codigo = "ADA001";
        when(companyRepository.findByCodigoCompany(codigo))
                .thenReturn(Optional.of(new Company()));

        // Act + Assert
        assertThatThrownBy(() -> companyService.createNewCompany(codigo))
                .isInstanceOf(CompanyAlreadyExistsException.class);

        verify(companyRepository, never()).save(any());
    }

    @Test
    @DisplayName("devuelve el DTO cuando la company existe")
    void deberiaDevolverDto_cuandoCompanyExiste() {
        // Arrange
        String codigo = "ADA001";
        Company company = new Company();
        company.setCodigoCompany(codigo);
        when(companyRepository.findByCodigoCompany(codigo)).thenReturn(Optional.of(company));

        // Act
        CompanyDtoGet resultado = companyService.fetchCompany(codigo);

        // Assert
        assertThat(resultado).isNotNull();
        assertThat(resultado.codigoCompany()).isEqualTo(codigo);
    }
}
```

## Ejemplo canónico — CONTROLLER (copia este estilo)
```java
package com.ada.company.controller;

import com.ada.company.dto.CompanyDtoGet;
import com.ada.company.service.ICompanyService;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean; // NO @MockBean
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(CompanyController.class)
@DisplayName("CompanyController")
class CompanyControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ICompanyService companyService;

    @Test
    @DisplayName("POST /api/create devuelve 201")
    void create_deberiaDevolver201() throws Exception {
        mockMvc.perform(post("/api/create").param("codigoCompany", "ADA001"))
                .andExpect(status().isCreated());
    }

    @Test
    @DisplayName("GET /api/fetch devuelve la company")
    void fetch_deberiaDevolverCompany() throws Exception {
        // ajusta el constructor del record a los campos reales de CompanyDtoGet
        when(companyService.fetchCompany(anyString()))
                .thenReturn(new CompanyDtoGet(/* codigoCompany, nameCompany, ... */));

        mockMvc.perform(get("/api/fetch").param("codigoCompany", "ADA001"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.codigoCompany").value("ADA001"));
    }
}
```

## Ejecutar
```bash
./mvnw test                                 # toda la suite
./mvnw test -Dtest=CompanyServiceImplTest   # una sola clase
```