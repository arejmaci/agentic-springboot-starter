# Contexto del proyecto: backend Spring Boot (Clean Architecture + TDD)

Backend en **Spring Boot 4.1**, **Java 17**, **Maven**, organizado en Clean Architecture.
Paquete base: `com.example.app` (se renombra al crear un proyecto desde la plantilla).
Todos los agentes leen este archivo. Es la fuente de verdad de las reglas.

## Comandos

Usa siempre el wrapper (`./mvnw`; en Windows `mvnw.cmd`). Nunca asumas que `mvn` está instalado.

| Objetivo | Comando |
| :--- | :--- |
| Compilar tests | `./mvnw -B -q test-compile` |
| Correr tests | `./mvnw -B test` |
| **Gate completo** (tests + JaCoCo + PMD + CPD + SpotBugs + ArchUnit + PIT) | `./mvnw -B verify` |
| Gate sin mutation testing (solo para iterar) | `./mvnw -B verify -DskipMutation` |

Una tarea no está terminada hasta que `./mvnw -B verify` termina en `BUILD SUCCESS`.

## Estructura de paquetes

```
com.example.app
├── Application.java
├── domain/             Entidades, value objects, excepciones de dominio y puertos (interfaces de repositorio).
│                       Sin Spring, JPA, Jackson ni Bean Validation.
├── application/        Casos de uso / servicios. Dependen solo de domain. `@Service` y `@Transactional` permitidos.
│                       Sin web ni JPA.
└── infrastructure/
    ├── web/            @RestController, DTOs (records), @RestControllerAdvice, mappers web.
    ├── persistence/    Entidades JPA, repositorios Spring Data, adaptadores que implementan los puertos del dominio.
    └── config/         @Configuration.
```

Regla de dependencias: `infrastructure → application → domain`. Nunca al revés.
`ArchitectureTest` (ArchUnit) hace cumplir esto: una violación rompe el build.

## Reglas de código

- Código, nombres y comentarios **en inglés**. Los textos de respuesta de la API pueden estar localizados.
- SOLID y Clean Code. Métodos de menos de 15 sentencias y complejidad ciclomática de 10 o menos (PMD lo verifica).
- **Sin Lombok.** Inyección por constructor con campos `final`. Prohibido `@Autowired` en campos.
- DTOs de entrada y salida como `record` en `infrastructure/web`. Nunca expongas entidades JPA en un controlador.
- Mapeo explícito entre capas (dominio ↔ JPA ↔ DTO). El dominio no conoce anotaciones de persistencia.
- Manejo de errores: excepciones de dominio + un único `@RestControllerAdvice` que responde con `ProblemDetail`.
- Validación de entrada (`jakarta.validation`) solo en los DTOs de `infrastructure/web`.

## Reglas de tests

- TDD: SKELETON → RED → GREEN → AUDIT (lo orquesta el `orchestrator`).
- JUnit 5, AssertJ y Mockito. Comportamiento público, no detalles internos.
- Slices mínimos: Mockito puro (`application`), `@WebMvcTest` (controladores), `@DataJpaTest` (persistencia).
  `@SpringBootTest` solo si es imprescindible.
- Prohibido `System.out.println`, `Thread.sleep` y tests sin aserciones útiles. PIT detecta tests que no detectan nada.

## Trampas de Spring Boot 4 (los modelos suelen escribir código de Boot 3)

- Starters: `spring-boot-starter-webmvc` (antes `-web`). Cada tecnología tiene su starter de test
  (`spring-boot-starter-webmvc-test`, `spring-boot-starter-data-jpa-test`).
- `@MockBean` y `@SpyBean` **ya no existen**. Usa `@MockitoBean` y `@MockitoSpyBean`
  (`org.springframework.test.context.bean.override.mockito`).
- Los slices de test cambiaron de paquete:
  - `@WebMvcTest` → `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`
  - `@DataJpaTest` → `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`
  - `TestEntityManager` → `org.springframework.boot.jpa.test.autoconfigure.TestEntityManager`
- Jackson 3: las clases viven en `tools.jackson.*` (las anotaciones siguen en `com.fasterxml.jackson.annotation`).
- Si no estás seguro de un import o una API de Boot 4, **no adivines**: compila, lee el error y repórtalo.

## Gobierno: qué es de los humanos

Estos archivos los modifica **solo un humano**. Ningún agente los edita (los permisos lo impiden):
`pom.xml`, `config/**`, `opencode.jsonc`, `.opencode/**`, `AGENTS.md`, `.github/**`.

- Los umbrales de calidad (cobertura, mutación, complejidad, duplicación) están ahí a propósito.
  **Nunca** bajes un umbral, agregues una exclusión ni desactives un gate para "hacer pasar" el build.
- ¿Falta una dependencia o un gate parece mal configurado? Responde `BLOQUEADO` y explica por qué.
- No hay `git commit` ni `git push` para los agentes. El humano revisa el diff y commitea.
