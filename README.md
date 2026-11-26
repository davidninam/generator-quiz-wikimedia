# Generator Quiz Wikimedia

**Generador de evaluaciones dinámicas basado en datos abiertos de Wikidata.**

Plataforma web que permite crear y responder exámenes de conocimiento mediante preguntas generadas automáticamente a partir de consultas SPARQL a [Wikidata](https://www.wikidata.org/).

El usuario puede seleccionar una temática, configurar el tipo de pregunta y el nivel de dificultad, responder la evaluación y recibir retroalimentación inmediata con la respuesta correcta y el enlace a la entidad de Wikidata utilizada como fuente.

La autenticación se realiza mediante una cuenta de Wikimedia utilizando OAuth 2.0. El backend gestiona las sesiones mediante JWT en cookies seguras.

> **Estado del proyecto:** Diseño y especificación técnica (SPEC-first). La implementación todavía no ha comenzado.

---

## Objetivo

Desarrollar una plataforma de evaluaciones de conocimiento que aproveche los datos abiertos de Wikidata para generar preguntas dinámicas, verificables y trazables.

El proyecto busca ampliar las posibilidades de evaluación dentro del ecosistema Wikimedia, pasando de la evaluación basada en la contribución al conocimiento libre hacia la evaluación basada en el conocimiento.

## Características principales

- **Generación dinámica:** preguntas construidas mediante consultas SPARQL a Wikidata.
- **Temáticas configurables:** tecnología, historia, ciencia, geografía, arte y otras áreas del conocimiento.
- **Tres niveles de dificultad:** fácil, intermedio y avanzado.
- **Diferentes tipos de preguntas:** opción única, opción múltiple y verdadero/falso.
- **Autenticación Wikimedia:** inicio de sesión mediante OAuth 2.0.
- **Sesiones seguras:** JWT gestionados mediante cookies HttpOnly.
- **Distractores automáticos:** alternativas seleccionadas mediante estrategias semánticas.
- **Evaluación automática:** puntuación y corrección gestionadas por el backend.
- **Trazabilidad:** enlace a la entidad y propiedad de Wikidata que originan cada pregunta.
- **Historial:** almacenamiento de intentos y resultados en PostgreSQL.
- **Generación híbrida:** consultas dinámicas, caché y snapshots para conservar las evaluaciones.
- **Interfaz responsive:** experiencia adaptable a dispositivos móviles y escritorio.

---

## Arquitectura

El proyecto utilizará una arquitectura hexagonal (Ports & Adapters), organizada como un monolito modular.

Se aplicarán los principios SOLID para separar las responsabilidades del dominio, los casos de uso y la infraestructura.

### Diagrama de arquitectura

```text
┌─────────────────────────────────────────────┐
│              FRONTEND                       │
│                                             │
│        Angular + TypeScript                 │
│              Tailwind CSS                   │
│                                             │
│ Login · Dashboard · Quiz · Resultados       │
└─────────────────────┬───────────────────────┘
                      │
                 HTTPS / REST
                      │
┌─────────────────────▼───────────────────────┐
│              BACKEND                        │
│                                             │
│             Spring Boot                     │
│                 Java 21                     │
│                                             │
│  ┌───────────┐  ┌────────────────────────┐  │
│  │ Identity  │  │ Quiz                   │  │
│  │ OAuth/JWT │  │ Evaluaciones           │  │
│  └───────────┘  └────────────────────────┘  │
│                                             │
│  ┌───────────┐  ┌────────────────────────┐  │
│  │ Question  │  │ Wikidata               │  │
│  │ Generator │  │ SPARQL Adapter         │  │
│  └───────────┘  └────────────────────────┘  │
│                                             │
└──────────┬──────────────────────┬───────────┘
           │                      │
     ┌─────▼──────┐        ┌──────▼──────────┐
     │ PostgreSQL │        │ Wikidata Query  │
     │            │        │ Service         │
     │ Usuarios   │        │ SPARQL          │
     │ Evaluaciones│       │ Datos abiertos  │
     │ Resultados │        └─────────────────┘
     │ Sesiones   │
     └────────────┘

          Wikimedia OAuth 2.0
          meta.wikimedia.org
```

### Componentes

| Componente | Responsabilidad |
|---|---|
| Frontend Angular | Interfaz y experiencia de evaluación |
| Identity | Autenticación y administración de sesiones |
| Quiz | Creación y evaluación de exámenes |
| Question | Generación de preguntas y distractores |
| Wikidata | Integración con consultas SPARQL |
| PostgreSQL | Persistencia de usuarios, intentos y resultados |

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Java 21 |
| Framework | Spring Boot 3.x |
| Seguridad | Spring Security |
| Autenticación | Wikimedia OAuth 2.0 + JWT |
| API | Spring MVC + REST |
| Validación | Jakarta Validation |
| Persistencia | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Migraciones | Flyway |
| Integración externa | Spring WebClient |
| Frontend | Angular 18+ |
| Lenguaje frontend | TypeScript |
| Estilos | Tailwind CSS |
| Consultas | SPARQL 1.1 |
| Fuente de datos | Wikidata Query Service |
| Backend testing | JUnit 5 + Mockito |
| Frontend testing | Jasmine / Karma o herramientas compatibles |
| Construcción backend | Maven |
| Construcción frontend | Angular CLI |
| Contenedores | Docker (opcional) |

---

## Motor de generación de preguntas

El sistema no utilizará un banco de preguntas fijo como fuente principal.

Las preguntas se construirán dinámicamente a partir de relaciones y propiedades existentes en Wikidata.

### Flujo de generación

1. Selección de temática.
2. Selección de dificultad.
3. Selección del tipo de pregunta.
4. Selección de una estrategia de generación.
5. Construcción de la consulta SPARQL.
6. Obtención de datos desde Wikidata.
7. Normalización de resultados.
8. Selección de distractores.
9. Validación de calidad.
10. Construcción de la pregunta.

### Niveles de dificultad

| Nivel | Características |
|---|---|
| 🟢 Fácil | Relaciones directas y entidades conocidas |
| 🟡 Intermedio | Relaciones menos evidentes y distractores similares |
| 🔴 Avanzado | Relaciones especializadas y preguntas de mayor complejidad |

La dificultad se determinará mediante reglas de generación y no exclusivamente por la cantidad de opciones.

### Tipos de preguntas

| Tipo | Descripción |
|---|---|
| `SINGLE_CHOICE` | Una respuesta correcta |
| `MULTIPLE_CHOICE` | Una o varias respuestas correctas |
| `TRUE_FALSE` | Afirmación verdadera o falsa |

### Ejemplo conceptual

**Temática:** Tecnología.

**Pregunta:** ¿Quién diseñó el lenguaje de programación Java?

- James Gosling
- Dennis Ritchie
- Bjarne Stroustrup
- Guido van Rossum

La respuesta estará vinculada a la entidad correspondiente de Wikidata y a la propiedad utilizada para construir la pregunta.

Cada pregunta deberá conservar su procedencia para permitir la verificación de la información.

---

## Autenticación Wikimedia OAuth 2.0

La plataforma permitirá iniciar sesión mediante una cuenta de Wikimedia.

### Flujo de autenticación

1. El usuario selecciona «Iniciar sesión con Wikimedia».
2. El backend inicia el proceso OAuth y genera un parámetro `state`.
3. El usuario es redirigido a Wikimedia.
4. Wikimedia autentica al usuario y solicita su autorización.
5. Wikimedia devuelve el código de autorización al callback del backend.
6. El backend intercambia el código por un token de Wikimedia.
7. Se obtiene la identidad del usuario.
8. Se registra o actualiza el usuario en PostgreSQL.
9. El backend emite un JWT propio.
10. El JWT se establece mediante una cookie segura.

### Seguridad

- Client Secret exclusivamente en backend.
- Validación de `state`.
- PKCE cuando corresponda.
- JWT firmado.
- Cookies HttpOnly y Secure.
- Protección CSRF.
- Rotación y revocación de sesiones.
- No almacenar credenciales de Wikimedia.
- No exponer tokens sensibles al frontend.

El usuario utilizará sus credenciales directamente en Wikimedia. La aplicación no tendrá acceso a su contraseña.

---

## Persistencia y generación híbrida

PostgreSQL almacenará la información propia de la aplicación.

### Información persistida

- Usuarios.
- Evaluaciones.
- Intentos.
- Preguntas utilizadas.
- Opciones presentadas.
- Respuestas seleccionadas.
- Resultados.
- Sesiones de renovación.

### Estrategia híbrida

Se combinarán dos mecanismos:

**Caché**

Evitará repetir consultas SPARQL y permitirá reutilizar resultados recientes.

**Snapshots**

Cada intento conservará una copia de las preguntas, opciones, respuestas correctas y referencias a Wikidata.

Esto permitirá reproducir resultados históricos aunque los datos originales cambien posteriormente.

---

## Wikidata Query Service

La fuente principal de conocimiento será:

https://query.wikidata.org/sparql

Características:

- Consultas SPARQL 1.1.
- Lectura de datos públicos.
- Resultados en JSON.
- Etiquetas en español.
- Identificadores QID y PID.
- Enlaces directos a entidades.

No se requiere una API key para las consultas públicas de lectura.

La integración deberá respetar las políticas de uso del servicio, incorporar un User-Agent identificativo, controlar los tiempos de espera y gestionar respuestas HTTP 429.

---

## Estructura del proyecto

```text
generator-quiz-wikimedia/
│
├── backend/
│   └── src/main/java/com/nina/quiz/
│       ├── shared/
│       ├── identity/
│       ├── quiz/
│       ├── question/
│       ├── wikidata/
│       └── config/
│
├── frontend/
│   └── src/app/
│       ├── core/
│       ├── shared/
│       ├── layout/
│       └── features/
│           ├── authentication/
│           ├── dashboard/
│           ├── categories/
│           ├── quiz/
│           ├── evaluation/
│           └── results/
│
├── docs/
│   ├── SPEC.md
│   ├── architecture/
│   ├── adr/
│   └── diagrams/
│
├── .gitignore
└── README.md
```

---

## Principios SOLID

| Principio | Aplicación |
|---|---|
| S — Single Responsibility | Cada módulo y clase tendrá una responsabilidad definida |
| O — Open/Closed | Incorporación de nuevas estrategias de generación sin modificar las existentes |
| L — Liskov Substitution | Las implementaciones de las estrategias respetarán sus contratos |
| I — Interface Segregation | Interfaces específicas para los diferentes puertos |
| D — Dependency Inversion | El dominio dependerá de abstracciones, no de implementaciones concretas |

---

## Roadmap

El desarrollo seguirá un enfoque SPEC-first.

- [x] Definición inicial del proyecto.
- [x] Diseño de arquitectura de alto nivel.
- [x] Selección del stack tecnológico.
- [x] Definición de persistencia PostgreSQL.
- [x] Definición de autenticación JWT-cookie.
- [x] Definición de generación híbrida.
- [x] Definición de niveles de dificultad.
- [ ] Especificación detallada del dominio.
- [ ] Definición de contratos REST.
- [ ] Diseño del catálogo de estrategias SPARQL.
- [ ] Diseño detallado del modelo de datos.
- [ ] Implementación del backend.
- [ ] Implementación del frontend.
- [ ] Pruebas integrales.
- [ ] Despliegue.

---

## Documentación

La documentación técnica del proyecto se organizará en:

- `docs/SPEC.md`: especificación funcional y técnica.
- `docs/architecture/`: diagramas y arquitectura.
- `docs/adr/`: registros de decisiones arquitectónicas.
- `docs/diagrams/`: diagramas de componentes, secuencia y dominio.

---

## Filosofía del proyecto

El conocimiento libre no solo debe estar disponible para consultar, también debe poder explorarse, comprenderse y evaluarse.

`generator-quiz-wikimedia` busca transformar los datos estructurados de Wikidata en experiencias de aprendizaje y evaluación accesibles.

**Construido sobre conocimiento libre, impulsado por datos abiertos.**

---

## Colaborador/es

David Nina <nmtdavid@gmail.com>

---

## Licencia

MIT license

