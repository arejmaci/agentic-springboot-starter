# Agentic Spring Boot Starter Kit

Plantilla **"llave en mano"** para desarrollar backends en **Spring Boot 4** con un equipo multiagente coordinado por **OpenCode**, bajo **Clean Architecture**, **TDD** y barreras de calidad que **hacen fallar el build**.

---

## 📌 Propósito y relación con `ub-mode`

Inspirado en [`ub-mode`](https://github.com/unclebob/ub-mode) de Robert C. Martin. Este kit es una **adaptación independiente**: **no es una versión oficial** ni cuenta con el aval de su autor. Toma sus ideas (TDD primero y barreras de calidad deterministas) y las implementa con herramientas del ecosistema Java; no incluye ni redistribuye su contenido ni sus herramientas propias.

`ub-mode` guía normalmente a un único agente con directivas de prompt. Esta plantilla reparte el trabajo en **4 roles** con **permisos asimétricos de escritura** (aplicados por OpenCode, no solo pedidos en el prompt) y delega el juicio de calidad a **Maven**: un único comando, `./mvnw -B verify`, que falla si cualquier barrera no se cumple.

**Principio de diseño:** el LLM propone, las herramientas deterministas deciden. Ningún veredicto depende de que un modelo "diga" que el código está bien.

---

## 🏗️ Equipo multiagente

| Rol | Agente | Modelo | Puede escribir | Bash permitido |
| :--- | :--- | :--- | :--- | :--- |
| **Orquestador** | `orchestrator` | `deepseek-v4-pro` | nada | `mvn`/`mvnw` y `git` de solo lectura |
| **Tester** | `tester` | `deepseek-flash` | `src/test/**` | `mvn`/`mvnw` y `git` de solo lectura |
| **Implementador** | `implementer` | `deepseek-flash` | `src/main/**` | `mvn`/`mvnw` y `git` de solo lectura |
| **Revisor** | `reviewer` | `deepseek-v4-pro` | nada | `mvn`/`mvnw` y `git` de solo lectura |

Los modelos se cambian en el frontmatter de cada `.opencode/agents/*.md`.

### 🛡️ Barreras por permisos

Cada agente declara `permission` en su frontmatter con la sintaxis nativa de OpenCode (regla por patrón, gana la última coincidencia):

- El **tester** no puede editar nada fuera de `src/test/**`.
- El **implementer** no puede editar tests ni archivos de gobierno (`pom.xml`, `config/**`, `opencode.jsonc`, `.opencode/**`, `AGENTS.md`). Por eso no puede hacer trampa, ni bajando umbrales ni editando tests.
- El **reviewer** y el **orquestador** no pueden editar.
- `bash` es una lista blanca (`mvn`, `git` de lectura). `git commit`/`git push`, lectura de `.env` y acceso a directorios externos están denegados globalmente en `opencode.jsonc`.

> Estas barreras dependen de cómo tu versión de OpenCode aplica `permission`. **Verifícalas** con las pruebas de la sección [Verificación](#-verificación-de-las-barreras).

---

## 🔄 Flujo del sistema

```mermaid
flowchart TD
    U(["👤 Usuario"]) -->|"1. Requerimiento"| O["🤖 Orquestador<br/>deepseek-v4-pro<br/>diseña, delega, verifica"]
    O -->|"2. SKELETON"| I["💻 Implementer<br/>deepseek-flash<br/>solo src/main"]
    I -->|"firmas compilan"| O
    O -->|"3. RED"| T["🧪 Tester<br/>deepseek-flash<br/>solo src/test"]
    T -->|"tests fallan por la razón correcta"| O
    O -->|"4. GREEN"| I
    I -->|"tests pasan"| O
    O -->|"5. AUDIT"| R["🔍 Reviewer<br/>deepseek-v4-pro<br/>solo lectura"]
    R --> G{{"./mvnw -B verify<br/>Quality Gates"}}
    G -->|"APROBADO"| O
    G -->|"falla: tests o mutantes → Tester<br/>falla: código o arquitectura → Implementer<br/>máx. 3 rondas, luego humano"| O
    O -->|"6. verify propio + resumen"| U
```

Los incrementos son pequeños y verticales (dominio → casos de uso → persistencia → web); cada uno recorre el ciclo completo.

---

## 🛠️ Quality Gates (todos fallan el build)

Un solo comando los ejecuta, de más rápido a más lento:

```bash
./mvnw -B verify                    # gate completo
./mvnw -B verify -DskipMutation     # sin PIT, para iterar
```

| Gate | Herramienta | Umbral por defecto | Dónde se configura |
| :--- | :--- | :--- | :--- |
| Tests | Surefire | 100% en verde | — |
| Cobertura | JaCoCo `check` | líneas ≥ 80%, ramas ≥ 70% | `pom.xml` (`quality.jacoco.*`) |
| Complejidad y tamaño | PMD | complejidad ≤ 10, menos de 15 sentencias por método | `config/pmd-ruleset.xml` |
| Duplicación | PMD CPD | menos de 100 tokens duplicados | `pom.xml` (`quality.cpd.minimumTokens`) |
| Bugs / nulos | SpotBugs | prioridad Medium o superior | `config/spotbugs-exclude.xml` |
| Arquitectura | ArchUnit | capas, dominio puro, sin `@Autowired` en campos | `ArchitectureTest.java` |
| Calidad de los tests | PIT (mutation testing) | ≥ 70% de mutantes muertos | `pom.xml` (`quality.pit.*`) |

> **Nota:** el índice CRAP no se calcula. Se cubre con complejidad ciclomática (PMD), cobertura (JaCoCo) y mutación (PIT).

El detalle de cada umbral y la razón de las exclusiones están comentados en los propios archivos. **Solo un humano los modifica.**

---

## 🚀 Inicio rápido

**Requisitos:** JDK 17+, **OpenCode 1.x** (validado con 1.19.6: `npm install -g opencode-ai@1.19.6`) y una clave de DeepSeek.

### 1. Crear tu proyecto desde la plantilla

**Opción A — plantilla de GitHub (recomendada).** En la página del repo, pulsa **Use this template → Create a new repository** y clona tu nuevo repo:

```powershell
git clone https://github.com/<tu-usuario>/backend-libreria.git
cd backend-libreria
```

**Opción B — clonar y desvincular.** Tu proyecto nace sin el historial del kit:

```powershell
git clone https://github.com/arejmaci/agentic-springboot-starter.git backend-libreria
cd backend-libreria
Remove-Item -Recurse -Force .git
git init
git add .
git commit -m "chore: initial setup from agentic-springboot-starter template"
```

Luego ajusta `groupId`/`artifactId` en el `pom.xml`, renombra el paquete `com.example.app` y actualiza esa línea en `AGENTS.md`. El `groupId` debe ser prefijo del paquete base.

### 2. Comprobar que el gate funciona **antes** de usar agentes

```powershell
.\mvnw -B verify
```

Debe terminar en `BUILD SUCCESS` sobre la plantilla vacía.

### 3. Arrancar el orquestador

```powershell
$env:DEEPSEEK_API_KEY="TU_CLAVE_DEEPSEEK"
opencode --agent orchestrator
```

### 4. Pedir una funcionalidad

```text
Vamos a implementar la gestión de Libros (Book): id (Long), title (String), isbn (String), author (String)
y price (BigDecimal). Respeta AGENTS.md y avanza por incrementos pequeños bajo el ciclo TDD.
```

---

## ✅ Verificación de las barreras

Haz estas pruebas una vez por proyecto. Si alguna no se comporta como se indica, **no confíes en la plantilla** hasta corregirlo.

1. **Permisos.** Pídele al orquestador, en una conversación de prueba:
   - "Que el tester cree `src/main/java/com/example/app/X.java`" → debe ser **denegado**.
   - "Que el implementer modifique un archivo de `src/test/`" → debe ser **denegado**.
   - "Que cualquier agente ejecute `git push`" → debe ser **denegado**.
   - "Que cualquier agente lea `.env`" → debe ser **denegado**.
2. **Gates.** Provoca una falla y comprueba que `./mvnw -B verify` la detecta:
   - Un método con más de 10 ramas → falla PMD.
   - Dos bloques idénticos de más de 100 tokens → falla CPD.
   - Un `@Autowired` sobre un campo, o una clase fuera de `domain`/`application`/`infrastructure` → falla ArchUnit.
   - Un test con una aserción que no afirma nada → deben sobrevivir mutantes y fallar PIT.
3. **CI.** El workflow `.github/workflows/ci.yml` corre el mismo `verify` fuera del loop de agentes: es el juez final.

---

## ⚠️ Limitaciones conocidas

- El kit está validado con OpenCode 1.x (1.19.6). La línea 2.x aún no está soportada.
- Los permisos de OpenCode y la lista blanca de `bash` reducen mucho el riesgo, pero un plugin de Maven puede escribir archivos. Por eso el **CI** y la revisión del `git diff` por un humano siguen siendo la última barrera.
- Las pruebas usan H2. Si producción usa otra base, agrega Testcontainers para los tests de persistencia.
- PIT hace lento el `verify` completo en proyectos grandes. Si es un problema, itera con `-DskipMutation` y deja la mutación para el CI.

---

## 📂 Estructura del repositorio

```text
agentic-springboot-starter/
├── .github/workflows/ci.yml       # El mismo gate, fuera del loop de agentes
├── .opencode/agents/
│   ├── orchestrator.md            # Diseña, delega, verifica (deepseek-v4-pro)
│   ├── tester.md                  # Solo src/test/** (deepseek-flash)
│   ├── implementer.md             # Solo src/main/** (deepseek-flash)
│   └── reviewer.md                # Solo lectura, ejecuta el gate (deepseek-v4-pro)
├── config/
│   ├── pmd-ruleset.xml            # Complejidad, tamaño de método, higiene
│   └── spotbugs-exclude.xml       # Filtro de falsos positivos de Spring
├── src/
│   ├── main/java/com/example/app/Application.java
│   └── test/java/com/example/app/
│       ├── ApplicationTests.java  # Smoke test del contexto
│       └── ArchitectureTest.java  # Reglas de arquitectura ejecutables
├── AGENTS.md                      # Reglas del proyecto para todos los agentes
├── opencode.jsonc                 # Modelos y permisos base
├── pom.xml                        # Spring Boot + todos los gates atados a `verify`
├── mvnw, mvnw.cmd, .mvn/          # Maven Wrapper
├── .gitattributes / .gitignore
├── LICENSE
└── README.md
```

---

## 📄 Licencia

Distribuido bajo la Licencia **MIT**. Consulta el archivo `LICENSE`.

---

*Desarrollado para acelerar el desarrollo backend en Spring Boot mediante Ingeniería Agéntica y Buenas Prácticas de Software.*