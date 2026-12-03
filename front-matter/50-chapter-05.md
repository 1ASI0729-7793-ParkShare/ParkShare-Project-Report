# Capítulo V: Product Implementation, Validation & Deployment

## 5.1 Software Configuration Management

La gestión del proyecto incluye el código fuente, documentación, prototipos y configuraciones del entorno de desarrollo de la plataforma web de localización y reserva de estacionamientos. El proyecto contempla distintos productos digitales, incluyendo una Landing Page institucional, una aplicación web interactiva de tipo marketplace para conductores y propietarios de cocheras, y servicios backend orientados al procesamiento en tiempo real de ubicaciones, disponibilidad y gestión de reservas. El equipo adopta prácticas basadas en GitFlow, Conventional Commits y Semantic Versioning, asegurando un flujo de trabajo colaborativo y organizado.

### 5.1.1. Software Development Environment Configuration

| Categoría / Actividad   | Nombre del Producto       | Propósito de Uso en el Proyecto                                                                                                                                                                     | Tipo / Plataforma      | Ruta de Referencia / Descarga               |
| ----------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------- |
| Project Management      | Trello                    | Gestión e itinerario de tareas del proyecto mediante tableros organizados por estados (To-Do, In Progress, Done), clave para el seguimiento de entregables como el reporte y la landing page.       | SaaS                   | https://trello.com                          |
| Team Communication      | Discord                   | Plataforma principal de comunicación remota para la realización de reuniones de equipo sincrónicas, planificación de Sprints y coordinación general.                                                | SaaS / Desktop         | https://discord.com/                        |
| Requirements Management | Miro                      | Estructuración de ideas, diagramación de flujos de sistema, análisis del negocio y ejecución de la sesión de Event Storming para el ecosistema IoT.                                                 | SaaS                   | https://miro.com                            |
| Requirements Management | Structurizr               | Modelado de la arquitectura de software del sistema ParkShare bajo el modelo C4, representando los componentes clave (dashboard, gateway, nodos IoT y servicios de monitoreo).                      | SaaS / Desktop         | https://structurizr.com                     |
| Product UX/UI Design    | Figma                     | Diseño visual y prototipado interactivo de las interfaces del sistema, incluyendo el dashboard centralizado, paneles de control de dispositivos y visualización de consumo energético.              | SaaS / Desktop         | https://www.figma.com                       |
| Product UX/UI Design    | Lucidchart                | Elaboración de diagramas de flujo de trabajo, arquitectura técnica y diseño de procesos operativos del sistema.                                                                                     | SaaS                   | https://www.lucidchart.com                  |
| Software Development    | HTML5 / CSS3 / JavaScript | Lenguajes y estándares base utilizados para el desarrollo del frontend web, las interfaces de usuario y la Landing Page del producto.                                                               | Lenguajes / Estándares | https://developer.mozilla.org/es/docs/Web   |
| Software Development    | WebStorm                  | Entorno de desarrollo integrado (IDE) principal utilizado para la programación, edición y depuración del código fuente del frontend.                                                                | Desktop                | https://www.jetbrains.com/webstorm/download |
| Software Testing        | Gherkin                   | Lenguaje de especificación para definir escenarios de prueba BDD (Behavior-Driven Development) basados en historias de usuario (control remoto, automatizaciones por horario y alertas de consumo). | Estándar / DSL         | https://cucumber.io/docs/gherkin/reference  |
| Software Documentation  | GitHub                    | Repositorio central del proyecto para el control de versiones distribuido, registro de commits, trabajo colaborativo y alojamiento de la documentación del sistema.                                 | SaaS                   | https://github.com                          |
| Software Deployment     | GitHub Pages              | Servicio de alojamiento y despliegue continuo para la Landing Page pública del producto, permitiendo exponer la propuesta de valor de ParkShare.                                                    | SaaS                   | https://pages.github.com                    |

### 5.1.2. Source Code Management

Para la gestión del código fuente y de los artefactos asociados al proyecto ParkShare, el equipo utiliza Git como sistema de control de versiones distribuido y GitHub como plataforma central para el almacenamiento de repositorios, seguimiento de cambios y coordinación del trabajo colaborativo.

El proyecto se encuentra organizado dentro de la organización de GitHub **1ASI0729-7793-ParkShare**, donde se mantienen repositorios independientes para la documentación del proyecto, la Landing Page y la aplicación web.

Los principales repositorios utilizados son los siguientes:

| Repositorio            | Propósito                                                                                                             | Enlace                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Proyect-Park-Share     | Almacena el informe académico, documentación, assets, diagramas, wireframes, mockups y demás artefactos del proyecto. | https://github.com/1ASI0729-7793-ParkShare/Proyect-Park-Share     |
| landing-page-ParkShare | Contiene el código fuente correspondiente a la Landing Page de ParkShare.                                             | https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare |
| ParkShare-frotend      | Contiene el código fuente de la aplicación web principal desarrollada con Angular.                                    | https://github.com/1ASI0729-7793-ParkShare/ParkShare-frotend      |

El equipo utiliza una estrategia de branching basada en una adaptación de **GitFlow**, con una rama principal estable, una rama de integración y ramas temporales para el desarrollo de funcionalidades específicas.

La estructura general seguida es la siguiente:

```text
main
  │
  └── develop
       ├── feature/*
       ├── docs/*
       └── otras ramas de trabajo
```

La rama `main` contiene las versiones consolidadas y listas para ser consideradas como entregables estables del proyecto. Por otro lado, la rama `develop` se utiliza como punto de integración de los cambios desarrollados por los integrantes del equipo antes de incorporarlos a `main`.

Para implementar nuevas funcionalidades, cada integrante crea una rama independiente a partir de `develop`, utilizando un nombre descriptivo relacionado con la funcionalidad o bounded context asignado.

En el repositorio del frontend, por ejemplo, se han utilizado ramas como:

```text
feature/identity-and-access
feature/parking-space-management
feature/reputation&notifications
```

Cada una de estas ramas representa un conjunto funcional independiente de la aplicación. De esta manera, el desarrollo de un bounded context puede realizarse sin interferir directamente con el trabajo de otros integrantes.

El flujo de trabajo seguido para una nueva funcionalidad es el siguiente:

```text
develop
   │
   ├── feature/identity-and-access
   │
   ├── feature/parking-space-management
   │
   └── feature/reputation&notifications
          │
          ▼
       desarrollo
          │
          ▼
   integración en develop
          │
          ▼
         main
```

Antes de comenzar el desarrollo de una funcionalidad, el integrante actualiza la rama `develop` y crea su rama de trabajo:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/nombre-de-la-feature
```

Una vez completados y verificados los cambios, estos se registran mediante commits y se envían al repositorio remoto:

```bash
git add .
git commit -m "feat(scope): description"
git push origin feature/nombre-de-la-feature
```

Posteriormente, la funcionalidad es integrada nuevamente a `develop`, donde puede ser validada junto con los demás componentes del sistema.

Durante el desarrollo de la aplicación web, por ejemplo, el bounded context **Parking Space Management** fue trabajado inicialmente en la rama:

```text
feature/parking-space-management
```

y posteriormente integrado a `develop`, permitiendo consolidar funcionalidades relacionadas con la publicación, edición, disponibilidad y tarifas de espacios de estacionamiento.

Para la nomenclatura de commits se emplea la convención **Conventional Commits**, con el objetivo de mantener un historial de cambios claro y fácilmente interpretable. Algunos prefijos utilizados son:

| Prefijo    | Uso                                                                       |
| ---------- | ------------------------------------------------------------------------- |
| `feat`     | Incorporación de una nueva funcionalidad.                                 |
| `fix`      | Corrección de errores o problemas de funcionamiento.                      |
| `style`    | Cambios visuales o de formato que no modifican la lógica principal.       |
| `docs`     | Modificaciones relacionadas con documentación.                            |
| `refactor` | Reorganización o mejora del código sin alterar su comportamiento externo. |
| `test`     | Incorporación o modificación de pruebas.                                  |
| `chore`    | Cambios de mantenimiento, configuración o tareas auxiliares.              |

Algunos ejemplos de commits realizados durante el desarrollo son:

```text
feat(parking-space): implement parking space management flow
style(parking-space): align typography with design guidelines
feat(parking-space): align management dashboard with mockup 7
fix: align parking-space routes to owner area
feat: add parking space title and features
```

Además del uso de ramas `feature`, el repositorio de documentación emplea ramas específicas para actividades relacionadas con el informe. Entre ellas se encuentran:

```text
docs/interview-design
feature/competitive-analysis
feature/needfinding
```

Esta organización permite separar el trabajo de documentación del desarrollo de software, manteniendo un historial independiente y facilitando la integración progresiva de los avances.

En conjunto, esta estrategia de gestión de código permite al equipo reducir conflictos entre integrantes, mantener trazabilidad sobre los cambios realizados, aislar el desarrollo de funcionalidades y consolidar de forma progresiva versiones estables del producto.

### 5.1.3. Source Code Style Guide & Conventions

Para mantener consistencia, legibilidad y facilidad de mantenimiento en el código fuente de ParkShare, el equipo adopta convenciones de estilo aplicadas principalmente al desarrollo de la aplicación web en Angular y TypeScript. Estas convenciones se apoyan tanto en la estructura del proyecto como en archivos de configuración presentes en el repositorio, entre ellos `.editorconfig`, `.prettierrc` y `tsconfig.json`.

El objetivo de estas reglas es asegurar que los distintos integrantes puedan trabajar sobre bounded contexts separados manteniendo una base de código homogénea y fácil de integrar.

#### Convenciones generales de formato

El repositorio utiliza `.editorconfig` para establecer reglas básicas de formato entre distintos editores e IDE. Las principales configuraciones utilizadas son:

| Regla                                | Convención             |
| ------------------------------------ | ---------------------- |
| Codificación                         | UTF-8                  |
| Indentación                          | Espacios               |
| Tamaño de indentación                | 2 espacios             |
| Nueva línea al final del archivo     | Obligatoria            |
| Espacios en blanco al final de línea | Eliminados             |
| Comillas en TypeScript               | Comillas simples       |
| Longitud máxima en Markdown          | Sin límite configurado |

Adicionalmente, el proyecto incluye una configuración de **Prettier** mediante `.prettierrc`. Las principales reglas definidas son:

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    }
  ]
}
```

Por lo tanto, el código TypeScript utiliza preferentemente comillas simples y una longitud de línea objetivo de 100 caracteres. Los archivos HTML se formatean utilizando el parser específico de Angular.

#### Convenciones de nombres

El proyecto utiliza nombres en inglés para los elementos internos del código fuente con el fin de mantener coherencia con las convenciones del framework y con el lenguaje ubicuo utilizado en la arquitectura.

Las principales convenciones son:

| Elemento                  | Convención                    | Ejemplo                       |
| ------------------------- | ----------------------------- | ----------------------------- |
| Clases                    | PascalCase                    | `ParkingSpaceManagementStore` |
| Entidades                 | PascalCase                    | `ParkingSpace`                |
| Interfaces y tipos        | PascalCase                    | `ParkingSpaceFeature`         |
| Métodos                   | camelCase                     | `loadParkingSpaces()`         |
| Variables                 | camelCase                     | `parkingSpaces`               |
| Constantes globales       | UPPER_SNAKE_CASE              | `PARKING_SPACE_FEATURES`      |
| Archivos                  | kebab-case                    | `parking-space.entity.ts`     |
| Carpetas                  | kebab-case                    | `parking-space-management`    |
| Selectores de componentes | kebab-case con prefijo `app-` | `app-parking-space-card`      |
| Rutas                     | kebab-case                    | `/parking-spaces`             |

Los nombres deben ser descriptivos y representar claramente su responsabilidad dentro del bounded context.

#### Organización por bounded contexts

El frontend se organiza siguiendo una separación por contextos funcionales. Cada bounded context mantiene sus propias responsabilidades y evita depender directamente de detalles internos pertenecientes a otros contextos.

Ejemplo:

```text
src/app/
├── parking-space-management/
├── profile/
└── shared/
```

Dentro de bounded contexts como **Parking Space Management**, el código se separa en capas:

```text
parking-space-management/
├── domain/
├── application/
├── infrastructure/
└── presentation/
```

Esta estructura permite distinguir entre reglas de dominio, coordinación de casos de uso, acceso a datos e interfaz de usuario.

Las responsabilidades generales de las capas son:

| Capa             | Responsabilidad                                                 |
| ---------------- | --------------------------------------------------------------- |
| `domain`         | Entidades, tipos y reglas propias del dominio.                  |
| `application`    | Stores, contratos y coordinación de casos de uso.               |
| `infrastructure` | Persistencia, acceso a API, repositorios y adaptación de datos. |
| `presentation`   | Componentes, páginas, formularios, validadores y rutas.         |

Los elementos reutilizables que no pertenecen exclusivamente a un bounded context se ubican en `shared`.

#### Convenciones para Angular

La aplicación utiliza Angular con componentes standalone. Cada componente mantiene separados sus archivos de TypeScript, HTML, CSS y pruebas.

Ejemplo:

```text
parking-space-card/
├── parking-space-card.ts
├── parking-space-card.html
├── parking-space-card.css
└── parking-space-card.spec.ts
```

La declaración de un componente sigue la estructura estándar del proyecto:

```ts
@Component({
  selector: "app-parking-space-card",
  imports: [],
  templateUrl: "./parking-space-card.html",
  styleUrl: "./parking-space-card.css",
})
export class ParkingSpaceCard {}
```

Se evita concentrar lógica de negocio dentro de los componentes visuales. La capa de presentación debe delegar operaciones de estado y casos de uso hacia la capa `application`.

#### Manejo de estado

Para el manejo de estado local de los bounded contexts se emplean las capacidades reactivas de Angular, principalmente **Signals**.

Un store puede exponer estados de solo lectura como:

```ts
readonly parkingSpaces = this.parkingSpacesSignal.asReadonly();
readonly loading = this.loadingSignal.asReadonly();
readonly error = this.errorSignal.asReadonly();
```

Este enfoque permite mantener el estado centralizado dentro de la capa `application` y evita que los componentes modifiquen directamente la información almacenada.

Cuando un valor depende de otro estado reactivo, se puede utilizar `computed()`.

#### Formularios y validación

Para los formularios de la aplicación se utiliza **Reactive Forms**, lo que permite mantener las reglas de validación de forma explícita y tipada.

Ejemplo:

```ts
protected readonly form = this.formBuilder.nonNullable.group({
  name: ['', [Validators.required, Validators.maxLength(100)]],
  address: ['', [Validators.required, Validators.maxLength(180)]],
  hourlyRate: [0, [Validators.required, Validators.min(0.01)]],
});
```

Cuando una validación involucra más de un campo, se utilizan validadores personalizados. Un ejemplo dentro del bounded context Parking Space Management es la validación de períodos de disponibilidad, donde la hora de inicio debe ser anterior a la hora de finalización.

#### Separación del acceso a datos

Los componentes de presentación no deben comunicarse directamente con `HttpClient` ni con mecanismos concretos de persistencia.

La comunicación debe mantener una separación similar a:

```text
Presentation
     ↓
Application
     ↓
Infrastructure
     ↓
API / Data Source
```

Esto permite sustituir una implementación temporal en memoria por una integración HTTP sin modificar la lógica de la interfaz.

Durante el desarrollo pueden utilizarse implementaciones de repositorio en memoria o servicios simulados, siempre que respeten los contratos definidos en la capa `application`.

#### Internacionalización

La aplicación utiliza `ngx-translate` para manejar textos en distintos idiomas. Los textos visibles para el usuario deben almacenarse en archivos de traducción en lugar de duplicarse directamente dentro de los templates.

Los archivos utilizados se encuentran en:

```text
public/i18n/
├── en.json
└── es.json
```

Ejemplo de uso en un template:

```html
<h1>{{ 'parkingSpace.create.title' | translate }}</h1>
```

También se utilizan claves jerárquicas para agrupar textos de acuerdo con el bounded context y la funcionalidad:

```json
{
  "parkingSpace": {
    "form": {
      "name": "Título",
      "address": "Dirección",
      "hourlyRate": "Tarifa por hora"
    }
  }
}
```

#### Estilos visuales

Los estilos específicos de un componente se mantienen en su archivo `.css` asociado, evitando mezclar estilos locales con configuraciones globales.

Para valores visuales compartidos se utilizan variables CSS definidas a nivel global cuando corresponde.

Ejemplo:

```css
color: var(--color-primary-dark);
background: var(--color-light-bg);
```

La aplicación utiliza Angular Material para distintos controles de interfaz, incluyendo formularios, botones, chips, iconos y otros elementos visuales.

Los componentes deben mantener coherencia con los lineamientos visuales establecidos en el capítulo de Style Guidelines y con los mockups definidos para ParkShare.

#### TypeScript y compilación estricta

El archivo `tsconfig.json` habilita diferentes verificaciones que favorecen un código más seguro y predecible.

Entre las opciones configuradas se encuentran:

```json
{
  "noImplicitOverride": true,
  "noPropertyAccessFromIndexSignature": true,
  "noImplicitReturns": true,
  "noFallthroughCasesInSwitch": true,
  "isolatedModules": true
}
```

Angular también mantiene configuraciones estrictas para inyección de dependencias e inputs:

```json
{
  "strictInjectionParameters": true,
  "strictInputAccessModifiers": true
}
```

Por ello, se procura utilizar tipos explícitos cuando ayudan a clarificar contratos y evitar el uso innecesario de `any`.

#### Pruebas

Los componentes y servicios pueden acompañarse de archivos `.spec.ts`. El proyecto incluye Vitest dentro de sus dependencias de desarrollo y dispone del comando:

```bash
npm test
```

Para validar que la aplicación puede compilar correctamente se utiliza:

```bash
npm run build
```

o su equivalente:

```bash
ng build
```

Antes de integrar una feature a `develop`, se recomienda comprobar al menos que el proyecto compile sin errores y que las pruebas asociadas a la funcionalidad modificada continúen funcionando.

#### Convenciones de commits

Como complemento de las convenciones de código, los commits siguen el enfoque de **Conventional Commits** descrito en la sección anterior.

Formato general:

```text
type(scope): description
```

Ejemplos:

```text
feat(parking-space): implement parking space management flow
fix(parking-space): align parking-space routes to owner area
style(parking-space): align typography with design guidelines
```

Los mensajes deben describir de forma breve la intención del cambio y mantener una relación clara con la funcionalidad modificada.

En conjunto, estas convenciones permiten mantener una base de código uniforme, reducir diferencias de estilo entre desarrolladores y facilitar la integración de cambios realizados en distintos bounded contexts del proyecto.

### 5.1.4. Software Deployment Configuration

En esta sección se detalla el procedimiento de configuración del entorno de despliegue para los productos digitales del proyecto ParkShare, describiendo los pasos técnicos requeridos para publicar el código fuente alojado en el repositorio oficial.

Para la presente entrega, la estrategia de distribución se apoya en la infraestructura de GitHub, utilizando el servicio GitHub Pages para la publicación y alojamiento del contenido web de la plataforma.

**Landing Page y Documentación del Proyecto**

La publicación pública de la Landing Page (desarrollada con el marco de trabajo Angular) y del informe técnico del proyecto se ejecuta a través de GitHub Pages, siguiendo el flujo operativo que se describe a continuación:

- Estructuración del Repositorio: Creación e inicialización del repositorio remoto bajo la organización oficial de la startup (ACME Industries).

- Compilación de Producción: Ejecución del comando de construcción en Angular para generar los artefactos finales optimizados de producción (archivos estáticos HTML, JavaScript y CSS) dentro del directorio objetivo (dist/ParkShare/browser o equivalente del proyecto).

- Gestión de Ramas de Despliegue: Configuración del flujo de publicación asociando la rama principal (main) o la rama especializada de distribución (gh-pages).

- Aprovisionamiento del Servicio: Activación y validación de la fuente de publicación desde la sección de ajustes (Settings > Pages) del repositorio en GitHub.

- Emisión de Dominio Público: Generación automática de la URL pública cifrada mediante protocolo HTTPS para el acceso al sitio.

## 5.2. Landing Page, Services & Applications Implementation

En esta seccion se va a describir el proceso de implementacion del Proyecto ParkShare, donde se incluira el desarrollo, documentacion y despliegue del Landing Page.

Para este avance se implemento la primera version del Landing Page. El desarrollo se realizo utilizando GitHub como herramienta de control de versiones.

### 5.2.1. Sprint 1

En esta seccion se presentara el avance del Sprint 1 en terminos de desarrollo del producto y el trabajo colaborativo del equipo.

Durante este sprint se realizo la implementacion de la primera version del Landing Page, que se enfocara en presenta la propuesta de valor del sistema.

Asimismo se incluiran evidencias relacionadas con la planificacion del sprint, la organizacion del equipo, el desarrollo realizado, asi como los resultados obtenidos y la colaboracion.

#### 5.2.1.1. Sprint Planning 1

En esta seccion se describen los principales acuerdos y definiciones realizadas durante el Sprint Planning del Sprint 1, donde nos enfocaremos en la implementacion del Landing Page.

| Campo                                | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                         | Sprint 1                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Sprint Planning Background**       |                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Date                                 | 2026-09-26                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Time                                 | 16:30                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Location                             | Reunión virtual (Discord)                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Prepared By                          | Daril Johan Palomino Vilcañaupa                                                                                                                                                                                                                                                                                                                                                                                                             |
| Attendees (to planning meeting)      | Palomino Vilcañaupa, Daril Johan - Tello Palacios, Fabrizio Rafael - Checa Burga, Oscar Diego - Yanac Flores, Gabriel Stefano - Urviola Condori, Mateo Sebastian                                                                                                                                                                                                                                                                            |
| **Sprint 1 – Review Summary**        | En esta entrega se tomo encuenta el Product Backlog definido y los diseños web de la landing page.                                                                                                                                                                                                                                                                                                                                          |
| **Sprint 1 – Retrospective Summary** | Para esta entrega no se aplico. No obstante, el equipo se enfoco en la distribucion de tareas y comunicacion constante.                                                                                                                                                                                                                                                                                                                     |
| **Sprint Goal & User Stories**       |                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Sprint 1 Goal                        | Our goal is to build a fully functional and responsive landing page that clearly communicates ACME Industries' value proposition through its ParkShare solution. We believe this site will allow potential customers to accurately understand the product's benefits. We will confirm the success of this objective when users can view the platform, navigate smoothly between its main sections, and access it correctly from any device. |
| User Stories incluidas en el Sprint  | US31: Visualizar Landing Page; US32: Navegar entre secciones del Landing Page; US33: Visualización responsive del Landing Page                                                                                                                                                                                                                                                                                                              |
| **Sprint 1 speed of work**           | 9 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **The sum of history points**        | 9 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                              |

---

| Campo                                   | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :-------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint Goal & User Stories**          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sprint 1 Goal**                       | Nuestro objetivo se enfoca en construir una Landing Page totalmente funcional y adaptativa que comunique con claridad la propuesta de valor de ParkShare para conductores y propietarios[cite: 173, 174]. Consideramos que esto permitirá a los visitantes comprender de forma precisa los beneficios del servicio[cite: 173, 174]. Confirmaremos el éxito de este objetivo cuando los usuarios puedan explorar el sitio público, interactuar sin fricciones entre sus secciones principales y acceder de manera óptima desde cualquier dispositivo. |
| **User Stories incluidas en el Sprint** | **US27**: Información para conductores en el Landing Page; **US28**: Información para propietarios en el Landing Page; **US29**: Información sobre funcionamiento y confianza; **US30**: Redirección desde el Landing Page a la Web Application.                                                                                                                                                                                                                                                                                                     |
| **Sprint 1 Velocity**                   | 8 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Sum of Story Points**                 | 8 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

#### 5.2.1.2. Aspect Leaders and Collaborators

Para este primer sprint, los frentes de trabajo se enfocaron en la construcción integral de la Landing Page de ParkShare, abarcando la maquetación visual, el flujo de navegación entre módulos y la adaptabilidad para múltiples pantallas (responsive design).

A continuación, se presenta la distribución de roles según las responsabilidades asignadas en el sprint (L: Líder, C: Colaborador, A: Apoyo, X: Sin participación directa)

| Team Member (Last Name, First Name)  | GitHub Username | Estructura del Landing Page | Navegación entre secciones | Diseño Responsive |
| :----------------------------------- | :-------------- | :-------------------------: | :------------------------: | :---------------: |
| **Palomino Vilcañaupa, Daril Johan** | `Daroh19`       |              C              |             C              |         C         |
| **Urviola Condori, Mateo Sebastian** | `BeyaminUv`     |              C              |             C              |         C         |
| **Checa Burga, Oscar Diego**         | `OscarCheca`    |              C              |             L              |         L         |
| **Tello Palacios, Fabrizio Rafael**  | `F4bris`        |              C              |             C              |         C         |
| **Yanac Flores, Gabriel Stefano**    | `u20241d945`    |              L              |             C              |         L         |

#### 5.2.1.3. Sprint Backlog 1

Durante el Sprint 1, la prioridad principal fue el desarrollo y despliegue de la Landing Page de ParkShare, diseñada para exponer de forma transparente, intuitiva y accesible la propuesta de valor del sistema, respondiendo a las necesidades de los conductores urbanos y de los propietarios de cocheras en Lima.

El seguimiento del Sprint Backlog se administró de manera ágil mediante la plataforma Trello. A través de un flujo estructurado en columnas (To-Do, In Progress y Done), las User Stories del portal web se dividieron en tareas técnicas específicas de maquetación, diseño y maquetado de componentes interactivos.

#### 5.2.1.4. Development Evidence for Sprint Review

En este Sprint se logró la implementación de la Landing Page de ParkShare, estructurando su arquitectura web mediante HTML5, CSS3 y JavaScript, así como la navegación fluida entre sus secciones principales y el desarrollo del diseño adaptativo para dispositivos móviles y de escritorio.

| Repository                        | Commit ID | Commit Message                                                                            | Commit Message Body                                                                                               | Commit Date |
| :-------------------------------- | :-------- | :---------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :---------- |
| **Daroh19/Proyect-Park-Share**    | `6ad44ab` | `feat: add final sections for Proyect-Park-Share.`                                        | Se implemento las seccciones de Footer y questions en la pagina web.                                              | 18/09/2026  |
| **BeyaminUv/Proyect-Park-Share**  | `7b1d344` | `feat(css2): add styles for toast notifications and responsive adjustments in styles.css` | Implementacion de secciones de css de la landing page.                                                            | 18/09/2026  |
| **OscarCheca/Proyect-Park-Share** | `becd907` | `docs: add images and initial documentation and docs: add javascript for landing page`    | Implementacion de de seccion de documentacion dentro de la landing page.                                          | 19/09/2026  |
| **F4bris/Proyect-Park-Share**     | `c047492` | `feat(css): implement CSS variables for color palette, typography, and layout styles`     | Implementacion de variables de colores , topografia y javascript.                                                 | 19/09/2026  |
| **u20241d945/Proyect-Park-Share** | `becd907` | `feat: Add initial index.html for Proyect-Park-Share`                                     | Se implementan las secciones principales del index(hero +nabvar, Map & Parking cards and Video showcase section). | 19/09/2026  |

#### 5.2.1.5. Execution Evidence for Sprint Review

En el Sprint 1 se logró implementar con éxito la Landing Page de ParkShare (desarrollada por ACME Industries), permitiendo comunicar de forma transparente y efectiva la propuesta de valor de la plataforma tanto para conductores que buscan estacionamiento como para propietarios de cocheras privadas en Lima.

A continuación, se presentan las evidencias visuales que respaldan las principales vistas y componentes implementados durante este Sprint:

Link de la Pagina Web: https://1asi0729-7793-parkshare.github.io/landing-page-ParkShare/

Screenshots del Landing Page

Vista General(Hero + Navbar)

![HERO + NAVBAR](../report/assets/landing1.png)

Vista Demo de Cocheras(Demo)

![COCHERAS DISPONIBLES](../report/assets/landing2.png)

Videos de Demo(Demo)

![Demo](../report/assets/landing3.png)

Planes del Producto

![Planes](../report/assets/landing4.png)

Pasos de Reserva

![Pasos](../report/assets/landing5.png)

Beneficios

![Beneficios](../report/assets/landing6.png)

About the Team

![Team](../report/assets/landing7.png)

Seccion Footer + Questions

![footer](../report/assets/landing8.png)

### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el desarrollo del Sprint 1, el alcance del equipo se centró exclusivamente en el diseño, maquetación y despliegue de la Landing Page de ParkShare (correspondiente a las historias de usuario US27, US28, US29 y US30), empleando tecnologías frontend estáticas (HTML5, CSS3 y JavaScript).

Debido a que en esta primera iteración no se abordó el desarrollo de lógica de servidor, persistencia de datos ni exposición de APIs RESTful, no se implementaron ni documentaron endpoints bajo la especificación OpenAPI/Swagger durante el Sprint 1. La arquitectura de servicios web y su respectiva documentación interactiva fueron planificadas e iniciadas a partir del siguiente sprint del proyecto.

| Endpoint    | Método HTTP | Sintaxis de llamada                                                            | Parámetro | Enlace de documentación            |
| ----------- | ----------- | ------------------------------------------------------------------------------ | --------- | ---------------------------------- |
| _No aplica_ | —           | _Sin endpoints implementados en Sprint 1 (alcance exclusivo de Landing Page)._ | —         | _Disponible a partir del Sprint 2_ |

### 5.2.1.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 1, las actividades de despliegue se centraron exclusivamente en la publicación de la Landing Page de ParkShare, desarrollada con HTML5, CSS3 y JavaScript. Para ello, se utilizó el servicio GitHub Pages vinculado directamente al repositorio oficial del equipo (landing-page-ParkShare), logrando automatizar la publicación web ante cada integración en la rama principal (main). Respecto a los demás componentes de la solución , no se realizaron despliegues en esta primera iteración al encontrarse fuera del alcance planificado para el sprint.

A continuación, se detalla el proceso de configuración y despliegue ejecutado:

<div align="center">
  <img src="../assets/chapter-05/Evidence-general-Sprint1.png"
       alt="Configuración general del repositorio y rama base"
       width="900">
  <p>
    <i><b>Figura 1 :</b> Configuración general del repositorio y rama base.</i>
  </p>
</div>

<br><br>

<div align="center">
  <img src="../assets/chapter-05/Evidence-Pages-Sprint1.png"
       alt="Configuración de GitHub Pagese"
       width="900">
  <p>
    <i><b>Figura 2 :</b> Configuración de GitHub Pages.</i>
  </p>
</div>
 <br><br>

<div align="center">
  <img src="../assets/chapter-05/deployment-github-pages.png"
       alt="Verificación de ejecuciones y estado del entorno en producción"
       width="900">
  <p>
    <i><b>Figura 3 :</b> Verificación de ejecuciones y estado del entorno en producción.</i>
  </p>
</div>

### 5.2.1.8. Team Collaboration Insights during Sprint 1.

Durante el desarrollo del Sprint 1, el equipo ACME Industries mantuvo una dinámica de trabajo colaborativa y organizada para cumplir con la implementación y despliegue de la Landing Page de ParkShare. La coordinación diaria se gestionó mediante reuniones rápidas de sincronización a través de Discord y mensajería instantánea, mientras que el seguimiento del avance de tareas se centralizó en un tablero en Trello donde cada integrante actualizaba el estado de sus asignaciones (To Do, In Progress y Done).

<div align="center">
  <img src="../assets/chapter-05/colaboracion-sprint1.png"
       alt="Evidencia de la colaboracion en equipo"
       width="900">
  <p>
    <i><b>Figura 1 :</b> Evidencia de la colaboracion en equipo.</i>
  </p>
</div>

## 5.2.2. Sprint 2

En esta sección se presenta el avance del Sprint 2 en términos de desarrollo del producto y trabajo colaborativo del equipo.

Durante este sprint se implementó la primera versión de la Web Application de ParkShare, desarrollada en Angular con Angular Material, internacionalización (inglés y español) y una arquitectura basada en Domain-Driven Design. El avance se centró en la estructura general de la aplicación (barra lateral de navegación y selector de rol Conductor / Propietario) y en el módulo de perfil del conductor, que incluye el registro de su vehículo y la carga de documentos de verificación.

Asimismo, se incluyen evidencias de la planificación del sprint, la organización del equipo, el desarrollo realizado y los resultados obtenidos.

#### 5.2.2.1. Sprint Planning 2

En esta sección se describen los principales acuerdos y definiciones realizados durante el Sprint Planning del Sprint 2, donde el equipo se enfocó en la implementación de la Web Application para el rol de Conductor.

| Campo                                   | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| :-------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                            | Sprint 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Sprint Planning Background**          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Date                                    | 2026-10-10                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Time                                    | 16:30                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Location                                | Reunión virtual (Discord)                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Prepared By                             | Tello Palacios, Fabrizio Rafael                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Attendees (to planning meeting)         | Palomino Vilcañaupa, Daril Johan - Tello Palacios, Fabrizio Rafael - Checa Burga, Oscar Diego - Yanac Flores, Gabriel Stefano - Urviola Condori, Mateo Sebastian                                                                                                                                                                                                                                                                                                                                       |
| **Sprint 2 – Review Summary**           | En esta entrega se tomó en cuenta el Sprint 1 (Landing Page), el Product Backlog definido y los prototipos de la Web Application diseñados en el capítulo IV.                                                                                                                                                                                                                                                                                                                                          |
| **Sprint 2 – Retrospective Summary**    | Funcionó correctamente la separación de responsabilidades por capas (DDD) y el uso de json-server para validar los flujos de interfaz sin depender aún del backend. Como dificultad, se presentaron ajustes en las rutas por rol y validaciones de formularios, por lo que para el Sprint 3 se acordó estandarizar los contratos de endpoints antes de iniciar la integración con Spring Bootsprint                                                                                                    |
| **Sprint Goal & User Stories**          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Sprint 2 Goal**                       | Nuestro objetivo es construir la primera versión de la Web Application de ParkShare, con una navegación clara por rol y un perfil de conductor funcional. Consideramos que esto permitirá a los conductores mantener actualizados los datos de su vehículo y gestionar sus documentos de verificación. Confirmaremos el éxito de este objetivo cuando el conductor pueda consultar, editar y guardar la información de su vehículo, y cargar sus documentos, con los datos persistidos en la Fake Api. |
| **User Stories incluidas en el Sprint** | **US04**: Registro de vehículo; **US03**: Verificación de identidad (carga de documentos y estados de revisión).                                                                                                                                                                                                                                                                                                                                                                                       |
| **Sprint 2 Velocity**                   | 11 Story PointsTrello                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Sum of Story Points**                 | 11 Story Points (US04: 3, US03: 8)                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

#### 5.2.2.2. Aspect Leaders and Collaborators

Para este sprint, los frentes de trabajo se enfocaron en la estructura de la Web Application, el módulo de perfil del conductor y la API simulada que respalda sus datos.

A continuación, se presenta la distribución de roles según las responsabilidades asignadas en el sprint (L: Líder, C: Colaborador, A: Apoyo, X: Sin participación directa)

| Team Member                          | GitHub Username | Layout y navegación | Perfil y vehículo (US04) | Verificación de documentos (US03) | API simulada (json-server) |
| :----------------------------------- | :-------------- | :-----------------: | :----------------------: | :-------------------------------: | :------------------------: |
| **Palomino Vilcañaupa, Daril Johan** | `Daroh19`       |          …          |            …             |                 …                 |             …              |
| **Urviola Condori, Mateo Sebastian** | `BeyaminUv`     |          …          |            …             |                 …                 |             …              |
| **Checa Burga, Oscar Diego**         | `OscarCheca`    |          …          |            …             |                 …                 |             …              |
| **Tello Palacios, Fabrizio Rafael**  | `F4bris`        |          C          |            L             |                 C                 |             C              |
| **Yanac Flores, Gabriel Stefano**    | `u20241d945`    |          …          |            …             |                 …                 |             …              |

#### 5.2.2.3. Sprint Backlog 2

Durante el Sprint 2, la prioridad principal fue el desarrollo de la primera versión de la Web Application de ParkShare para el rol de Conductor, respondiendo a la necesidad de mantener un perfil vigente y confiable dentro de la plataforma.

El seguimiento del Sprint Backlog se administró mediante Trello, con las columnas To-Do, In Progress y Done. Las User Stories se dividieron en las siguientes tareas técnicas:

| User Story  | Tarea técnica                                                                                                      | Estado  |
| :---------- | :----------------------------------------------------------------------------------------------------------------- | :-----: |
| Transversal | Configuración del proyecto Angular, Angular Material, tema y estructura por bounded contexts (`shared`, `profile`) | TO-DONE |
| Transversal | Layout con barra lateral, selector de rol Conductor / Propietario y rutas por vista                                | TO-DONE |
| Transversal | Internacionalización con ngx-translate (EN / ES) y selector de idioma                                              | TO-DONE |
| US04        | Entidad `Profile`, assembler, endpoint y servicio de infraestructura                                               | TO-DONE |
| US04        | Vista de detalle del perfil con datos del vehículo registrado                                                      | TO-DONE |
| US04        | Formulario de edición del vehículo con validaciones (placa, modelo, tipo)                                          | TO-DONE |
| US03        | Entidad `VerificationDocument`, assembler, endpoint y servicio                                                     | TO-DONE |
| US03        | Lista de documentos con estado (Verificado, En revisión, Rechazado) y carga de archivo                             | TO-DONE |
| Transversal | API simulada con json-server (`db.json`)                                                                           | TO-DONE |

#### 5.2.2.4. Development Evidence for Sprint Review

En este Sprint se logró la implementación de la estructura base de la Web Application de ParkShare y del módulo de perfil del conductor, aplicando una arquitectura por capas (domain, application, infrastructure y presentation) separada en bounded contexts, con estado manejado mediante signals y sin valores fijos en el código (URLs en archivos de entorno y textos en archivos de idioma).

| Repository           | Branch    | Commit Id | Commit Message                                                                                                   | Commit Message Body | Committed on |
| :------------------- | :-------- | :-------- | :--------------------------------------------------------------------------------------------------------------- | :------------------ | :----------- |
| `ParkShare-frontend` | `main`    | `77b3cd7` | `Merge branch 'release/1.0.0' into main`                                                                         | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `bcb9971` | `feat(dashboard): create dashboard view`                                                                         | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `5c6385c` | `Merge branch 'feature/booking.1' into develop`                                                                  | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `5e1f219` | `update(booking): add day time`                                                                                  | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `aab1937` | `update(booking): add owner requets`                                                                             | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `2b33956` | `update(booking): add booking routes types service`                                                              | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `f04e5bb` | `update(booking): add driver-reservation`                                                                        | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `09a9c05` | `update(booking): add parking-listing`                                                                           | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `b396d9b` | `update(booking): add driver-search`                                                                             | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `945fd33` | `update(booking): add listing`                                                                                   | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `ef446ee` | `update(booking): add reservation`                                                                               | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `8a6fa6b` | `update(booking): add request component`                                                                         | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `bd8d7bc` | `update(booking): add search-filter component`                                                                   | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `946bb5d` | `update(booking): add booking store`                                                                             | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `6c0b933` | `Merge pull request #1 from 1ASI0729-7793-ParkShare/feature/Payment-Payouts`                                     | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `ba495ea` | `feat(payments): update owner payout details and adjust navigation routes`                                       | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `53a983d` | `feat: add reputation notifications feature with components for notifications, ratings, and user reputation`     | —                   | 2026-10-09   |
| `ParkShare-frontend` | `develop` | `8f4e3cd` | `feat(payments): implement owner income management with payout and transaction details.`                         | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `6c7dd8b` | `Merge branch 'feature/reputation&notifications' into develop`                                                   | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `144f0af` | `feat(notifications-page): create notifications page component with recipient ID input and notification loading` | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `9065171` | `feat(reputation-page): create reputation page component with user ID input and data loading`                    | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `5a8645a` | `feat(reputation-summary): create reputation summary component with user reputation input`                       | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `ec87136` | `feat(rating-form): create rating form component with score selection and submission logic`                      | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `728598b` | `feat(notification-bell): create notification bell component with dynamic loading of notifications`              | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `dec776a` | `feat(notifications): create notifications page component with dynamic content display`                          | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `867e397` | `feat(reputation): create reputation page component with reviews display`                                        | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `0b4ffb3` | `feat: Add parking space title and features`                                                                     | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `6073420` | `fix: Align parking-space routes to owner area`                                                                  | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `1fa3cd8` | `feat(booking-verification): implement HttpBookingVerificationAdapter for managing booking verification`         | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `c197170` | `feat(notification): implement HttpNotificationRepository for managing notifications`                            | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `0a40b33` | `Merge branch 'feature/parking-space-management' into develop`                                                   | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `7ef66d8` | `feat(rating): implement HttpRatingRepository for managing ratings and user reputations`                         | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `b21dbb3` | `feat(notification): implement NotificationsApiEndpoint for handling notification API interactions`              | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `d11954d` | `feat(reputation): implement UserReputationsApiEndpoint for handling user reputation API interactions`           | —                   | 2026-10-08   |
| `ParkShare-frontend` | `develop` | `ab23951` | `feat(rating): implement RatingsApiEndpoint for handling rating API interactions`                                | —                   | 2026-10-08   |

#### 5.2.2.5. Execution Evidence for Sprint Review

En el Sprint 2 se logró implementar la primera versión funcional de la Web Application de ParkShare. A continuación, se presentan las evidencias visuales correspondientes al bounded context **Parking Space Management**, encargado de permitir que los propietarios administren los espacios de estacionamiento que publican dentro de la plataforma.

**Gestión de espacios de estacionamiento del propietario**

La siguiente vista muestra el estado inicial de la sección **Mis cocheras**, antes de que el propietario haya registrado un espacio de estacionamiento. Desde esta pantalla puede iniciar el proceso de publicación mediante la opción correspondiente.

<div align="center">
  <img src="../assets/chapter-05/parking-space-management-execution-1.png"
       alt="Vista inicial de Mis cocheras"
       width="900">
  <p>
    <i><b>Figura:</b> Vista inicial de Mis cocheras sin espacios publicados.</i>
  </p>
</div>

Al seleccionar la opción para publicar una nueva cochera, el sistema presenta un formulario donde el propietario puede ingresar la información requerida para registrar su espacio de estacionamiento, incluyendo los datos necesarios para definir sus características y condiciones de publicación.

<div align="center">
  <img src="../assets/chapter-05/parking-space-management-execution-2.png"
       alt="Formulario para publicar una cochera"
       width="900">
  <p>
    <i><b>Figura:</b> Formulario de publicación de una nueva cochera.</i>
  </p>
</div>

Una vez completado correctamente el formulario y realizada la publicación, el espacio registrado aparece dentro de la sección **Mis cocheras**, permitiendo al propietario visualizar y continuar administrando su publicación.

<div align="center">
  <img src="../assets/chapter-05/parking-space-management-execution-3.png"
       alt="Cochera publicada en Mis cocheras"
       width="900">
  <p>
    <i><b>Figura:</b> Visualización de una cochera publicada correctamente.</i>
  </p>
</div>

Estas evidencias demuestran el flujo principal de publicación de espacios de estacionamiento implementado en el bounded context **Parking Space Management**, desde el estado inicial sin publicaciones hasta el registro y visualización de una nueva cochera.

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante este sprint, los datos del perfil se consumen desde una API REST simulada con json-server. La URL base y las rutas de cada recurso se definen en los archivos de entorno de la aplicación.

| Recurso    | Método | Ruta                          | Descripción                                                            |
| :--------- | :----- | :---------------------------- | :--------------------------------------------------------------------- |
| Perfil     | GET    | `/profiles`                   | Obtiene los perfiles registrados                                       |
| Perfil     | PUT    | `/profiles/{id}`              | Actualiza los datos del vehículo del perfil                            |
| Documentos | GET    | `/verificationDocuments`      | Obtiene los documentos de verificación                                 |
| Documentos | PUT    | `/verificationDocuments/{id}` | Registra el archivo cargado y pasa el documento a estado "En revisión" |

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

1.- ![Evidencia](../assets/chapter-05/environments-configuration.png)

2.- [Evidencia](../assets/chapter-05/link-web-app.png)

3.- ![Evidencia](../assets/chapter-05/Frotend-view.png)

Link de la Web Application:https://1asi0729-7793-parkshare.github.io/ParkShare-frontend/

#### 5.2.2.8. Team Collaboration Insights during Sprint

Frotend:

![Evidencia de participacion Sprint 2](../assets/chapter-05/Frotend-Sprint3.png)

### 5.2.3. Sprint 3

En esta sección se presenta el avance del Sprint 3 en términos de desarrollo del producto y trabajo colaborativo del equipo.

Durante este sprint se implementó la primera versión de los Web Services de ParkShare, desarrollados en Spring Boot con Java 21, y se realizó su integración progresiva con la Web Application en Angular, reemplazando la dependencia de la Fake API utilizada en el sprint anterior.
El avance se centró en la exposición y consumo de los servicios RESTful para autenticación y roles, gestión y publicación de cocheras, reservas e historial del conductor, pagos y transferencias, dashboard analítico del propietario, así como el reporte de incidentes con carga de archivos y alertas de emergencia.

Asimismo, se incluyen evidencias de la planificación del sprint, la organización del equipo, el desarrollo realizado, la documentación de la API y los resultados obtenidos.

#### 5.2.3.1. Sprint Planning 3

En esta sección se describen los principales acuerdos y definiciones realizados durante el Sprint Planning del Sprint 3, donde el equipo se enfocó en el desarrollo de la primera versión de los Web Services (Spring Boot / Java 21) y su integración completa con la Web Application en Angular, reemplazando la dependencia de la Fake API utilizada en el sprint anterior[cite: 1].

| Campo                                   | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :-------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                            | Sprint 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Sprint Planning Background**          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Date                                    | 2026-11-13                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Time                                    | 16:30                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Location                                | Reunión virtual (Discord)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Prepared By                             | Palomino Vilcañaupa, Daril Johan                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Attendees (to planning meeting)         | Palomino Vilcañaupa, Daril Johan - Tello Palacios, Fabrizio Rafael - Checa Burga, Oscar Diego - Yanac Flores, Gabriel Stefano - Urviola Condori, Mateo Sebastian                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Sprint 3 – Review Summary**           | En esta entrega se implementó y desplegó la API RESTful de ParkShare en Render (`ParkShare-Platform`), documentada con Swagger/OpenAPI, y se integró con la Web Application (`ParkShare-frontend`) desplegada en GitHub Pages, cubriendo los bounded contexts de IAM, gestión de cocheras, reservas, pagos, analítica del propietario, incidentes y alertas de emergencia.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Sprint 3 – Retrospective Summary**    | El equipo logró una integración fluida entre backend y frontend gracias a la definición previa de contratos REST y arquitectura por bounded contexts. Como oportunidad de mejora, se identificó la necesidad de estandarizar desde el inicio del sprint los endpoints transversales (como carga de archivos y alertas) para evitar ajustes de última hora en los entornos de despliegue.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Sprint Goal & User Stories**          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sprint 3 Goal**                       | Nuestro objetivo es desarrollar e integrar la primera versión funcional de los Web Services de ParkShare con la Web Application en Angular, eliminando la dependencia de datos simulados. Consideramos que esto permitirá ejecutar de extremo a extremo los flujos principales de autenticación, gestión de cocheras, reservas, pagos, analítica e incidentes. Confirmaremos el éxito de este objetivo cuando tanto el backend como el frontend estén desplegados y operando sobre la API REST en producción.                                                                                                                                                                                                                                                                                                                                                                        |
| **User Stories incluidas en el Sprint** | **US01**: Registro de usuario (5 pts); **US02**: Inicio de sesión (3 pts); **US05**: Servicio API de usuarios e identidad (8 pts); **US06**: Publicación de espacio de estacionamiento (5 pts); **US07**: Edición de espacio publicado (3 pts); **US08**: Configuración de disponibilidad (5 pts); **US09**: Configuración de tarifa (3 pts); **US10**: Servicio API de espacios de estacionamiento (8 pts); **US15**: Solicitud de reserva (5 pts); **US16**: Servicio API de búsqueda y reservas (8 pts); **US17**: Confirmación de solicitud de reserva (5 pts); **US18**: Cancelación de reserva (5 pts); **US22**: Pago de reserva (8 pts); **US23**: Consulta de ingresos del propietario (3 pts); **US24**: Calificación después de una reserva (3 pts); **US25**: Recepción de notificaciones (5 pts); **US26**: Servicio API de pagos, reputación y notificaciones (8 pts). |
| **Sprint 3 Velocity**                   | 90 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sum of Story Points**                 | 90 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

#### 5.2.3.2. Aspect Leaders and Collaborators

Para este tercer sprint, los frentes de trabajo se distribuyeron según los bounded contexts de la plataforma, abarcando tanto la construcción de los servicios REST en `ParkShare-Platform` como su consumo en `ParkShare-frontend`.

A continuación, se presenta la distribución de roles según las responsabilidades asignadas en el sprint
(**L**: Líder, **C**: Colaborador, **A**: Apoyo, **X**: Sin participación directa):

| Team Member (Last Name, First Name)  | GitHub Username | IAM y Seguridad (`US01, US02, US05`) | Espacios y Publicaciones (`US06–US10`) | Reservas e Historial (`US15–US18`) | Pagos, Reputación y Analytics (`US22–US26`) | Incidentes, Alertas y Despliegue |
| :----------------------------------- | :-------------- | :----------------------------------: | :------------------------------------: | :--------------------------------: | :-----------------------------------------: | :------------------------------: |
| **Palomino Vilcañaupa, Daril Johan** | `Daroh19`       |                 [X]                  |                  [A]                   |                [A]                 |                     [A]                     |               [C]                |
| **Urviola Condori, Mateo Sebastian** | `BeyaminUv`     |                 [A]                  |                  [C]                   |                [L]                 |                     [C]                     |               [A]                |
| **Checa Burga, Oscar Diego**         | `OscarCheca`    |                 [L]                  |                  [C]                   |                [A]                 |                     [A]                     |               [C]                |
| **Tello Palacios, Fabrizio Rafael**  | `F4bris`        |                 [C]                  |                  [L]                   |                [L]                 |                     [A]                     |               [L]                |
| **Yanac Flores, Gabriel Stefano**    | `u20241d945`    |                 [A]                  |                  [A]                   |                [C]                 |                     [X]                     |               [C]                |

#### 5.2.3.3. Sprint Backlog 3

Durante el Sprint 3, la prioridad principal fue la construcción de los Web Services en Spring Boot y la migración de los repositorios del frontend Angular hacia la API REST desplegada[cite: 1].

El seguimiento del Sprint Backlog se administró mediante Trello utilizando una codificación jerárquica (`US[Contexto][ID]-TSK3XX`) que vincula cada tarea técnica del sprint con su User Story original en el Product Backlog, organizadas en las columnas _To-Do_, _In Progress_ y _Done_[cite: 1, 6]:

| User Story Base                  | Código Tarea (Trello) | Tarea técnica                                                                                                                                                                      | Estado |
| :------------------------------- | :-------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----: |
| US01 / US02 / US05               | `USIAM01-TSK301`      | Implementación de endpoints de registro (`POST /users`), autenticación JWT (`POST /tokens`) y roles (`GET /roles`) en Spring Boot.                                                 |  Done  |
| US05                             | `USIAM05-TSK302`      | Implementación de endpoints de perfiles (`/profiles`) y documentos de verificación (`/verification-documents`) e integración HTTP en Angular.                                      |  Done  |
| US06 / US07 / US08 / US09 / US10 | `USPSM10-TSK303`      | Implementación del CRUD de `/parking-spaces` y `/parking-listings` (`PUT`, `PATCH`, filtros por propietario, fotos y periodos de disponibilidad).                                  |  Done  |
| US06 / US07                      | `USPSM06-TSK304`      | Integración del repositorio HTTP de espacios en Angular (`ParkShare-frontend`) conectado a `/parking-listings`.                                                                    |  Done  |
| US15 / US16 / US17 / US18        | `USBKG16-TSK305`      | Implementación de endpoints `/bookings` (`POST`, `GET`, `PUT`) en Spring Boot para gestión de reservas.                                                                            |  Done  |
| US15 / US18                      | `USBKG15-TSK306`      | Desarrollo e integración de la vista de historial de reservas del conductor (`/driver/history`) con resumen y filtros en Angular.                                                  |  Done  |
| US22 / US26                      | `USPAY26-TSK307`      | Implementación de endpoints de transacciones (`/payment-transactions`), resumen de ingresos (`/owner-payouts`) y solicitud de transferencia (`POST /owner-payouts/{id}/transfer`). |  Done  |
| US22                             | `USPAY22-TSK308`      | Integración del flujo de solicitud de transferencia de ingresos del propietario en la Web Application.                                                                             |  Done  |
| US24 / US25 / US26               | `USREP26-TSK309`      | Implementación de servicios REST para calificaciones (`/ratings`), reputación (`/user-reputations/{userId}`) y notificaciones (`/notifications`).                                  |  Done  |
| US23 / US26                      | `USANL23-TSK310`      | Implementación del endpoint `GET /owner-dashboard?ownerId={id}` e integración de indicadores calculados en el dashboard del propietario en Angular.                                |  Done  |
| Transversal                      | `USSAF00-TSK311`      | Implementación del servicio de archivos (`/files`), `FileUploadService` en Angular, reportes de incidentes (`/incidents`) con fotos y alertas de emergencia (`/emergency-alerts`). |  Done  |
| Transversal                      | `USOPS00-TSK312`      | Configuración de `Dockerfile`, carga de datos semilla (`seed`), despliegue del backend en Render y workflow CI/CD del frontend en GitHub Pages.                                    |  Done  |

URL del Trello(Sprint 3): https://trello.com/b/KHiki8SD/product-backlog-3

##### Sprint 3 Traceability Matrix

Con la finalidad de fortalecer la trazabilidad entre los requerimientos funcionales, la planificación del Sprint 3, las actividades de desarrollo y las evidencias de aceptación, se presenta una matriz que relaciona las User Stories del Product Backlog con las tareas técnicas registradas en Trello y los commits representativos de su implementación.

Las estimaciones corresponden a los Story Points definidos en el Product Backlog del Capítulo III. Los integrantes asociados a cada tarea representan los autores de las contribuciones identificadas en los repositorios, complementando la distribución de responsabilidades establecida en la matriz de Aspect Leaders and Collaborators.

Para identificar los repositorios se utilizan las siguientes abreviaturas:

- BE: ParkShare-Platform (Backend).
- FE: ParkShare-frontend (Frontend).

| User Stories                 | Story Points por US | Task ID          | Responsable / Colaboradores identificados | Commit de referencia                                                                                                                                                                                                                                                                  | Prueba de aceptación                                                                                 | Estado de aceptación         |
| ---------------------------- | ------------------- | ---------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------- |
| US01, US02, US05             | 5, 3, 8             | USPSIAM01-TSK301 | BeyaminUv                                 | [BE: 158193c](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/158193c)                                                                                                                                                                                           | Registro, autenticación y rechazo de credenciales inválidas. EC01, EC02.                             | Pendiente de acreditar       |
| US05                         | 8                   | USIAM05-TSK302   | OscarCheca, u20241d945                    | [BE: 81094a5](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/81094a5), [BE: 22139d5](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/22139d5)                                                                                              | Registro y consulta de perfiles y documentos de verificación.                                        | Pendiente de acreditar       |
| US06, US07, US08, US09, US10 | 5, 3, 5, 3, 8       | USPSM10-TSK303   | OscarCheca                                | [BE: e6e04c6](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/e6e04c6), [BE: 0ff3dce](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/0ff3dce)                                                                                              | Creación, consulta y actualización de espacios. EC03, EC04, EC05.                                    | Evidencia documental parcial |
| US06, US07                   | 5, 3                | USPSM06-TSK304   | F4bris                                    | [FE: de32ea3](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/de32ea3)                                                                                                                                                                                           | Publicación y edición de espacios desde la Web Application.                                          | Evidencia documental parcial |
| US15, US16, US17, US18       | 5, 8, 5, 5          | USBKG16-TSK305   | OscarCheca                                | [BE: 6adccbf](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/6adccbf), [BE: e39db59](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/e39db59)                                                                                              | Creación y actualización de reservas, conflictos de disponibilidad y cancelación. EC06, EC07, EC08.  | Pendiente de acreditar       |
| US15, US18                   | 5, 5                | USBKG15-TSK306   | F4bris                                    | [FE: 99c68e3](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/99c68e3), [FE: 8dd0525](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/8dd0525)                                                                                              | Visualización del historial y filtrado de reservas según su estado.                                  | Evidencia documental parcial |
| US22, US26                   | 8, 8                | USPAY26-TSK307   | BeyaminUv                                 | [BE: 735ab8f](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/735ab8f), [BE: 9386cbf](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/9386cbf)                                                                                              | Consulta de transacciones, cálculo de ingresos y validación de solicitudes de transferencia.         | Evidencia documental parcial |
| US22                         | 8                   | USPAY22-TSK308   | F4bris                                    | [FE: 5754387](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/5754387)                                                                                                                                                                                           | Solicitud de transferencia y actualización del saldo del propietario.                                | Pendiente de acreditar       |
| US24, US25, US26             | 3, 5, 8             | USREP26-TSK309   | OscarCheca, F4bris                        | [BE: 6fe0e58](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/6fe0e58), [BE: 1cad747](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/1cad747)                                                                                              | Registro de valoraciones, actualización de reputación y gestión de notificaciones. EC13, EC14, EC15. | Pendiente de acreditar       |
| US23, US26                   | 3, 8                | USANL23-TSK310   | Daroh19, F4bris                           | [BE: bd8138e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/bd8138e), [FE: 804a704](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/804a704)                                                                                              | Consulta de indicadores y visualización del dashboard del propietario.                               | Evidencia documental parcial |
| Transversal                  | No aplica           | USSAF00-TSK311   | OscarCheca, F4bris, u20241d945            | [BE: cb9b260](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/cb9b260), [BE: e671a67](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/e671a67), [BE: d011dd6](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/d011dd6) | Registro de incidentes, carga de fotografías y gestión de alertas de emergencia.                     | Evidencia documental parcial |
| Transversal                  | No aplica           | USOPS00-TSK312   | F4bris                                    | [BE: 03b5e8b](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/03b5e8b), [FE: c1b34fd](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/c1b34fd)                                                                                              | Acceso a las aplicaciones desplegadas y comprobación de comunicación con los Web Services.           | Evidencia documental parcial |

##### Interpretación del estado de aceptación

Los estados de las tareas registrados en Trello representan el seguimiento realizado por el equipo durante el desarrollo. Sin embargo, el estado Done no constituye por sí mismo evidencia del cumplimiento de todos los criterios de aceptación asociados a una User Story.

Para fortalecer la verificación se emplean los siguientes estados:

- Aceptado: el escenario cuenta con evidencia de ejecución y cumple el resultado esperado.
- Evidencia documental parcial: existen capturas, referencias o pruebas documentadas, pero todavía no se acredita la totalidad de los criterios de aceptación.
- Pendiente de acreditar: se requiere completar o vincular la evidencia de ejecución correspondiente.
- No aceptado: el resultado obtenido durante una prueba no cumple el criterio establecido.

Los escenarios identificados mediante los códigos EC corresponden a la matriz de escenarios críticos del apartado 3.1 User Stories.

Las evidencias de ejecución y pruebas de servicios se desarrollan en los apartados 5.2.3.5 y 5.2.3.6, respectivamente.

##### Resumen de trazabilidad

| Indicador                                     | Cantidad |
| --------------------------------------------- | -------: |
| User Stories planificadas                     |       17 |
| Story Points planificados                     |       90 |
| Tareas técnicas registradas                   |       12 |
| Tareas marcadas como Done en Trello           |       12 |
| Tareas vinculadas con commits representativos |       12 |

Los Story Points corresponden a las historias de usuario únicas del Sprint y no deben sumarse nuevamente cuando una misma historia se relaciona con diferentes tareas técnicas.

Repositorio de Web Services: [ParkShare-Platform](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform).

Repositorio de Web Application: [ParkShare-frontend](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend).

Tablero de seguimiento: [Sprint Backlog 3 - Trello](https://trello.com/b/KHiki8SD/product-backlog-3).

#### 5.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3, el equipo concentró el trabajo de implementación principalmente en la evolución de la **Web Application** y en el desarrollo de la primera versión de los **Web Services de ParkShare**.

En el backend se desarrollaron servicios para autenticación y autorización, gestión de espacios y publicaciones, reservas, pagos, analítica para propietarios, almacenamiento de archivos, reportes de incidentes y alertas de emergencia. Asimismo, se incorporaron configuraciones para persistencia, seguridad y despliegue de la aplicación.

En la Web Application se integraron los servicios REST desarrollados con Spring Boot, reemplazando progresivamente la dependencia de la Fake API utilizada en etapas anteriores. También se implementaron funcionalidades relacionadas con reservas, historial del conductor, gestión de espacios, pagos, reportes de incidentes, alertas de emergencia y el dashboard del propietario.

Los principales repositorios involucrados durante este Sprint fueron:

- **Web Services:** `1ASI0729-7793-ParkShare/ParkShare-Platform`
- **Web Application:** `1ASI0729-7793-ParkShare/ParkShare-frontend`

A continuación se presentan commits representativos de los principales avances realizados durante el Sprint 3.

| Repository           | Branch    | Commit Id | Commit Message                                                                            | Commit Message Body                                                                         | Committed on |
| -------------------- | --------- | --------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------ |
| `ParkShare-Platform` | `develop` | `158193c` | `feat(iam): add sign-up, sign-in, users and roles endpoints`                              | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `cb9b260` | `feat(shared): add local file storage service and files endpoint`                         | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `e6e04c6` | `feat(booking): extend parking listing with features, photos and availability periods`    | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `0ff3dce` | `feat(booking): add owner filter and partial PATCH for parking listings`                  | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `e671a67` | `feat(incidents): accept multiple incident types and photo lists`                         | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `d011dd6` | `feat(emergency-alerts): update alert resources and controller contract`                  | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `735ab8f` | `feat(payments): add payouts, transfer and transactions endpoints`                        | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `bd8138e` | `feat(report-analytics): add owner dashboard endpoint`                                    | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `59d6f27` | `feat(seed): add demo data seeder with listings, reservations, ratings and profiles`      | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `develop` | `03b5e8b` | `chore(docker): add Dockerfile and .dockerignore for Render deployment`                   | —                                                                                           | 2026-11-14   |
| `ParkShare-Platform` | `main`    | `caa623e` | `Merge branch 'release/1.0.0' into main`                                                  | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `0b0dab6` | `feat(emergency-alerts): add domain model for emergency alerts`                           | —                                                                                           | 2026-11-12   |
| `ParkShare-frontend` | `develop` | `0734507` | `feat(incident-reporting): add presentation for incident reporting`                       | —                                                                                           | 2026-11-12   |
| `ParkShare-frontend` | `develop` | `d91f78f` | `config: point environments to the Spring Boot backend and add files and dashboard paths` | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `e70a867` | `feat(shared): add FileUploadService to upload photos to the backend`                     | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `21a7a6c` | `feat(incidents): upload incident photos before creating the report`                      | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `de32ea3` | `feat(parking-spaces): add HTTP repository backed by /parking-listings`                   | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `5754387` | `fix(payments): request payout transfer through POST /owner-payouts/{id}/transfer`        | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `804a704` | `feat(report-analytics): consume server-calculated owner dashboard`                       | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `99c68e3` | `feat(booking): add driver history view with summary and filters`                         | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `8dd0525` | `feat(booking): route /driver/history to the history view`                                | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `develop` | `c1b34fd` | `ci: add GitHub Pages deployment workflow`                                                | —                                                                                           | 2026-11-14   |
| `ParkShare-frontend` | `main`    | `7767e7a` | `Merge branch 'release/2.0.0' into main`                                                  | Merge de la versión `2.0.0` e integración de los cambios del Sprint 3 en la rama principal. | 2026-11-14   |
| `ParkShare-frontend` | `main`    | `1be384d` | `fix(env): point development environment to the deployed backend`                         | —                                                                                           | 2026-11-14   |

##### Web Services Development

El desarrollo del repositorio `ParkShare-Platform` permitió construir la primera versión completa del backend de ParkShare siguiendo una organización modular y basada en los bounded contexts definidos previamente.

Entre los principales avances se encuentran:

- implementación de registro, autenticación y generación de JWT;
- persistencia mediante Spring Data JPA;
- gestión de espacios de estacionamiento;
- publicación y actualización de parking listings;
- gestión de reservas;
- almacenamiento y recuperación de imágenes;
- gestión de pagos y transferencias para propietarios;
- calificaciones y reputación;
- reportes de incidentes;
- alertas de emergencia;
- cálculo de indicadores para el dashboard del propietario;
- incorporación de datos de demostración;
- configuración para despliegue mediante Docker y Render.

Al finalizar este incremento, la primera versión del backend fue consolidada mediante la integración de `release/1.0.0` en la rama `main`.

##### Web Application Development

En el repositorio `ParkShare-frontend` se desarrollaron e integraron las funcionalidades necesarias para consumir los Web Services implementados durante el Sprint.

Uno de los principales cambios fue la sustitución progresiva de las fuentes de datos simuladas por repositorios HTTP conectados con la API REST de ParkShare.

La configuración del frontend fue actualizada para utilizar como URL base:

```text id="d00hhk"
https://parkshare-platform.onrender.com/api/v1
```

Entre los principales avances se encuentran:

- integración del módulo de espacios con los Web Services;
- integración del dashboard del propietario con los cálculos realizados por el backend;
- integración del sistema de pagos y transferencias;
- carga de fotografías mediante el servicio de archivos;
- implementación de reportes de incidentes;
- implementación de alertas de emergencia;
- incorporación del historial de reservas del conductor;
- actualización de rutas y navegación;
- configuración de los environments para consumir el backend desplegado.

Finalmente, los cambios desarrollados durante el Sprint fueron consolidados mediante la rama `release/2.0.0` e integrados posteriormente en `main`.

Como resultado, el Sprint 3 permitió avanzar desde una Web Application respaldada principalmente por datos simulados hacia una solución integrada con una **API REST desplegada**, estableciendo comunicación entre el frontend Angular y los Web Services desarrollados con Spring Boot.

#### 5.2.3.5. Execution Evidence for Sprint Review

Durante el Sprint 3 se amplió la Web Application de ParkShare mediante la incorporación e integración de funcionalidades dirigidas tanto a conductores como a propietarios de espacios de estacionamiento.

En este incremento se logró integrar la aplicación Angular con los Web Services desarrollados mediante Spring Boot, permitiendo ejecutar operaciones relacionadas con el dashboard del propietario, administración de espacios de estacionamiento, historial de reservas, consulta de ingresos y reporte de incidentes.

Las siguientes evidencias corresponden a la ejecución de la versión desarrollada durante el Sprint 3.

##### Owner Dashboard

Para el segmento de propietarios se implementó un dashboard que centraliza los principales indicadores relacionados con la actividad de sus espacios de estacionamiento.

Esta vista permite consultar indicadores como ingresos mensuales, reservas pendientes, reservas en curso, porcentaje de ocupación, calificación promedio e ingresos correspondientes a la semana. También incluye información relacionada con la actividad reciente del propietario.

La información presentada es obtenida mediante los Web Services de ParkShare, principalmente a través del endpoint:

```text
GET /api/v1/owner-dashboard?ownerId={id}
```

La ruta correspondiente dentro de la Web Application es:

```text
/owner/dashboard
```

<div align="center">
  <img src="../assets/chapter-05/owner-dashboard.png" alt="ParkShare Owner Dashboard">
  <p>
    <i><b>Figura X.</b> Dashboard del propietario mostrando los principales indicadores relacionados con sus espacios de estacionamiento. Fuente: elaboración propia.</i>
  </p>
</div>

Esta funcionalidad permite que el propietario pueda obtener una visión general del desempeño de sus publicaciones desde una única interfaz.

##### Parking Space Management

La Web Application incorpora un módulo destinado a la administración de los espacios de estacionamiento pertenecientes al propietario.

La vista principal permite consultar los espacios registrados y acceder a diferentes operaciones relacionadas con su gestión, como publicación, edición, disponibilidad y configuración de precios.

La ruta utilizada para esta funcionalidad es:

```text
/owner/parking-spaces
```

<div align="center">
  <img src="../assets/chapter-05/owner-parking-spaces.png" alt="ParkShare Parking Space Management">
  <p>
    <i><b>Figura X.</b> Vista de administración de los espacios de estacionamiento registrados por el propietario. Fuente: elaboración propia.</i>
  </p>
</div>

La información mostrada en esta sección es recuperada desde los Web Services mediante los repositorios HTTP implementados en la Web Application.

##### Parking Space Publication

Como parte del módulo de administración de espacios, se implementó también el formulario para registrar y publicar nuevas cocheras dentro de ParkShare.

La ruta correspondiente es:

```text
/owner/parking-spaces/new
```

Desde esta interfaz el propietario puede ingresar información como:

- nombre del espacio;
- dirección;
- características disponibles;
- tarifa por hora;
- fotografías;
- día de disponibilidad;
- hora de inicio;
- hora de finalización.

<div align="center">
  <img src="../assets/chapter-05/owner-parking-spaces-new.png" alt="ParkShare Create Parking Space">
  <p>
    <i><b>Figura X.</b> Formulario utilizado por el propietario para registrar y publicar un nuevo espacio de estacionamiento. Fuente: elaboración propia.</i>
  </p>
</div>

Los datos ingresados pueden ser enviados posteriormente hacia los Web Services encargados de administrar los espacios y publicaciones disponibles dentro de ParkShare.

##### Driver Reservation History

Para el segmento de conductores se incorporó una vista destinada a consultar el historial de reservas realizadas mediante la plataforma.

La ruta correspondiente es:

```text
/driver/history
```

La interfaz presenta un resumen de la actividad del conductor, incluyendo información como reservas completadas, cantidad de horas utilizadas y monto acumulado gastado.

También se incorporaron filtros que permiten organizar las reservas según su estado.

<div align="center">
  <img src="../assets/chapter-05/driver-history.png" alt="ParkShare Driver Reservation History">
  <p>
    <i><b>Figura X.</b> Historial de reservas del conductor mostrando información resumida y filtros según el estado de las reservas. Fuente: elaboración propia.</i>
  </p>
</div>

Esta funcionalidad proporciona al conductor un registro centralizado de las reservas realizadas previamente mediante ParkShare.

##### Owner Earnings and Payouts

Durante el Sprint 3 también se integró la funcionalidad destinada a la visualización de ingresos del propietario.

La sección se encuentra disponible mediante la ruta:

```text
/owner/earnings/owner-payouts
```

Desde esta interfaz el propietario puede consultar su balance, revisar las transacciones asociadas a sus espacios de estacionamiento y solicitar la transferencia del saldo disponible.

<div align="center">
  <img src="../assets/chapter-05/owner-earnings-owner-payouts.png" alt="ParkShare Owner Earnings and Payouts">
  <p>
    <i><b>Figura X.</b> Vista de ingresos, balance y transacciones correspondientes al propietario. Fuente: elaboración propia.</i>
  </p>
</div>

La funcionalidad se encuentra integrada con los siguientes servicios:

```text
GET /api/v1/owner-payouts?ownerId={id}

GET /api/v1/payment-transactions?ownerId={id}

POST /api/v1/owner-payouts/{id}/transfer
```

De esta manera, la información financiera presentada en la interfaz es obtenida desde los Web Services de ParkShare.

##### Incident Reporting

Se incorporó también una funcionalidad para que los conductores puedan registrar incidentes relacionados con los espacios de estacionamiento utilizados.

La ruta correspondiente es:

```text
/driver/incidents
```

Desde esta interfaz el usuario puede registrar información relacionada con un incidente y consultar los reportes realizados previamente.

<div align="center">
  <img src="../assets/chapter-05/driver-incidents.png" alt="ParkShare Driver Incident Reporting">
  <p>
    <i><b>Figura X.</b> Vista destinada al registro y consulta de incidentes por parte del conductor. Fuente: elaboración propia.</i>
  </p>
</div>

La funcionalidad también contempla la posibilidad de asociar fotografías al reporte, las cuales pueden ser procesadas mediante el servicio de almacenamiento de archivos implementado en el backend.

##### Execution Summary

Las evidencias presentadas permiten comprobar la ejecución de las principales funcionalidades desarrolladas e integradas durante el Sprint 3.

Entre los principales resultados alcanzados se encuentran:

- visualización del dashboard e indicadores del propietario;
- administración de espacios de estacionamiento;
- registro y publicación de nuevas cocheras;
- consulta del historial de reservas del conductor;
- consulta de ingresos y transacciones del propietario;
- registro y seguimiento de incidentes;
- integración de la Web Application Angular con los Web Services de ParkShare.

El Sprint 3 permitió avanzar desde una aplicación respaldada principalmente por información simulada hacia una solución integrada, en la cual diferentes funcionalidades del frontend consumen los servicios REST proporcionados por `ParkShare-Platform`.

##### Video de ejecución

Como complemento a las evidencias presentadas, se incluye un video de ejecución en el que se muestran las principales funcionalidades desarrolladas durante el Sprint 3 y la navegación entre las diferentes secciones de la Web Application.

**URL del video:** `[]`

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 3 se implementó y documentó la primera versión de los **Web Services de ParkShare**, desarrollados con **Spring Boot 3.5.7 y Java 21**. La solución expone una API RESTful encargada de brindar soporte a las principales funcionalidades de la plataforma, incluyendo autenticación, perfiles, gestión de espacios de estacionamiento, reservas, pagos, reputación, notificaciones y analítica para propietarios.

Para la documentación de los servicios se utilizó **OpenAPI Specification mediante Springdoc OpenAPI**, permitiendo visualizar y probar los endpoints disponibles directamente desde Swagger UI. Cada operación documentada incluye el método HTTP utilizado, la ruta del recurso, parámetros de entrada, estructura de las solicitudes y posibles respuestas del servidor.

La documentación desplegada se encuentra disponible en:

[ParkShare Platform API - Swagger UI](https://parkshare-platform.onrender.com/swagger-ui/index.html)

Asimismo, el código fuente de los Web Services se encuentra disponible en:

[ParkShare Platform - GitHub Repository](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform)

La URL base utilizada por la Web Application para consumir los servicios es:

```text
https://parkshare-platform.onrender.com/api/v1
```

##### Documentación general de los Web Services

Swagger UI organiza los endpoints de ParkShare según los diferentes recursos y responsabilidades de la plataforma. Entre los servicios documentados se encuentran autenticación de usuarios, perfiles, espacios de estacionamiento, publicaciones, reservas, pagos, calificaciones, notificaciones, reportes de incidentes y analítica para propietarios.

<div align="center">
  <img src="../assets/chapter-05/swagger-api-overview.png" alt="ParkShare Platform API Swagger Overview">
  <p>
    <i><b>Figura X.</b> Vista general de la documentación de ParkShare Platform API mediante Swagger UI. Fuente: elaboración propia.</i>
  </p>
</div>

La API desplegada corresponde a la versión **1.0.0 de ParkShare Platform API** y utiliza OpenAPI 3.1 para describir las operaciones disponibles.

##### Principales endpoints implementados

A continuación se presentan los principales recursos expuestos por los Web Services durante el Sprint 3.

| Recurso                | Método   | Endpoint                                    | Descripción                                                     |
| ---------------------- | -------- | ------------------------------------------- | --------------------------------------------------------------- |
| Users                  | `POST`   | `/api/v1/users`                             | Registra un nuevo usuario.                                      |
| Users                  | `GET`    | `/api/v1/users`                             | Obtiene los usuarios registrados.                               |
| Users                  | `GET`    | `/api/v1/users/{userId}`                    | Obtiene un usuario por identificador.                           |
| Tokens                 | `POST`   | `/api/v1/tokens`                            | Autentica un usuario y genera un token JWT.                     |
| Roles                  | `GET`    | `/api/v1/roles`                             | Obtiene los roles disponibles.                                  |
| Profiles               | `POST`   | `/api/v1/profiles`                          | Registra un perfil de usuario.                                  |
| Profiles               | `GET`    | `/api/v1/profiles`                          | Obtiene los perfiles registrados.                               |
| Profiles               | `GET`    | `/api/v1/profiles/{id}`                     | Obtiene un perfil por identificador.                            |
| Profiles               | `PUT`    | `/api/v1/profiles/{id}`                     | Actualiza los datos de un perfil.                               |
| Verification Documents | `POST`   | `/api/v1/verification-documents`            | Registra un documento de verificación.                          |
| Verification Documents | `GET`    | `/api/v1/verification-documents`            | Obtiene los documentos registrados.                             |
| Parking Spaces         | `POST`   | `/api/v1/parking-spaces`                    | Registra un nuevo espacio de estacionamiento.                   |
| Parking Spaces         | `GET`    | `/api/v1/parking-spaces`                    | Obtiene los espacios registrados.                               |
| Parking Spaces         | `GET`    | `/api/v1/parking-spaces/{id}`               | Obtiene un espacio por identificador.                           |
| Parking Spaces         | `PUT`    | `/api/v1/parking-spaces/{id}`               | Actualiza un espacio de estacionamiento.                        |
| Parking Spaces         | `DELETE` | `/api/v1/parking-spaces/{id}`               | Elimina un espacio de estacionamiento.                          |
| Parking Listings       | `POST`   | `/api/v1/parking-listings`                  | Publica un espacio dentro del marketplace.                      |
| Parking Listings       | `GET`    | `/api/v1/parking-listings`                  | Obtiene las publicaciones disponibles.                          |
| Parking Listings       | `GET`    | `/api/v1/parking-listings/{id}`             | Obtiene los detalles de una publicación.                        |
| Parking Listings       | `PUT`    | `/api/v1/parking-listings/{id}`             | Actualiza una publicación.                                      |
| Parking Listings       | `PATCH`  | `/api/v1/parking-listings/{id}`             | Actualiza parcialmente una publicación.                         |
| Bookings               | `POST`   | `/api/v1/bookings`                          | Registra una nueva reserva.                                     |
| Bookings               | `GET`    | `/api/v1/bookings`                          | Obtiene las reservas existentes.                                |
| Bookings               | `GET`    | `/api/v1/bookings/{id}`                     | Obtiene una reserva específica.                                 |
| Bookings               | `PUT`    | `/api/v1/bookings/{id}`                     | Actualiza el estado de una reserva.                             |
| Payment Transactions   | `GET`    | `/api/v1/payment-transactions?ownerId={id}` | Consulta las transacciones de un propietario.                   |
| Owner Payouts          | `GET`    | `/api/v1/owner-payouts?ownerId={id}`        | Consulta el resumen de ingresos del propietario.                |
| Owner Payouts          | `POST`   | `/api/v1/owner-payouts/{id}/transfer`       | Solicita una transferencia del saldo disponible.                |
| Ratings                | `POST`   | `/api/v1/ratings`                           | Registra una calificación.                                      |
| Ratings                | `GET`    | `/api/v1/ratings`                           | Obtiene las calificaciones registradas.                         |
| User Reputations       | `GET`    | `/api/v1/user-reputations/{userId}`         | Obtiene la reputación de un usuario.                            |
| Notifications          | `POST`   | `/api/v1/notifications`                     | Registra una notificación.                                      |
| Notifications          | `GET`    | `/api/v1/notifications`                     | Obtiene las notificaciones existentes.                          |
| Owner Dashboard        | `GET`    | `/api/v1/owner-dashboard?ownerId={id}`      | Obtiene los indicadores del dashboard de un propietario.        |
| Incidents              | `POST`   | `/api/v1/incidents`                         | Registra un incidente.                                          |
| Incidents              | `GET`    | `/api/v1/incidents`                         | Obtiene los incidentes registrados.                             |
| Emergency Alerts       | `POST`   | `/api/v1/emergency-alerts`                  | Registra una alerta de emergencia.                              |
| Emergency Alerts       | `GET`    | `/api/v1/emergency-alerts`                  | Obtiene las alertas registradas.                                |
| Files                  | `POST`   | `/api/v1/files`                             | Permite cargar imágenes relacionadas con espacios o incidentes. |
| Files                  | `GET`    | `/api/v1/files/{fileName}`                  | Recupera una imagen almacenada.                                 |

##### Evidencia de creación de un espacio de estacionamiento

Para comprobar el funcionamiento de las operaciones de escritura se utilizó el endpoint:

```http
POST /api/v1/parking-spaces
```

Este servicio permite registrar un nuevo espacio perteneciente a un propietario. Durante la prueba se utilizó un recurso con información de dirección, nombre, tarifa por hora, características y periodos de disponibilidad.

Ejemplo del request utilizado:

```json
{
  "ownerId": 1,
  "address": "Av. Javier Prado 1234",
  "name": "Cochera Javier Prado",
  "hourlyRate": 8.5,
  "features": "Techada, portón automático",
  "availabilityPeriods": [
    {
      "dayOfWeek": "MONDAY",
      "startTime": "09:00",
      "endTime": "18:00"
    }
  ]
}
```

La solicitud fue procesada satisfactoriamente por el servidor, obteniendo el código:

```text
201 Created
```

junto con la representación del espacio registrado.

<div align="center">
  <img src="../assets/chapter-05/swagger-parking-spaces-post.png" alt="POST Parking Space Swagger Evidence">
  <p>
    <i><b>Figura X.</b> Ejecución del endpoint POST /api/v1/parking-spaces mediante Swagger UI, registrando un nuevo espacio de estacionamiento y obteniendo una respuesta HTTP 201. Fuente: elaboración propia.</i>
  </p>
</div>

Esta evidencia permite comprobar que los Web Services desplegados son capaces de recibir información desde un cliente, validar los datos proporcionados y persistir correctamente un nuevo recurso.

##### Evidencia de consulta de espacios de estacionamiento

Posteriormente se realizó una operación de lectura con el objetivo de verificar que el recurso previamente registrado pudiera ser recuperado desde el backend.

Para ello se utilizó:

```http
GET /api/v1/parking-spaces
```

mediante la URL:

```text
https://parkshare-platform.onrender.com/api/v1/parking-spaces
```

El servidor respondió satisfactoriamente mediante:

```text
200 OK
```

retornando una colección JSON que contiene el espacio registrado anteriormente.

<div align="center">
  <img src="../assets/chapter-05/swagger-parking-spaces-get.png" alt="GET Parking Spaces Swagger Evidence">
  <p>
    <i><b>Figura X.</b> Ejecución del endpoint GET /api/v1/parking-spaces mediante Swagger UI, obteniendo una respuesta HTTP 200 con el espacio de estacionamiento previamente registrado. Fuente: elaboración propia.</i>
  </p>
</div>

La respuesta contiene información como:

```json
{
  "id": 1,
  "ownerId": 1,
  "address": "Av. Javier Prado 1234",
  "name": "Cochera Javier Prado",
  "hourlyRate": 8.5,
  "features": "Techada, portón automático",
  "publicationStatus": "paused",
  "availabilityPeriods": [
    {
      "dayOfWeek": "MONDAY",
      "startTime": "09:00",
      "endTime": "18:00"
    }
  ]
}
```

La ejecución consecutiva de las operaciones `POST` y `GET` permite evidenciar el funcionamiento del ciclo de creación y recuperación de los espacios administrados por ParkShare.

##### Evidencia del servicio de Report & Analytics

Durante el Sprint 3 también se implementó un servicio destinado a proporcionar los indicadores utilizados en el dashboard de los propietarios.

La consulta se realiza mediante:

```http
GET /api/v1/owner-dashboard?ownerId={id}
```

El parámetro `ownerId` corresponde al identificador del propietario cuyos indicadores se desean consultar.

Durante la prueba se utilizó:

```text
ownerId = 1
```

generándose la solicitud:

```text
https://parkshare-platform.onrender.com/api/v1/owner-dashboard?ownerId=1
```

El servidor respondió satisfactoriamente con:

```text
200 OK
```

La respuesta contiene indicadores calculados por el backend relacionados con la actividad del propietario, entre ellos:

- ingresos mensuales;
- variación de ingresos;
- reservas pendientes;
- reservas en curso;
- cantidad de publicaciones;
- porcentaje de ocupación;
- calificación promedio;
- ingresos correspondientes a la semana;
- actividad reciente.

<div align="center">
  <img src="../assets/chapter-05/swagger-owner-dashboard.png" alt="Owner Dashboard Swagger Evidence">
  <p>
    <i><b>Figura X.</b> Ejecución del endpoint GET /api/v1/owner-dashboard mediante Swagger UI para consultar los indicadores correspondientes al propietario con identificador 1, obteniendo una respuesta HTTP 200. Fuente: elaboración propia.</i>
  </p>
</div>

Esta operación permite que los indicadores requeridos por la interfaz del propietario sean calculados por los Web Services y posteriormente consumidos por la Web Application de ParkShare.

##### Evidencias de implementación

El código correspondiente a los Web Services se encuentra centralizado en el repositorio **ParkShare-Platform**. Entre los commits relacionados con la implementación y preparación de esta primera versión se encuentran:

| Commit ID | Commit Message                                                                       | Descripción                                                                                             |
| --------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `bd8138e` | `feat(report-analytics): add owner dashboard endpoint`                               | Implementación del servicio que proporciona los indicadores utilizados en el dashboard del propietario. |
| `59d6f27` | `feat(seed): add demo data seeder with listings, reservations, ratings and profiles` | Incorporación de datos de demostración correspondientes a los principales recursos de la plataforma.    |
| `03b5e8b` | `chore(docker): add Dockerfile and .dockerignore for Render deployment`              | Incorporación de la configuración necesaria para desplegar los Web Services mediante Render.            |
| `caa623e` | `Merge branch 'release/1.0.0' into main`                                             | Integración de la primera versión estable de ParkShare Platform en la rama principal.                   |

Como resultado del Sprint 3, ParkShare cuenta con una primera versión funcional y desplegada de sus Web Services, documentada mediante OpenAPI/Swagger y accesible desde la Web Application para soportar las principales operaciones de la plataforma.

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 3 se realizaron las actividades necesarias para desplegar e integrar los principales productos digitales de ParkShare: **Landing Page, Web Application y RESTful Web Services**.

Uno de los principales avances de este Sprint fue la publicación de la primera versión de los Web Services desarrollados con Spring Boot, así como la configuración de la Web Application Angular para consumir dichos servicios desde un entorno de producción. Adicionalmente, se configuró un proceso automatizado de construcción y despliegue del frontend utilizando GitHub Actions y GitHub Pages.

La configuración de deployment utilizada durante el Sprint se resume a continuación:

| Producto        | Tecnología             | Plataforma de Deployment       | Estado     |
| --------------- | ---------------------- | ------------------------------ | ---------- |
| Landing Page    | HTML, CSS y JavaScript | GitHub Pages                   | Desplegado |
| Web Application | Angular                | GitHub Pages + GitHub Actions  | Desplegado |
| Web Services    | Spring Boot / Java 21  | Render                         | Desplegado |
| Persistencia    | PostgreSQL             | Integrada con los Web Services | Operativa  |

##### Landing Page Deployment

El Landing Page de ParkShare se encuentra desplegado mediante **GitHub Pages**, permitiendo el acceso público a la propuesta de valor y principales características de la solución.

Repositorio:

[landing-page-ParkShare](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare)

Aplicación desplegada:

[ParkShare Landing Page](https://1asi0729-7793-parkshare.github.io/landing-page-ParkShare/)

El flujo general de publicación puede representarse de la siguiente manera:

```text
Landing Page Repository
        ↓
      GitHub
        ↓
   GitHub Pages
        ↓
 Public Landing Page
```

<div align="center">
  <img src="../assets/chapter-05/deployment-landing-page.png" alt="ParkShare Landing Page Deployment">
  <p>
    <i><b>Figura X.</b> Landing Page de ParkShare ejecutándose desde su deployment público mediante GitHub Pages. Fuente: elaboración propia.</i>
  </p>
</div>

La evidencia permite comprobar que el Landing Page puede ser accedido públicamente mediante HTTPS desde el dominio proporcionado por GitHub Pages.

##### Web Services Deployment

Durante el Sprint 3 se desplegó la primera versión de los **RESTful Web Services de ParkShare**, desarrollados utilizando **Spring Boot 3.5.7 y Java 21**.

El código fuente se encuentra disponible en:

[ParkShare-Platform](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform)

Para facilitar el proceso de deployment se incorporó un `Dockerfile` utilizando una estrategia de construcción en múltiples etapas.

En la primera etapa se utiliza Maven para compilar la aplicación:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

COPY pom.xml .
RUN mvn -B -q dependency:go-offline

COPY src ./src
RUN mvn -B -q clean package -DskipTests
```

Posteriormente, el archivo JAR generado es ejecutado mediante una imagen con Java 21:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

ENV JAVA_TOOL_OPTIONS="-Xmx400m"

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Esta configuración fue incorporada mediante el commit:

```text
03b5e8b
chore(docker): add Dockerfile and .dockerignore for Render deployment
```

La configuración de producción permite utilizar PostgreSQL mediante variables de entorno:

```properties
spring.datasource.url=jdbc:postgresql://${DATABASE_URL}:${DATABASE_PORT:5432}/${DATABASE_NAME}?sslmode=require
spring.datasource.username=${DATABASE_USER}
spring.datasource.password=${DATABASE_PASSWORD}
```

De esta forma, información sensible como credenciales de base de datos o secretos JWT no necesita almacenarse directamente dentro del código fuente.

El flujo de deployment del backend puede representarse de la siguiente manera:

```text
ParkShare-Platform
       ↓
GitHub Repository
       ↓
   Dockerfile
       ↓
   Maven Build
       ↓
Spring Boot JAR
       ↓
     Render
       ↓
   PostgreSQL
```

Los Web Services se encuentran desplegados mediante Render en:

```text
https://parkshare-platform.onrender.com
```

La URL base utilizada para los servicios REST es:

```text
https://parkshare-platform.onrender.com/api/v1
```

Asimismo, la documentación OpenAPI desplegada puede consultarse mediante:

[ParkShare Platform API - Swagger UI](https://parkshare-platform.onrender.com/swagger-ui/index.html)

<div align="center">
  <img src="../assets/chapter-05/swagger-api-overview.png" alt="ParkShare Platform API Deployment">
  <p>
    <i><b>Figura X.</b> ParkShare Platform API desplegada mediante Render y accesible públicamente a través de Swagger UI. Fuente: elaboración propia.</i>
  </p>
</div>

Esta evidencia permite comprobar que los Web Services desplegados pueden ser accedidos desde Internet y utilizados por la Web Application mediante solicitudes HTTP sobre HTTPS.

##### Web Application Deployment

La Web Application de ParkShare fue desarrollada utilizando **Angular** y se encuentra desplegada mediante **GitHub Pages**.

Repositorio:

[ParkShare-frontend](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend)

Aplicación desplegada:

[ParkShare Web Application](https://1asi0729-7793-parkshare.github.io/ParkShare-frontend/)

Durante el Sprint 3 se incorporó un workflow de **GitHub Actions** encargado de automatizar la construcción y publicación de la aplicación.

El workflow se encuentra definido en:

```text
.github/workflows/deploy.yml
```

y se ejecuta al producirse cambios sobre la rama `main`.

El proceso configurado puede representarse como:

```text
Push / Merge a main
        ↓
   GitHub Actions
        ↓
      npm ci
        ↓
 Angular Production Build
        ↓
GitHub Pages Artifact
        ↓
 actions/deploy-pages
        ↓
   GitHub Pages
```

Para generar el build de producción se utiliza:

```bash
npx ng build --configuration production --base-href /ParkShare-frontend/
```

Adicionalmente, debido al uso del sistema de routing de Angular, se genera un archivo `404.html` a partir del archivo principal:

```bash
cp dist/parkshare/browser/index.html dist/parkshare/browser/404.html
```

Posteriormente, el resultado generado es publicado utilizando:

```text
actions/deploy-pages@v4
```

Durante el Sprint se verificó la ejecución satisfactoria del proceso de deployment mediante GitHub Actions, obteniéndose correctamente el despliegue de la aplicación en el environment `github-pages`.

<div align="center">
  <img src="../assets/chapter-05/deployment-github-pages.png" alt="ParkShare GitHub Pages Deployment">
  <p>
    <i><b>Figura X.</b> Evidencia del deployment satisfactorio de ParkShare Web Application en el environment github-pages mediante GitHub Actions. Fuente: elaboración propia.</i>
  </p>
</div>

La aplicación resultante puede ser accedida públicamente mediante GitHub Pages.

<div align="center">
  <img src="../assets/chapter-05/deployment-web-application.png" alt="ParkShare Web Application Deployment">
  <p>
    <i><b>Figura X.</b> Web Application de ParkShare ejecutándose desde su deployment público en GitHub Pages. Fuente: elaboración propia.</i>
  </p>
</div>

La evidencia muestra además una de las funcionalidades disponibles para el segmento de conductores, correspondiente a la búsqueda de espacios de estacionamiento.

##### Integración entre Web Application y Web Services

Como parte del Sprint 3 se modificó la configuración del frontend para consumir directamente los Web Services desplegados mediante Render.

La URL configurada en los environments de Angular corresponde a:

```typescript
platformProviderApiBaseUrl: "https://parkshare-platform.onrender.com/api/v1";
```

A partir de esta URL, la Web Application puede consumir servicios relacionados con perfiles, reservas, publicaciones de estacionamientos, pagos, reputación, incidentes, archivos y analítica.

La arquitectura desplegada puede representarse de la siguiente manera:

```text
                         ParkShare
                            │
              ┌─────────────┴─────────────┐
              │                           │
       Landing Page                Web Application
       GitHub Pages                GitHub Pages
                                          │
                                          │ HTTPS
                                          ▼
                               ParkShare Platform API
                                        Render
                                          │
                                          ▼
                                      PostgreSQL
```

De esta manera, el frontend actúa como cliente de los servicios REST proporcionados por `ParkShare-Platform`, mientras que el backend concentra la lógica de negocio, persistencia y procesamiento de información.

##### Deployment Summary

Como resultado del Sprint 3, ParkShare dispone de una arquitectura desplegada e integrada que permite acceder públicamente a sus principales productos digitales.

Se logró mantener disponible el Landing Page mediante GitHub Pages, desplegar la Web Application Angular mediante un proceso automatizado de GitHub Actions, desplegar la primera versión de los Web Services mediante Render e integrar el frontend con dichos servicios.

Asimismo, se incorporó PostgreSQL para la persistencia de información y se utilizaron variables de entorno para la configuración de parámetros y credenciales sensibles.

Con estas actividades se obtuvo una primera versión integrada y desplegada de ParkShare, permitiendo utilizar la Web Application desde Internet y consumir los servicios REST proporcionados por el backend.

#### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3, el trabajo colaborativo del equipo se organizó mediante el flujo de ramas basado en GitFlow y convenciones de Conventional Commits en los repositorios oficiales `ParkShare-Platform` (backend) y `ParkShare-frontend` (aplicación web), coordinando los avances a través de reuniones sincrónicas en Discord y tableros ágiles en Trello

La división por bounded contexts permitió desarrollar en paralelo los servicios RESTful y su respectiva integración en el frontend sin generar conflictos críticos durante la consolidación en `develop`. A continuación, se presentan las métricas de contribuciones registradas en GitHub durante este periodo:

Frotend:

![Evidencia de participacion Sprint 3](../assets/chapter-05/Frotend-Sprint3.png)

Backend:

![Evidencia de participacion Sprint 3](../assets/chapter-05/Backend-Sprint3.png)

### 5.2.4. Sprint 4

Durante el Sprint 4, el equipo orientó sus esfuerzos hacia la consolidación de la versión final de ParkShare, fortaleciendo la integración entre los Web Services y la Web Application, completando funcionalidades relacionadas con la autenticación y gestión de usuarios y preparando las evidencias correspondientes al cierre del proyecto.

Uno de los principales avances de este incremento corresponde a la implementación del flujo de registro e inicio de sesión en la Web Application, la vinculación de cuentas con perfiles de usuario, la gestión de sesiones mediante tokens JWT y la protección de rutas según los roles asignados.

Asimismo, se incorporaron mejoras destinadas a reemplazar los identificadores de demostración utilizados en incrementos anteriores por información asociada a la cuenta autenticada, permitiendo avanzar hacia una experiencia personalizada para conductores y propietarios.

Como parte de la preparación de la entrega final, también se contempla la revisión de los artefactos previamente presentados, la incorporación de mejoras derivadas de la retroalimentación recibida y la documentación de los resultados del ciclo de vida del proyecto.

#### 5.2.4.1. Sprint Planning 4

El Sprint 4 se orienta hacia la consolidación funcional de ParkShare y la preparación de la versión final del producto. Su alcance considera el fortalecimiento de las funcionalidades relacionadas con Identity & Access, la integración de perfiles de usuario y la validación de los principales procesos de negocio implementados durante los incrementos anteriores.

| Campo                                                       | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                                                | Sprint 4                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Sprint Planning Background**                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Date                                                        | 01/12/2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Time                                                        | 19:00 PM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Location                                                    | Reunión virtual (Discord)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Prepared By                                                 | Yanac Flores, Gabriel Stefano                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Attendees (to planning meeting)                             | Palomino Vilcañaupa, Daril Johan - Tello Palacios, Fabrizio Rafael - Checa Burga, Oscar Diego - Yanac Flores, Gabriel Stefano - Urviola Condori, Mateo Sebastian                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sprint 4 – Review Summary**                               | Durante el Sprint 4 se implementó la primera versión de los Web Services de ParkShare utilizando Spring Boot y se realizó su integración con la Web Application desarrollada en Angular. Se incorporaron funcionalidades relacionadas con la gestión de espacios de estacionamiento, reservas, ingresos, indicadores del propietario, incidentes y alertas de emergencia. Asimismo, se documentaron los servicios REST mediante Swagger/OpenAPI y se establecieron los mecanismos de despliegue del producto.                                                                                                                                                                                                         |
| **Sprint 4 – Retrospective Summary**                        | A partir de los resultados del Sprint anterior y de las observaciones recibidas durante la evaluación AV2, se identificaron oportunidades de mejora relacionadas con la trazabilidad entre requerimientos y evidencias, la validación de los criterios de aceptación, la documentación de DDD táctico y el fortalecimiento de la integración entre los componentes del producto.                                                                                                                                                                                                                                                                                                                                      |
| **Sprint Goal & User Stories**                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Sprint 4 Goal**                                           | Nuestro objetivo es consolidar la versión final de ParkShare mediante el fortalecimiento del sistema de autenticación y gestión de usuarios, la vinculación de cuentas con sus respectivos perfiles y la integración de las funcionalidades del producto con la información del usuario autenticado. Consideramos que estas mejoras permitirán proporcionar una experiencia diferenciada para conductores y propietarios, manteniendo una comunicación consistente entre la Web Application y los Web Services. Confirmaremos el cumplimiento del objetivo mediante pruebas de registro, inicio y cierre de sesión, protección de rutas, recuperación de perfiles y ejecución de los principales flujos del producto. |
| **User Stories incluidas en el Sprint (alcance propuesto)** | **US01:** Registro de usuario (5 pts); **US02:** Inicio de sesión (3 pts); **US03:** Verificación de identidad (8 pts); **US05:** Servicio API de usuarios e identidad (8 pts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Sprint 4 Velocity**                                       | Pendiente de determinar según las historias aceptadas al cierre del Sprint.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Sum of Story Points**                                     | 24 Story Points (alcance propuesto).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

Como parte del alcance transversal del Sprint 4, se considera la validación de los principales flujos de negocio, la revisión de las evidencias de implementación, la actualización de la documentación técnica y la preparación de los entregables correspondientes a la Release Review.

#### 5.2.4.2. Aspect Leaders and Collaborators

Durante el Sprint 4, los frentes de trabajo se orientaron hacia la consolidación de la versión final de ParkShare, considerando el fortalecimiento de las funcionalidades de autenticación y gestión de perfiles, la integración de los componentes de software, la validación del producto y la actualización de los artefactos del informe.

La distribución de responsabilidades considera tanto las actividades de implementación como las actividades de documentación, revisión y preparación de los entregables correspondientes a la Release Review.

A continuación, se presenta la distribución propuesta de roles para los diferentes frentes de trabajo del Sprint 4.

- **L:** Líder.
- **C:** Colaborador.
- **A:** Apoyo.
- **X:** Sin participación directa.
- **P:** Participación pendiente de confirmar.

| Team Member (Last Name, First Name)  | GitHub Username | IAM & Profile | Frontend Integration | Requirements & Architecture | Validation & Deployment | Final Documentation |
| ------------------------------------ | --------------- | :-----------: | :------------------: | :-------------------------: | :---------------------: | :-----------------: |
| **Palomino Vilcañaupa, Daril Johan** | `Daroh19`       |      [X]      |         [A]          |             [C]             |           [P]           |         [L]         |
| **Urviola Condori, Mateo Sebastian** | `BeyaminUv`     |      [P]      |         [A]          |             [A]             |           [X]           |         [P]         |
| **Checa Burga, Oscar Diego**         | `OscarCheca`    |      [C]      |         [P]          |             [A]             |           [P]           |         [P]         |
| **Tello Palacios, Fabrizio Rafael**  | `F4bris`        |      [L]      |         [L]          |             [A]             |           [A]           |         [P]         |
| **Yanac Flores, Gabriel Stefano**    | `u20241d945`    |      [P]      |         [C]          |             [C]             |           [P]           |         [C]         |

La distribución presentada toma como referencia las contribuciones identificadas en los repositorios oficiales del proyecto y deberá consolidarse considerando las responsabilidades acordadas por el equipo y las actividades realizadas durante el cierre del Sprint.

Los frentes de trabajo comprenden las siguientes responsabilidades:

- **IAM & Profile:** implementación y fortalecimiento del registro de usuarios, autenticación, gestión de roles, vinculación de cuentas con perfiles y documentos de identidad.

- **Frontend Integration:** integración de los servicios de autenticación con la Web Application, gestión de sesiones, protección de rutas y utilización de información asociada al usuario autenticado.

- **Requirements & Architecture:** actualización de las historias de usuario, matrices de trazabilidad, criterios de aceptación, documentación de DDD táctico y descripción de los Bounded Contexts.

- **Validation & Deployment:** comprobación de los principales flujos funcionales, pruebas de integración entre frontend y backend, validación de servicios REST y revisión de los entornos de despliegue.

- **Final Documentation:** consolidación de los capítulos del informe, actualización del registro de versiones, Student Outcome, evidencias de colaboración, conclusiones y demás artefactos correspondientes a la entrega final.

#### 5.2.4.3. Sprint Backlog 4

Durante el Sprint 4, el equipo orientó sus actividades hacia la consolidación de la versión final de ParkShare, priorizando el fortalecimiento del sistema de autenticación, la vinculación de cuentas con perfiles de usuario, la integración de los servicios REST con la Web Application y la preparación de las evidencias correspondientes al cierre del proyecto.

El Sprint Backlog comprende tareas de implementación, integración, validación, documentación y preparación de los entregables finales. Las tareas técnicas se relacionan con las User Stories definidas en el Product Backlog y con las actividades transversales necesarias para la Release Review.

El seguimiento de las actividades del Sprint 4 se realiza mediante Trello, utilizando un tablero organizado en las columnas To-Do, In Progress, To Review y Done. Esta organización permite visualizar el estado de las tareas, facilitar la coordinación entre los integrantes del equipo y realizar el seguimiento de los avances correspondientes a la entrega final.

<div align="center">

![Sprint Backlog 4 - Trello](../assets/chapter-05/sprint-4-backlog.png)

_Tablero de seguimiento de las actividades correspondientes al Sprint 4. Fuente: elaboración propia._

</div>

**URL del tablero:** [ParkShare – Sprint Backlog 4](https://trello.com/b/bySQh4bX/parkshare-sprint-backlog-4)

A continuación, se presentan las tareas técnicas y transversales correspondientes al Sprint 4, considerando los avances registrados en los repositorios del proyecto y las actividades necesarias para la entrega final.

**Sprint #: Sprint 4**

| Story ID    | Story Title                                                      | Task ID | Task Title                     | Task Description                                                                                                                                         | Estimation (Hours) | Assigned To            | Status      |
| ----------- | ---------------------------------------------------------------- | ------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ---------------------- | ----------- |
| US02, US05  | Inicio de sesión / Servicio API de usuarios e identidad          | TSK401  | Vinculación de cuentas         | Vincular las cuentas de usuario con sus respectivos perfiles e incluir los roles y el identificador del perfil en la respuesta de autenticación.         | Pendiente          | F4bris                 | To Review   |
| US01, US05  | Registro de usuario / Servicio API de usuarios e identidad       | TSK402  | Creación de perfiles           | Implementar la creación automática de perfiles durante el registro y configurar cuentas administrativas y de demostración.                               | Pendiente          | F4bris                 | To Review   |
| US03, US05  | Verificación de identidad / Servicio API de usuarios e identidad | TSK403  | Documentos de identidad        | Incorporar la creación de documentos de identidad asociados a cuentas nuevas y existentes.                                                               | Pendiente          | F4bris                 | To Review   |
| US01, US02  | Registro de usuario / Inicio de sesión                           | TSK404  | Interfaces de autenticación    | Implementar las interfaces de registro e inicio de sesión en la Web Application.                                                                         | Pendiente          | F4bris                 | To Review   |
| US02, US05  | Inicio de sesión / Servicio API de usuarios e identidad          | TSK405  | Sesiones y protección de rutas | Implementar la gestión de sesiones, interceptor HTTP y mecanismos de protección de rutas según los roles del usuario.                                    | Pendiente          | F4bris                 | To Review   |
| US02, US05  | Inicio de sesión / Servicio API de usuarios e identidad          | TSK406  | Cuenta y cierre de sesión      | Integrar la visualización de la cuenta autenticada, el cierre de sesión y la restricción del selector de roles.                                          | Pendiente          | F4bris                 | To Review   |
| US05        | Servicio API de usuarios e identidad                             | TSK407  | Identificadores de usuario     | Sustituir los identificadores fijos de demostración por los identificadores correspondientes al perfil autenticado en los módulos de la Web Application. | Pendiente          | F4bris                 | To Review   |
| Transversal | Requirements & Architecture                                      | TSK408  | Corrección de artefactos       | Actualizar los artefactos de requerimientos, matrices de trazabilidad, documentación de DDD táctico y Bounded Contexts.                                  | Pendiente          | u20241d945             | In Progress |
| Transversal | Final Documentation                                              | TSK409  | Documentación final            | Actualizar el Registro de Versiones, Project Report Collaboration Insights, Student Outcome y documentación del Sprint 4.                                | Pendiente          | Daroh19, u20241d945    | In Progress |
| Transversal | Product Validation                                               | TSK410  | Pruebas funcionales            | Ejecutar pruebas funcionales, pruebas de servicios REST y pruebas de integración de los principales flujos de ParkShare.                                 | Pendiente          | Pendiente de confirmar | To-Do       |
| Transversal | Software Deployment                                              | TSK411  | Verificación del despliegue    | Verificar el funcionamiento de la Landing Page, Web Application y Web Services correspondientes a la versión final desplegada.                           | Pendiente          | Pendiente de confirmar | To-Do       |
| Transversal | Release Review                                                   | TSK412  | Entregables TB2                | Consolidar el informe final, conclusiones, bibliografía, anexos, presentación y materiales audiovisuales de la Release Review.                           | Pendiente          | Equipo                 | In Progress |

Los identificadores y estados de las tareas corresponden a los registrados en el tablero de seguimiento del Sprint 4. Las estimaciones en horas y las asignaciones pendientes deberán consolidarse con los integrantes responsables.

##### Sprint 4 Traceability Matrix

Con la finalidad de fortalecer la trazabilidad entre los requerimientos funcionales, las tareas de desarrollo y las evidencias de aceptación, se presenta una matriz que relaciona las User Stories del Product Backlog con las actividades del Sprint 4 y los commits representativos de su implementación.

Esta matriz complementa el seguimiento de las tareas realizado mediante Trello y facilita la identificación de las evidencias necesarias para verificar el cumplimiento de los criterios de aceptación.

Se utilizan las siguientes abreviaturas para identificar los repositorios:

- **BE:** ParkShare-Platform.
- **FE:** ParkShare-frontend.
- **DOC:** ParkShare-Project-Report.

| Task ID | User Stories | Story Points por US | Commit de referencia                                                                                                                                                                                                                                                                                                                                                                                           | Criterio de aceptación o verificación                                                                           | Estado de aceptación         |
| ------- | ------------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| TSK401  | US02, US05   | 3, 8                | [BE: 93f538a](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/93f538a)                                                                                                                                                                                                                                                                                                                    | La respuesta de autenticación proporciona los roles y el identificador del perfil asociado a la cuenta.         | Pendiente de acreditar       |
| TSK402  | US01, US05   | 5, 8                | [BE: 99dcdfd](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/99dcdfd)                                                                                                                                                                                                                                                                                                                    | El registro de una cuenta válida permite crear y vincular su perfil correspondiente.                            | Pendiente de acreditar       |
| TSK403  | US03, US05   | 8, 8                | [BE: 089bb71](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/089bb71)                                                                                                                                                                                                                                                                                                                    | Los documentos de identidad requeridos se encuentran asociados al perfil del usuario.                           | Pendiente de acreditar       |
| TSK404  | US01, US02   | 5, 3                | [FE: 9d6694e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/9d6694e)                                                                                                                                                                                                                                                                                                                    | El usuario puede registrarse e iniciar sesión mediante las interfaces de autenticación.                         | Pendiente de acreditar       |
| TSK405  | US02, US05   | 3, 8                | [FE: 9d6694e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/9d6694e)                                                                                                                                                                                                                                                                                                                    | La aplicación restringe la navegación hacia rutas protegidas según la sesión y los roles del usuario.           | Pendiente de acreditar       |
| TSK406  | US02, US05   | 3, 8                | [FE: 71d72da](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/71d72da)                                                                                                                                                                                                                                                                                                                    | La aplicación muestra la cuenta autenticada y permite finalizar la sesión correctamente.                        | Pendiente de acreditar       |
| TSK407  | US05         | 8                   | [FE: 86ca805](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/86ca805)                                                                                                                                                                                                                                                                                                                    | Los módulos utilizan el identificador del perfil autenticado en lugar de identificadores fijos de demostración. | Pendiente de acreditar       |
| TSK408  | Transversal  | No aplica           | [DOC: e5cfa77](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/e5cfa77), [DOC: da58156](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/da58156)                                                                                                                                                                                                         | Los artefactos presentan una mayor trazabilidad entre requerimientos, arquitectura e implementación.            | Evidencia documental parcial |
| TSK409  | Transversal  | No aplica           | [DOC: 0098aa9](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/0098aa9), [DOC: f5d2304](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/f5d2304), [DOC: c60a96e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/c60a96e), [DOC: 49a78ff](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/49a78ff) | Las secciones correspondientes a la TB2 se encuentran actualizadas.                                             | Evidencia documental parcial |
| TSK410  | Transversal  | No aplica           | Pendiente de incorporar                                                                                                                                                                                                                                                                                                                                                                                        | Los principales flujos de negocio cuentan con evidencias de ejecución y resultados verificables.                | Pendiente de acreditar       |
| TSK411  | Transversal  | No aplica           | Pendiente de incorporar                                                                                                                                                                                                                                                                                                                                                                                        | Los productos desplegados se encuentran accesibles y permiten ejecutar los flujos funcionales correspondientes. | Pendiente de acreditar       |
| TSK412  | Transversal  | No aplica           | Pendiente de incorporar                                                                                                                                                                                                                                                                                                                                                                                        | Los entregables finales cumplen las instrucciones y convenciones establecidas en el Final Project Statement.    | Pendiente de acreditar       |

La existencia de commits asociados a una tarea permite identificar evidencias de su implementación, pero no implica necesariamente el cumplimiento de todos los criterios de aceptación de las historias relacionadas. Los resultados de las pruebas se documentarán en las secciones de Execution Evidence for Sprint Review y Services Documentation Evidence for Sprint Review.

Asimismo, la creación de documentos de identidad constituye una contribución a la US03, sin representar por sí sola la finalización del proceso completo de verificación de identidad.

##### Task Status Distribution

Para el seguimiento de las actividades del Sprint 4 se utilizan los siguientes estados:

- **To-Do:** tareas pendientes de iniciar.
- **In Progress:** tareas que se encuentran en desarrollo o actualización.
- **To Review:** tareas cuya implementación requiere revisión y validación.
- **Done:** tareas que han completado las actividades y verificaciones correspondientes a su alcance.

La distribución de tareas registrada en el tablero de Trello al momento de elaborar esta sección es la siguiente:

| Estado      | Cantidad de tareas |  Porcentaje |
| ----------- | -----------------: | ----------: |
| To-Do       |                  2 |      16.67% |
| In Progress |                  3 |      25.00% |
| To Review   |                  7 |      58.33% |
| Done        |                  0 |       0.00% |
| **Total**   |             **12** | **100.00%** |

Las tareas correspondientes a las funcionalidades de autenticación, vinculación de perfiles y gestión de sesiones se encuentran en estado To Review, debido a que cuentan con evidencias de implementación en los repositorios, pero requieren completar la verificación de sus resultados.

##### Sprint Backlog Summary

| Indicador                                          | Cantidad |
| -------------------------------------------------- | -------: |
| User Stories relacionadas con el alcance propuesto |        4 |
| Story Points asociados a historias únicas          |       24 |
| Tareas técnicas y transversales identificadas      |       12 |
| Tareas con implementación de software identificada |        7 |
| Tareas de documentación, validación y cierre       |        5 |

Las estimaciones en Story Points corresponden a los valores establecidos en el Product Backlog del Capítulo III. Estos valores se contabilizan por historia de usuario única, evitando duplicar las estimaciones cuando una misma historia se encuentra relacionada con diferentes tareas técnicas.

Las historias retomadas de incrementos anteriores no deben contabilizarse como nuevas historias completadas sin verificar sus respectivos criterios de aceptación.

La velocidad final del Sprint se determinará considerando las historias efectivamente aceptadas durante el cierre del proyecto.

##### Reference Repositories

- [ParkShare-Platform – Web Services](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform).
- [ParkShare-frontend – Web Application](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend).
- [ParkShare-Project-Report – Project Documentation](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report).
- [ParkShare – Sprint Backlog 4](https://trello.com/b/bySQh4bX/parkshare-sprint-backlog-4).

#### 5.2.4.4. Development Evidence for Sprint Review

Durante el Sprint 4, el equipo concentró sus esfuerzos de desarrollo en la consolidación de la versión final de ParkShare, priorizando la implementación e integración de las funcionalidades de autenticación, gestión de usuarios, vinculación de cuentas con perfiles y personalización de la experiencia de conductores y propietarios.

A diferencia del Sprint 3, cuyo objetivo principal fue implementar los Web Services y establecer la comunicación con la Web Application, este último incremento se orientó hacia el fortalecimiento del sistema de Identity & Access Management y la utilización de información asociada a las cuentas autenticadas.

Los principales repositorios involucrados durante este Sprint fueron:

- **Web Services:** [ParkShare-Platform](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform).
- **Web Application:** [ParkShare-frontend](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend).

A continuación, se presentan los commits correspondientes a los avances de implementación identificados durante el Sprint 4.

| Repository           | Branch | Commit Id                                                                               | Commit Message                                                                                                   | Commit Message Body | Committed on |
| -------------------- | ------ | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------- | ------------ |
| `ParkShare-Platform` | `main` | [93f538a](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/93f538a) | `feat(iam): link accounts to profiles and return roles and profileId on sign-in`                                 | —                   | 2026-12-01   |
| `ParkShare-Platform` | `main` | [99dcdfd](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/99dcdfd) | `feat(iam): create a profile on sign-up and seed admin and demo accounts`                                        | —                   | 2026-12-01   |
| `ParkShare-Platform` | `main` | [089bb71](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/089bb71) | `feat(iam): create identity documents for new and existing accounts`                                             | —                   | 2026-12-01   |
| `ParkShare-frontend` | `main` | [9d6694e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/9d6694e) | `feat(iam): add sign-in and sign-up with session store, interceptor and route guards`                            | —                   | 2026-12-01   |
| `ParkShare-frontend` | `main` | [71d72da](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/71d72da) | `feat(layout): show signed-in account and sign-out in the sidebar and hide role switch for single-role accounts` | —                   | 2026-12-01   |
| `ParkShare-frontend` | `main` | [86ca805](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/86ca805) | `refactor(iam): use the signed-in account profile instead of fixed demo ids`                                     | —                   | 2026-12-01   |

##### Web Services Development

Durante el Sprint 4 se incorporaron mejoras en el bounded context Identity & Access Management del backend de ParkShare, desarrollado mediante Spring Boot, con la finalidad de fortalecer la relación entre las cuentas de usuario, los roles y los perfiles utilizados por los demás módulos de la plataforma.

###### Account and Profile Integration

Se actualizó el modelo de dominio `User` para incorporar la asociación entre una cuenta de usuario y su perfil correspondiente mediante un identificador `profileId`.

Asimismo, se modificaron las entidades de persistencia, los assemblers y los recursos REST relacionados con los usuarios, permitiendo que la respuesta del servicio de autenticación incluya información sobre los roles asignados y el identificador del perfil asociado a la cuenta.

Entre los principales componentes modificados se encuentran:

| Componente                                     | Responsabilidad                                                                  |
| ---------------------------------------------- | -------------------------------------------------------------------------------- |
| `User`                                         | Representación de la cuenta de usuario y su asociación con un perfil.            |
| `UserPersistenceEntity`                        | Persistencia de la información correspondiente a la cuenta y su perfil asociado. |
| `UserPersistenceAssembler`                     | Transformación entre el modelo de dominio y el modelo de persistencia.           |
| `AuthenticatedUserResource`                    | Representación de la información devuelta después de una autenticación exitosa.  |
| `AuthenticatedUserResourceFromEntityAssembler` | Construcción del recurso REST correspondiente al usuario autenticado.            |

Evidencia de implementación: [Commit 93f538a](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/93f538a).

###### Automatic Profile Creation

Se incorporó la creación automática de perfiles durante el proceso de registro de nuevos usuarios, permitiendo establecer una relación entre las cuentas gestionadas por IAM y los perfiles administrados por el bounded context Profile.

Para ello, se actualizó el servicio de comandos `UserCommandServiceImpl` y se incorporó un servicio de comunicación mediante una Anti-Corruption Layer, representada por `ExternalProfileService` y su implementación.

Esta integración permite que el bounded context IAM solicite operaciones relacionadas con perfiles sin depender directamente de los detalles internos de su implementación.

También se incorporaron mecanismos para asociar perfiles a cuentas existentes que todavía no contaban con dicha vinculación y se actualizaron los componentes responsables de la inicialización de cuentas administrativas y de demostración.

Evidencia de implementación: [Commit 99dcdfd](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/99dcdfd).

###### Identity Documents

Como parte del fortalecimiento de la gestión de perfiles, se incorporaron operaciones destinadas a garantizar la existencia de documentos de identidad asociados a las cuentas nuevas y existentes.

Para esta funcionalidad se modificaron los siguientes componentes:

- `UserCommandServiceImpl`.
- `ExternalProfileService`.
- `ExternalProfileServiceImpl`.

Esta mejora contribuye a la integración de los procesos de identidad y gestión de perfiles de ParkShare, proporcionando una base para las funcionalidades relacionadas con la verificación de usuarios.

La creación de estos registros no representa por sí sola la aprobación o verificación efectiva de los documentos de identidad.

Evidencia de implementación: [Commit 089bb71](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/089bb71).

##### Web Application Development

En la Web Application de ParkShare, desarrollada mediante Angular, se incorporaron las interfaces y componentes necesarios para consumir los servicios de autenticación y utilizar la información correspondiente a las cuentas autenticadas.

###### Authentication and Session Management

Se implementaron interfaces de registro e inicio de sesión, junto con los componentes de dominio, aplicación, infraestructura y presentación necesarios para gestionar la autenticación de usuarios.

Entre los principales componentes incorporados se encuentran:

| Componente       | Responsabilidad                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------ |
| `IamStore`       | Administración del estado de autenticación y de la sesión del usuario.                     |
| `IamService`     | Comunicación con los servicios REST de autenticación.                                      |
| `SignInCommand`  | Representación de los datos requeridos para iniciar sesión.                                |
| `SignUpCommand`  | Representación de los datos requeridos para registrar una cuenta.                          |
| `iamGuard`       | Control del acceso a rutas que requieren una sesión autenticada.                           |
| `roleGuard`      | Restricción de navegación según los roles del usuario.                                     |
| `iamInterceptor` | Incorporación de la información de autenticación en las solicitudes HTTP correspondientes. |
| `SignInForm`     | Interfaz para el inicio de sesión.                                                         |
| `SignUpForm`     | Interfaz para el registro de nuevos usuarios.                                              |

También se actualizaron los archivos de configuración de rutas, los environments y los recursos de internacionalización en español e inglés.

Los servicios REST utilizados para la autenticación corresponden a:

- `POST /api/v1/users`: registro de usuarios.
- `POST /api/v1/tokens`: autenticación y obtención del token correspondiente.

Evidencia de implementación: [Commit 9d6694e](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/9d6694e).

###### Account Information and Role Management

Se actualizó el layout principal de la Web Application para incorporar la información correspondiente a la cuenta autenticada, incluyendo la visualización de sus datos y la posibilidad de cerrar sesión.

Asimismo, se modificó el comportamiento del selector de roles, restringiendo su visualización cuando la cuenta dispone de un único rol.

Estas modificaciones contribuyen a diferenciar la experiencia de navegación entre conductores y propietarios, según los roles asociados a cada cuenta.

Los principales componentes modificados corresponden al layout de la aplicación, el componente de visualización del usuario y la estructura principal de Angular.

Evidencia de implementación: [Commit 71d72da](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/71d72da).

###### Authenticated Profile Integration

Uno de los principales avances del Sprint 4 corresponde a la sustitución de los identificadores fijos de demostración utilizados en incrementos anteriores por el identificador del perfil asociado a la cuenta autenticada.

Para ello, se actualizaron componentes correspondientes a diferentes módulos de la Web Application.

| Módulo                   | Componente actualizado        | Propósito de la integración                                                                            |
| ------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| Booking                  | `booking.store.ts`            | Utilizar la información del perfil autenticado en las operaciones relacionadas con reservas.           |
| Emergency Alerts         | `emergency-alerts.store.ts`   | Asociar las operaciones de alertas de emergencia con el usuario correspondiente.                       |
| Incident Reporting       | `incident-reporting.store.ts` | Relacionar los reportes de incidentes con el perfil correspondiente.                                   |
| Parking Space Management | `parking-space.repository.ts` | Utilizar la información del propietario autenticado en las operaciones de espacios de estacionamiento. |
| Payments                 | `owner-payouts.ts`            | Consultar información de ingresos y transferencias utilizando el perfil correspondiente.               |
| Profile                  | `profile.store.ts`            | Recuperar la información del perfil asociado a la cuenta autenticada.                                  |
| Report Analytics         | `report-analytics.store.ts`   | Consultar los indicadores correspondientes al propietario autenticado.                                 |

Esta actualización permite avanzar desde una experiencia basada en perfiles de demostración predefinidos hacia una aplicación que utiliza información asociada a la cuenta que ha iniciado sesión.

Evidencia de implementación: [Commit 86ca805](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/86ca805).

##### Development Traceability Summary

La siguiente tabla resume la relación entre los avances de implementación del Sprint 4 y las tareas establecidas en el Sprint Backlog.

| Task ID | User Stories | Producto        | Implementación                                                            | Commit    |
| ------- | ------------ | --------------- | ------------------------------------------------------------------------- | --------- |
| TSK401  | US02, US05   | Web Services    | Vinculación de cuentas con perfiles y roles.                              | `93f538a` |
| TSK402  | US01, US05   | Web Services    | Creación automática de perfiles.                                          | `99dcdfd` |
| TSK403  | US03, US05   | Web Services    | Creación de documentos de identidad.                                      | `089bb71` |
| TSK404  | US01, US02   | Web Application | Interfaces de registro e inicio de sesión.                                | `9d6694e` |
| TSK405  | US02, US05   | Web Application | Gestión de sesiones, interceptor HTTP y protección de rutas.              | `9d6694e` |
| TSK406  | US02, US05   | Web Application | Visualización de cuenta, cierre de sesión y selector de roles.            | `71d72da` |
| TSK407  | US05         | Web Application | Sustitución de identificadores de demostración por perfiles autenticados. | `86ca805` |

##### Landing Page Development

Durante el periodo correspondiente al Sprint 4, no se identificaron nuevos commits en el repositorio de la Landing Page.

Por ello, se mantiene la versión desarrollada durante los incrementos anteriores, quedando su funcionamiento y navegación hacia la Web Application como parte de las actividades de validación final del producto.

Repositorio: [landing-page-ParkShare](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare).

##### Development Summary

Como resultado del desarrollo correspondiente al Sprint 4, se incorporaron mejoras en los componentes de autenticación y gestión de usuarios de ParkShare, incluyendo la vinculación de cuentas con perfiles, la integración de interfaces de registro e inicio de sesión y la utilización de información asociada al usuario autenticado en diferentes módulos de la Web Application.

Estas mejoras contribuyen a consolidar la integración entre los Web Services y la Web Application, fortaleciendo la diferenciación funcional entre conductores y propietarios.

Los commits identificados constituyen evidencias de implementación del incremento. La comprobación del comportamiento de las funcionalidades, el cumplimiento de los criterios de aceptación y la validación de los productos desplegados se desarrollarán en las siguientes secciones del Sprint 4.

#### 5.2.4.5. Execution Evidence for Sprint Review

Durante el Sprint 4 se realizaron actividades de ejecución y validación funcional de la Web Application de ParkShare, orientadas principalmente a comprobar las funcionalidades incorporadas en el sistema de autenticación, gestión de usuarios, vinculación de perfiles y diferenciación de las interfaces correspondientes a conductores y propietarios.

Asimismo, se obtuvieron evidencias relacionadas con la publicación de espacios de estacionamiento, la solicitud de reservas y su confirmación, con la finalidad de documentar el comportamiento de los principales procesos de negocio dentro del nuevo contexto de usuarios autenticados.

Las evidencias corresponden a la Web Application de ParkShare:

[ParkShare Web Application](https://1asi0729-7793-parkshare.github.io/ParkShare-frontend/)

##### User Registration

Como parte de las mejoras incorporadas durante el Sprint 4, se implementó una interfaz destinada al registro de nuevas cuentas dentro de la plataforma.

El formulario permite ingresar un nombre de usuario, una contraseña y seleccionar el tipo de cuenta correspondiente, diferenciando entre los roles de conductor y propietario.

La ruta correspondiente a esta funcionalidad es:

`/iam/sign-up`

<div align="center">

![User Registration](../assets/chapter-05/sprint-4/sign-up.png)

_Formulario de registro de usuarios con selección del tipo de cuenta. Fuente: elaboración propia._

</div>

La selección del tipo de cuenta permite establecer el rol bajo el cual el usuario accederá a las funcionalidades de ParkShare.

Esta evidencia se relaciona con la User Story US01 y la tarea TSK404 del Sprint Backlog 4.

##### User Authentication

La Web Application incorpora una interfaz de inicio de sesión mediante la cual los usuarios pueden proporcionar sus credenciales para acceder a la plataforma.

El formulario se encuentra integrado con los servicios de autenticación desarrollados en Spring Boot, los cuales permiten gestionar el acceso mediante tokens JWT.

La ruta correspondiente es:

`/iam/sign-in`

<div align="center">

![User Authentication](../assets/chapter-05/sprint-4/sign-in.png)

_Interfaz de inicio de sesión de ParkShare. Fuente: elaboración propia._

</div>

Esta funcionalidad representa el punto de acceso a los módulos de la aplicación que requieren una sesión autenticada.

##### Invalid Credentials Validation

Como parte de la validación de los escenarios alternativos del sistema de autenticación, se obtuvo evidencia del comportamiento de la aplicación ante el ingreso de credenciales incorrectas.

El resultado observado corresponde a la presentación del mensaje de error "Usuario o contraseña incorrectos", manteniendo al usuario dentro de la interfaz de inicio de sesión.

<div align="center">

![Invalid Credentials Validation](../assets/chapter-05/sprint-4/sign-in-error.png)

_Mensaje de error presentado ante credenciales incorrectas. Fuente: elaboración propia._

</div>

Esta evidencia permite acreditar el escenario negativo de autenticación EC02, definido en la matriz de escenarios críticos del Capítulo III.

Asimismo, se relaciona con la US02 y las tareas TSK404 y TSK405 del Sprint Backlog 4.

##### Driver Authentication and Navigation

Una vez autenticado con una cuenta correspondiente al rol de conductor, la aplicación presenta las funcionalidades orientadas a la búsqueda y reserva de espacios de estacionamiento.

La interfaz muestra las opciones de navegación correspondientes al conductor:

- Búsqueda de cocheras.
- Consulta de la reserva activa.
- Reporte de incidentes.
- Historial de reservas.
- Gestión del perfil.

En la parte inferior de la barra lateral se presenta el nombre de la cuenta autenticada, su rol y la opción para cerrar sesión.

<div align="center">

![Driver Home](../assets/chapter-05/sprint-4/driver-home.png)

_Vista principal de ParkShare correspondiente a una cuenta con rol de conductor. Fuente: elaboración propia._

</div>

La evidencia muestra una experiencia diferenciada según el rol del usuario, incluyendo la visualización de resultados de búsqueda, tarifas, disponibilidad y ubicación de los espacios de estacionamiento.

##### Authenticated Driver Profile

Como parte de la integración entre los bounded contexts IAM y Profile, la aplicación permite acceder a la información del perfil asociado a la cuenta autenticada.

La sección Mi perfil presenta los datos relacionados con el vehículo del conductor y sus documentos de verificación.

<div align="center">

![Driver Profile](../assets/chapter-05/sprint-4/driver-profile.png)

_Vista del perfil del conductor y sus documentos de verificación. Fuente: elaboración propia._

</div>

En la evidencia se observan los siguientes documentos:

- Documento Nacional de Identidad (DNI).
- Licencia de conducir.
- Tarjeta de propiedad vehicular.

Los documentos presentan el estado En revisión, lo cual permite identificar que existen registros de documentos asociados al perfil del conductor, aunque todavía no han sido aprobados.

Asimismo, se observan mensajes de validación correspondientes a los campos obligatorios de placa y modelo del vehículo.

Esta evidencia se relaciona con las historias US03, US04 y US05, así como con las tareas TSK402, TSK403 y TSK407 del Sprint Backlog 4.

##### Driver Reservation

La Web Application permite al conductor consultar los espacios disponibles y visualizar el estado de sus solicitudes de reserva.

En la sección Mi reserva se presenta la información correspondiente al estacionamiento seleccionado, el identificador de la reserva, los datos del vehículo y el progreso del servicio.

<div align="center">

![Driver Reservation](../assets/chapter-05/sprint-4/driver-reservation.png)

_Vista de una solicitud de reserva registrada por el conductor. Fuente: elaboración propia._

</div>

En la evidencia presentada se observa la reserva R-13 correspondiente al espacio Estacionamiento Seguro Diagonal, cuyo estado es Solicitada.

La aplicación informa al conductor que se encuentra esperando la respuesta del propietario.

Este resultado evidencia la visualización de una solicitud de reserva dentro de la experiencia del usuario autenticado y permite relacionar las funcionalidades de IAM con los procesos correspondientes al bounded context Booking.

Esta evidencia complementa la validación de la US15, implementada durante los incrementos anteriores.

##### Owner Authentication and Dashboard

Para el segmento de propietarios, la aplicación presenta una interfaz diferenciada que permite administrar los espacios de estacionamiento y consultar indicadores relacionados con su actividad.

Al acceder mediante una cuenta con rol de propietario, se presenta el dashboard correspondiente.

<div align="center">

![Owner Dashboard](../assets/chapter-05/sprint-4/owner-dashboard.png)

_Dashboard correspondiente a una cuenta autenticada con rol de propietario. Fuente: elaboración propia._

</div>

La interfaz presenta información relacionada con:

- Ingresos del mes.
- Solicitudes pendientes.
- Reservas en curso.
- Porcentaje de ocupación.
- Ingresos de la semana.
- Actividad reciente.

En la evidencia se observa un dashboard sin actividad registrada, con indicadores iniciales en cero.

Asimismo, la barra lateral muestra el nombre de la cuenta autenticada y su rol de propietario, junto con las opciones de navegación correspondientes.

Esta evidencia permite documentar la diferenciación de interfaces según el rol y la integración del contexto de autenticación con Report Analytics.

##### Parking Space Publication

Como parte de la validación de las funcionalidades correspondientes al propietario, se documentó el acceso al formulario de publicación de espacios de estacionamiento.

La interfaz permite ingresar información relacionada con el espacio, incluyendo su título, dirección, fotografías, características y tarifa por hora.

<div align="center">

![Parking Space Publication](../assets/chapter-05/sprint-4/owner-create-parking.png)

_Formulario de publicación de una cochera desde una cuenta de propietario. Fuente: elaboración propia._

</div>

Después de realizar la publicación, el espacio puede visualizarse dentro de la sección Mis cocheras.

<div align="center">

![Published Parking Space](../assets/chapter-05/sprint-4/owner-parking-created.png)

_Visualización de una cochera publicada dentro del módulo de administración del propietario. Fuente: elaboración propia._

</div>

En la evidencia se observa una cochera denominada Hogar, con una tarifa de S/ 12.00 por hora, características asociadas y un horario de disponibilidad establecido.

El espacio presenta el estado Publicada y dispone de opciones para editar sus datos, modificar su horario, actualizar su tarifa y pausar la publicación.

Estas evidencias complementan la validación de la US06 y la integración del bounded context Parking Space Management con la cuenta autenticada del propietario.

##### Owner Reservation Request

El propietario dispone de una sección destinada a gestionar las solicitudes de reserva realizadas por los conductores.

La interfaz presenta la información correspondiente al conductor, vehículo, cochera solicitada, horario de entrada, duración prevista y tarifa asociada.

<div align="center">

![Owner Reservation Request](../assets/chapter-05/sprint-4/owner-reservation-request.png)

_Solicitud de reserva disponible para su gestión por parte del propietario. Fuente: elaboración propia._

</div>

En la evidencia se observa la reserva R-14, correspondiente a la cochera Hogar 2, con una duración prevista de una hora y una tarifa de S/ 5.00 por hora.

La solicitud presenta el estado Solicitada y permite al propietario seleccionar entre las opciones de aceptar o rechazar la reserva.

##### Owner Reservation Confirmation

Como parte de la ejecución del flujo de gestión de reservas, se documentó el resultado de aceptar una solicitud desde la cuenta del propietario.

<div align="center">

![Owner Reservation Confirmation](../assets/chapter-05/sprint-4/owner-reservation-confirmed.png)

_Solicitud de reserva después de su confirmación por parte del propietario. Fuente: elaboración propia._

</div>

En esta evidencia se observa que la reserva R-14 presenta el estado Confirmada. Asimismo, las opciones de aceptación y rechazo son reemplazadas por un mensaje que indica que no se requiere una acción adicional.

La comparación entre ambas capturas permite identificar la transición de estado de la misma reserva, desde Solicitada hasta Confirmada.

Esta evidencia complementa la validación de la US17 y el escenario de aceptación EC07 respecto a la confirmación de solicitudes, sin acreditar todavía el bloqueo de periodos de disponibilidad ante reservas simultáneas.

##### Role-Based User Experience

Las evidencias obtenidas permiten identificar las diferencias existentes entre las interfaces correspondientes a los roles de conductor y propietario.

| Aspecto                  | Conductor                                 | Propietario                              |
| ------------------------ | ----------------------------------------- | ---------------------------------------- |
| Interfaz principal       | Buscar cochera                            | Panel del propietario                    |
| Gestión de reservas      | Consulta de su reserva activa e historial | Gestión de solicitudes recibidas         |
| Gestión de espacios      | Búsqueda y consulta de publicaciones      | Publicación y administración de cocheras |
| Información de usuario   | Perfil, vehículo y documentos             | Cuenta e indicadores del propietario     |
| Identificación de sesión | Nombre de usuario y rol Conductor         | Nombre de usuario y rol Propietario      |
| Cierre de sesión         | Opción disponible                         | Opción disponible                        |

En ambas interfaces se observa la información correspondiente a la cuenta autenticada y la ausencia del selector de roles para las cuentas presentadas.

Estas evidencias permiten documentar la diferenciación visual y funcional de la aplicación según el tipo de usuario. La comprobación de restricciones mediante el acceso directo a rutas de otros roles y la autorización de solicitudes REST requieren pruebas adicionales.

##### Functional Validation Results

A continuación, se presentan los principales resultados identificados a partir de las evidencias de ejecución obtenidas durante el Sprint 4.

| Test ID | User Story | Escenario de verificación                                         | Resultado observado                                                           | Evidencia                                               | Estado                 |
| ------- | ---------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------- |
| PE401   | US01       | Visualización del formulario de registro y selección del rol.     | Se presentan los campos de registro y las opciones Conductor y Propietario.   | `sign-up.png`                                           | Evidenciado            |
| PE402   | US02       | Acceso mediante una cuenta de conductor.                          | Se visualiza la interfaz del conductor y su cuenta autenticada.               | `driver-home.png`                                       | Evidenciado            |
| PE403   | US02       | Acceso mediante una cuenta de propietario.                        | Se visualiza el dashboard y la identificación del propietario.                | `owner-dashboard.png`                                   | Evidenciado            |
| PE404   | US02       | Ingreso de credenciales incorrectas.                              | La aplicación presenta un mensaje de error de autenticación.                  | `sign-in-error.png`                                     | Evidenciado            |
| PE405   | US03, US05 | Consulta de documentos asociados al perfil.                       | Se visualizan tres documentos con estado En revisión.                         | `driver-profile.png`                                    | Evidenciado            |
| PE406   | US04       | Validación de campos obligatorios del vehículo.                   | Se presentan mensajes de obligatoriedad en los campos placa y modelo.         | `driver-profile.png`                                    | Evidenciado            |
| PE407   | US06       | Publicación de un espacio de estacionamiento.                     | Se visualiza una cochera con estado Publicada y sus datos asociados.          | `owner-create-parking.png`, `owner-parking-created.png` | Evidenciado            |
| PE408   | US15       | Consulta de una solicitud de reserva del conductor.               | La reserva R-13 presenta el estado Solicitada.                                | `driver-reservation.png`                                | Evidenciado            |
| PE409   | US17       | Recepción de una solicitud por parte del propietario.             | La reserva R-14 se visualiza con opciones de aceptación y rechazo.            | `owner-reservation-request.png`                         | Evidenciado            |
| PE410   | US17       | Confirmación de una solicitud de reserva.                         | La reserva R-14 cambia del estado Solicitada al estado Confirmada.            | `owner-reservation-confirmed.png`                       | Evidenciado            |
| PE411   | US02, US05 | Diferenciación de interfaces según el rol.                        | Se visualizan opciones de navegación diferentes para conductor y propietario. | `driver-home.png`, `owner-dashboard.png`                | Evidenciado            |
| PE412   | US01       | Rechazo de nombres de usuario duplicados.                         | Pendiente de documentar.                                                      | —                                                       | Pendiente de acreditar |
| PE413   | US02, US05 | Restricción de acceso directo a rutas de otros roles.             | Pendiente de documentar.                                                      | —                                                       | Pendiente de acreditar |
| PE414   | US02       | Cierre de sesión y restricción del acceso posterior.              | Se observa la opción de cierre de sesión, pero falta documentar su resultado. | `driver-home.png`, `owner-dashboard.png`                | Evidencia parcial      |
| PE415   | US02, US05 | Persistencia de sesión y datos después de recargar la aplicación. | Pendiente de documentar.                                                      | —                                                       | Pendiente de acreditar |

Los escenarios de verificación correspondientes a la publicación y gestión de reservas complementan la validación funcional de historias implementadas durante Sprints anteriores, sin modificar las estimaciones en Story Points establecidas para el Sprint 4.

El estado Evidenciado indica que existe una captura que sustenta el resultado observado para el escenario específico, sin representar necesariamente la aceptación completa de la User Story relacionada.

##### Execution Summary

Las evidencias obtenidas durante el Sprint 4 permiten documentar los principales avances funcionales correspondientes al sistema de autenticación y gestión de usuarios de ParkShare.

Entre los resultados observados se encuentran:

- Disponibilidad de las interfaces de registro e inicio de sesión.
- Presentación de mensajes de error ante credenciales incorrectas.
- Diferenciación de las interfaces correspondientes a conductores y propietarios.
- Visualización del perfil y documentos de identidad del conductor.
- Consulta de espacios de estacionamiento publicados.
- Visualización de solicitudes de reserva.
- Confirmación de solicitudes desde la interfaz del propietario.

Estos resultados contribuyen a demostrar la evolución de ParkShare hacia una aplicación que incorpora la identificación de usuarios y experiencias diferenciadas según sus roles.

Las evidencias de publicación, solicitud y confirmación corresponden a diferentes registros de prueba. Por tanto, permiten documentar operaciones funcionales del producto, aunque no constituyen una única prueba de extremo a extremo sobre la misma cochera y reserva.

La verificación de los servicios REST, las respuestas HTTP, los mecanismos de autorización y los resultados del despliegue se complementará en los siguientes apartados del Sprint 4.

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 4 se fortalecieron los Web Services de ParkShare mediante la actualización de las funcionalidades correspondientes al bounded context Identity & Access Management, incluyendo el registro de usuarios, la autenticación mediante tokens JWT, la asignación de roles y la vinculación de cuentas con sus respectivos perfiles.

Para la documentación de los servicios REST se mantuvo el uso de OpenAPI Specification mediante Springdoc OpenAPI y Swagger UI, permitiendo consultar los contratos de los servicios, identificar los parámetros requeridos y ejecutar solicitudes HTTP directamente contra el backend desplegado.

La documentación de los Web Services se encuentra disponible en:

[ParkShare Platform API - Swagger UI](https://parkshare-platform.onrender.com/swagger-ui/index.html)

El código fuente de los servicios se encuentra disponible en:

[ParkShare-Platform - GitHub Repository](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform)

La URL base de los servicios REST utilizados por la Web Application es:

`https://parkshare-platform.onrender.com/api/v1`

##### Services Scope

Durante este incremento se priorizó el fortalecimiento de los servicios relacionados con la autenticación, gestión de usuarios y vinculación de perfiles.

| Resource               | HTTP Method | Endpoint                         | Description                                                      |
| ---------------------- | ----------- | -------------------------------- | ---------------------------------------------------------------- |
| Users                  | POST        | `/api/v1/users`                  | Registra una cuenta de usuario con el rol seleccionado.          |
| Users                  | GET         | `/api/v1/users`                  | Recupera las cuentas registradas y sus roles asociados.          |
| Users                  | GET         | `/api/v1/users/{userId}`         | Recupera la información de una cuenta mediante su identificador. |
| Tokens                 | POST        | `/api/v1/tokens`                 | Autentica al usuario y genera un token JWT.                      |
| Roles                  | GET         | `/api/v1/roles`                  | Recupera los roles disponibles en el sistema.                    |
| Profiles               | GET         | `/api/v1/profiles/{id}`          | Recupera la información de un perfil mediante su identificador.  |
| Profiles               | PUT         | `/api/v1/profiles/{id}`          | Actualiza la información correspondiente al perfil.              |
| Verification Documents | GET         | `/api/v1/verification-documents` | Recupera los registros de documentos de verificación.            |

Los servicios descritos forman parte de los recursos implementados en el backend de ParkShare. Las evidencias de ejecución presentadas en este apartado se concentran en las operaciones de registro y autenticación de usuarios.

##### User Registration Service

Para comprobar el funcionamiento del registro de usuarios se utilizó el endpoint:

`POST /api/v1/users`

Este servicio permite registrar nuevas cuentas mediante el envío de un nombre de usuario, una contraseña y el tipo de cuenta seleccionado.

Los tipos de cuenta contemplados en el registro público corresponden a DRIVER y OWNER, permitiendo diferenciar a los usuarios que desean reservar espacios de estacionamiento de aquellos que desean publicar sus propias cocheras.

La estructura de la solicitud utilizada durante la prueba fue la siguiente, omitiendo la contraseña por motivos de seguridad:

```json
{
  "username": "parkshare_tb2_test",
  "password": "[REDACTED]",
  "role": "DRIVER"
}
```

<div align="center">

![User Registration Request](../assets/chapter-05/sprint-4/swagger-sign-up-0.png)

_Solicitud de registro de una nueva cuenta mediante Swagger UI. Fuente: elaboración propia._

</div>

Como resultado de la ejecución, el servidor devolvió el código HTTP:

`201 Created`

<div align="center">

![User Registration Response](../assets/chapter-05/sprint-4/swagger-sign-up-1.png)

_Respuesta HTTP 201 correspondiente al registro exitoso de una cuenta de usuario. Fuente: elaboración propia._

</div>

El cuerpo de la respuesta obtenida fue:

```json
{
  "id": 13,
  "username": "parkshare_tb2_test",
  "roles": ["ROLE_DRIVER"],
  "profileId": 13
}
```

La respuesta permite identificar la cuenta creada, el rol asignado y el identificador del perfil vinculado.

La incorporación del atributo `profileId` constituye uno de los principales avances del Sprint 4, debido a que permite relacionar las cuentas administradas por el bounded context IAM con los perfiles utilizados por los demás módulos de ParkShare.

Esta evidencia se relaciona con las historias US01 y US05, así como con las tareas TSK401 y TSK402 del Sprint Backlog 4.

##### Duplicate User Registration Validation

Como parte de la validación de los escenarios alternativos del registro de usuarios, se ejecutó nuevamente una solicitud utilizando un nombre de usuario previamente registrado.

El servidor respondió con el siguiente código HTTP:

`409 Conflict`

<div align="center">

![Duplicate User Registration](../assets/chapter-05/sprint-4/swagger-sign-up-error.png)

_Respuesta HTTP 409 ante un intento de registro con un nombre de usuario existente. Fuente: elaboración propia._

</div>

El cuerpo de la respuesta obtenida fue:

```json
{
  "type": "/api/v1/errors/conflict",
  "title": "Resource Conflict",
  "status": 409,
  "detail": "User already exists",
  "instance": "/api/v1/users",
  "code": "USER_CONFLICT",
  "details": "Username already exists"
}
```

Este resultado permite comprobar que los Web Services rechazan las solicitudes de registro cuando el nombre de usuario ya se encuentra registrado.

Asimismo, el servicio proporciona una respuesta estructurada que permite identificar el conflicto y facilita la comunicación del error hacia la Web Application.

La prueba acredita el escenario crítico EC01 del Capítulo III, relacionado con la prevención de registros duplicados.

##### Authentication and JWT Generation

Para comprobar el funcionamiento del servicio de autenticación se utilizó el endpoint:

`POST /api/v1/tokens`

Este servicio recibe las credenciales de una cuenta registrada y, cuando la autenticación es satisfactoria, devuelve un token JWT junto con la información correspondiente al usuario.

La estructura de la solicitud utilizada fue:

```json
{
  "username": "parkshare_tb2_test",
  "password": "[REDACTED]"
}
```

<div align="center">

![Authentication Request](../assets/chapter-05/sprint-4/swagger-sign-in-0.png)

_Solicitud de autenticación mediante el endpoint POST /api/v1/tokens. Fuente: elaboración propia._

</div>

Como resultado de la ejecución, el servidor devolvió:

`200 OK`

<div align="center">

![Authentication Response](../assets/chapter-05/sprint-4/swagger-sign-in-1.png)

_Respuesta satisfactoria del servicio de autenticación con generación de un token JWT. Fuente: elaboración propia._

</div>

La estructura de la respuesta obtenida se presenta a continuación, omitiendo el valor del token por motivos de seguridad:

```json
{
  "id": 13,
  "username": "parkshare_tb2_test",
  "token": "[REDACTED]",
  "roles": ["ROLE_DRIVER"],
  "profileId": 13
}
```

Los atributos de la respuesta cumplen las siguientes responsabilidades:

| Attribute   | Description                                          |
| ----------- | ---------------------------------------------------- |
| `id`        | Identificador de la cuenta autenticada.              |
| `username`  | Nombre de usuario correspondiente a la cuenta.       |
| `token`     | Token JWT generado por el servicio de autenticación. |
| `roles`     | Roles asociados a la cuenta autenticada.             |
| `profileId` | Identificador del perfil vinculado a la cuenta.      |

La inclusión de los roles y del identificador del perfil permite que la Web Application disponga de la información necesaria para diferenciar las funcionalidades presentadas al usuario y relacionar las operaciones del producto con su perfil.

Asimismo, se observa que los identificadores devueltos durante las operaciones de registro e inicio de sesión corresponden a la misma cuenta y perfil.

Esta evidencia se relaciona con las historias US02 y US05 y con las tareas TSK401, TSK404 y TSK405 del Sprint Backlog 4.

##### Invalid Credentials Validation

Como parte de la comprobación de los escenarios alternativos del servicio de autenticación, se ejecutó una solicitud utilizando credenciales incorrectas.

El servidor respondió con el siguiente código HTTP:

`401 Unauthorized`

<div align="center">

![Invalid Credentials Response](../assets/chapter-05/sprint-4/swagger-sign-in-error.png)

_Respuesta HTTP 401 obtenida ante un intento de autenticación con credenciales incorrectas. Fuente: elaboración propia._

</div>

El cuerpo de la respuesta obtenido fue:

```json
{
  "type": "about:blank",
  "title": "Authentication failed",
  "status": 401,
  "detail": "Invalid username or password",
  "instance": "/api/v1/tokens"
}
```

Este resultado permite comprobar que el servicio de autenticación rechaza las credenciales incorrectas y proporciona una respuesta estructurada para comunicar el error al cliente.

La evidencia complementa el resultado observado en la Web Application, donde se presenta un mensaje de error al ingresar credenciales inválidas.

Esta prueba permite acreditar el escenario crítico EC02 correspondiente a la US02.

##### Integration between IAM and Profile

Uno de los principales avances del Sprint 4 corresponde a la integración entre los bounded contexts Identity & Access Management y Profile.

A partir de las respuestas obtenidas durante las pruebas de registro e inicio de sesión, se observa que ambos servicios proporcionan un identificador de perfil asociado a la cuenta del usuario.

| Operation           | User ID | Profile ID | Assigned Role |
| ------------------- | ------: | ---------: | ------------- |
| User Registration   |      13 |         13 | ROLE_DRIVER   |
| User Authentication |      13 |         13 | ROLE_DRIVER   |

La correspondencia entre los valores obtenidos permite documentar la consistencia de la referencia al perfil entre ambas operaciones.

Esta integración proporciona la información necesaria para que los componentes de la Web Application puedan utilizar el identificador del perfil autenticado en las funcionalidades relacionadas con reservas, espacios de estacionamiento, gestión de vehículos y consulta de indicadores del propietario.

La implementación de esta integración se encuentra respaldada por los siguientes commits del backend:

- [93f538a - Account and Profile Integration](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/93f538a).
- [99dcdfd - Automatic Profile Creation](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/99dcdfd).
- [089bb71 - Identity Documents Creation](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commit/089bb71).

##### Services Validation Results

A continuación, se presentan los resultados de las pruebas satisfactorias correspondientes a los servicios de registro y autenticación documentados durante el Sprint 4.

| Test ID | User Story | HTTP Method | Endpoint         | Test Scenario                                                               | Expected Status | Actual Status | Result |
| ------- | ---------- | ----------- | ---------------- | --------------------------------------------------------------------------- | --------------- | ------------- | ------ |
| PS401   | US01, US05 | POST        | `/api/v1/users`  | Registro de una nueva cuenta con datos válidos.                             | 201             | 201           | Passed |
| PS402   | US01       | POST        | `/api/v1/users`  | Registro con un nombre de usuario existente.                                | 409             | 409           | Passed |
| PS403   | US02, US05 | POST        | `/api/v1/tokens` | Autenticación con credenciales válidas y recuperación de roles y profileId. | 200             | 200           | Passed |
| PS404   | US02       | POST        | `/api/v1/tokens` | Autenticación con credenciales incorrectas.                                 | 401             | 401           | Passed |

Los resultados presentados permiten documentar tanto escenarios de ejecución exitosa como escenarios alternativos relacionados con la validación de credenciales y la prevención de registros duplicados.

El alcance de las evidencias presentadas en esta sección corresponde a las operaciones de registro y autenticación. La validación de otros servicios y mecanismos de autorización constituye una actividad complementaria.

##### Services Traceability

| User Story | Task ID                | Service                                     | Validation Evidence |
| ---------- | ---------------------- | ------------------------------------------- | ------------------- |
| US01       | TSK402, TSK404         | POST `/api/v1/users`                        | PS401, PS402        |
| US02       | TSK401, TSK404, TSK405 | POST `/api/v1/tokens`                       | PS403, PS404        |
| US05       | TSK401, TSK402         | POST `/api/v1/users`, POST `/api/v1/tokens` | PS401, PS403        |

La matriz permite establecer una relación entre las historias de usuario, las tareas implementadas durante el Sprint 4 y las evidencias obtenidas mediante la ejecución de los Web Services.

##### Services Documentation Summary

Durante el Sprint 4 se consolidó la documentación de los servicios REST correspondientes al registro y autenticación de usuarios mediante OpenAPI y Swagger UI.

Las evidencias presentadas permiten acreditar los siguientes resultados:

- Registro satisfactorio de nuevas cuentas de usuario.
- Asignación del rol correspondiente al tipo de cuenta seleccionado.
- Devolución del identificador del perfil vinculado durante el registro.
- Prevención de registros con nombres de usuario duplicados.
- Autenticación mediante credenciales válidas.
- Generación de tokens JWT.
- Recuperación de roles y del identificador del perfil asociado.
- Rechazo de credenciales incorrectas mediante respuestas HTTP estructuradas.

Estos resultados contribuyen a fortalecer la integración entre los Web Services y la Web Application de ParkShare, proporcionando una base para la gestión de cuentas, sesiones y funcionalidades asociadas a los diferentes tipos de usuario.

La documentación de los servicios facilita su comprensión, mantenimiento e integración por parte del equipo de desarrollo, permitiendo identificar los contratos REST y los resultados observados durante su ejecución.

## 5.3. Validation Interviews

### 5.3.1. Diseño de Entrevistas

Las entrevistas de validación de ParkShare tienen como objetivo conocer la opinión de los usuarios pertenecientes a los segmentos objetivo respecto al Landing Page y a las principales funcionalidades propuestas en la Web Application.

A diferencia de las entrevistas realizadas durante la etapa de Needfinding, en esta etapa los participantes podrán observar directamente la solución desarrollada. Durante cada sesión, el entrevistador realizará un recorrido por las principales secciones de ParkShare, explicando brevemente las opciones disponibles y mostrando los flujos relacionados con el segmento al que pertenece el participante.

Posteriormente, el entrevistado podrá explorar la interfaz y responder una serie de preguntas orientadas a evaluar la claridad de la información, facilidad de uso, organización de las opciones, percepción de seguridad y utilidad de las funcionalidades presentadas.

Para la validación se consideran los dos segmentos objetivo definidos para ParkShare:

- **Segmento 1: Conductores en Zonas Urbanas.**
- **Segmento 2: Propietarios de Espacios y Negocios.**

#### Segmento 1: Conductores en Zonas Urbanas

Para los participantes pertenecientes al segmento de conductores se presentará inicialmente el Landing Page de ParkShare, explicando su propuesta de valor y las principales secciones disponibles.

Posteriormente se mostrarán las principales funcionalidades de la Web Application relacionadas con un conductor.

Después de mostrar la solución, se realizarán las siguientes preguntas:

1. Luego de revisar ParkShare, ¿te queda claro cuál es el objetivo de la plataforma?

2. ¿Qué opinas de la forma en la que está organizada la página?

3. ¿Te resultaría fácil encontrar una cochera disponible utilizando esta plataforma?

4. ¿La información mostrada sobre cada cochera te parece suficiente para decidir si utilizarla?

5. ¿Qué información consideras más importante antes de reservar un estacionamiento?

6. ¿El proceso de reserva te parece fácil de comprender?

7. ¿Te resulta clara la sección donde puedes consultar tus reservas?

8. ¿Te parece sencillo encontrar y modificar la información de tu perfil y vehículo?

9. ¿Qué opinas de las opciones de verificación de identidad?

10. ¿Hay alguna sección, botón u opción que te haya resultado confusa?

11. ¿Hay alguna información que consideres que falta en la plataforma?

12. ¿Qué funcionalidad presentada te parece más útil?

13. ¿Qué cambiarías o mejorarías de la aplicación?

14. En una escala del 1 al 5, ¿qué tan fácil consideras que sería utilizar ParkShare?

15. ¿Utilizarías ParkShare si necesitaras encontrar estacionamiento? ¿Por qué?

#### Segmento 2: Propietarios de Espacios y Negocios

Para los participantes pertenecientes al segmento de propietarios se realizará inicialmente un recorrido por el Landing Page, mostrando cómo ParkShare presenta la posibilidad de aprovechar espacios de estacionamiento disponibles para generar ingresos.

Posteriormente se mostrarán las principales opciones de la Web Application relacionadas con la administración de espacios de estacionamiento.

Después del recorrido se realizarán las siguientes preguntas:

1. Luego de revisar ParkShare, ¿te queda claro qué beneficios ofrece la plataforma a un propietario?

2. ¿Qué opinas de la organización de las opciones para administrar una cochera?

3. ¿Te parece fácil identificar dónde publicar un nuevo espacio?

4. ¿Los datos solicitados para registrar una cochera te parecen adecuados?

5. ¿Te parece claro cómo establecer el precio del estacionamiento?

6. ¿Te resulta comprensible cómo indicar los horarios o periodos en los que la cochera estará disponible?

7. ¿Te parece sencillo modificar posteriormente los datos de una cochera?

8. ¿La información mostrada sobre las cocheras publicadas te parece suficiente?

9. ¿La sección de ingresos resulta fácil de comprender?

10. ¿Qué información te gustaría conocer sobre los conductores antes de aceptar una reserva?

11. ¿Las medidas de seguridad y verificación mostradas te generarían confianza para ofrecer tu espacio?

12. ¿Hay alguna opción o sección que te haya resultado confusa?

13. ¿Qué funcionalidad presentada te parece más útil como propietario?

14. ¿Qué elemento añadirías o mejorarías?

15. En una escala del 1 al 5, ¿qué tan fácil consideras que sería administrar una cochera mediante ParkShare?

16. ¿Utilizarías ParkShare para ofrecer un espacio de estacionamiento disponible? ¿Por qué?

### 5.3.2. Registro de Entrevistas

#### Entrevista de Validación 1 — Segmento 1: Conductores en Zonas Urbanas

**Datos del entrevistado**

- **Nombres y apellidos:** Richard Palomino
- **Edad:** 20 años
- **Distrito:** SJL
- **Segmento:** Conductores en Zonas Urbanas
- **Inicio de la entrevista:** 00:00
- **Duración aproximada:** 9 minutos 16 segundos
- **URL del video:** https://youtu.be/ZxhUMCFCTQE?si=ejNBluJLtlklTBX5

<div align="center">
  <img src="../assets/chapter-05/interview-richard.png" alt="Entrevista de validación a Daniel Pinedo Gonzalez">
  <p>
    <i><b>Figura X.</b> Entrevista de validación realizada a Richard Palomino, participante del segmento Conductores en Zonas Urbanas</i>
  </p>
</div>

##### Resumen de la entrevista

Durante la sesión con el segmento de conductores, se presentó el Landing Page de ParkShare, explicando el funcionamiento del proyecto y su calculadora de tarifas. Posteriormente, el entrevistado —Richard Palomino, de 20 años y residente en San Juan de Lurigancho— interactuó con la plataforma revisando el proceso de búsqueda, registro de vehículo y reserva de espacios.

El participante manifestó comprender rápidamente la propuesta de valor de ParkShare y consideró que la navegación resulta ordenada e intuitiva, destacando la búsqueda y reserva en tiempo real mediante mapa o lista como su función más útil.

Respecto a la información de las cocheras, consideró adecuados los datos básicos mostrados (ubicación, precio, horarios y fotos), aunque sugirió detallar el tamaño del espacio (para camionetas), si es techado, las medidas de seguridad (cámaras, vigilancia, rejas) y las valoraciones de otros usuarios.

En cuanto al proceso de reserva y gestión de cuenta, encontró los pasos claros y valoró poder registrar los datos de su vehículo. No obstante, recomendó mostrar un resumen del costo total antes de pagar, separar las reservas por estado (activas, próximas y pasadas), explicar mejor la verificación de identidad y las políticas de cancelación, y añadir secciones de soporte, métodos de pago y preguntas frecuentes.

Como principales oportunidades de mejora, propuso incorporar filtros avanzados (por precio, horario y distancia), un sistema de reseñas, notificaciones de recordatorio, navegación hacia la cochera y la opción de guardar espacios favoritos.

Finalmente, calificó la facilidad de uso con **4.5 de 5** y afirmó que utilizaría ParkShare en zonas congestionadas como Miraflores o San Isidro para ahorrar tiempo, siempre que cuente con buenas reseñas y precios competitivos.

#### Entrevista de Validación 2 — Segmento 1: Conductores en Zonas Urbanas

**Datos del entrevistado**

- **Nombres y apellidos:** Wilson Zapata
- **Edad:** 46 años
- **Distrito:** Breña
- **Segmento:** Conductores en Zonas Urbanas
- **Inicio de la entrevista:** 00:00
- **Duración aproximada:** 24 minutos 52 segundos
- **URL del video:** https://youtu.be/fpRhEHXe7mE

<div align="center">
  <img src="../assets/chapter-05/validation-interview-wilson.png" alt="Entrevista de validación a Wilson Zapata">
  <p>
    <i><b>Figura X.</b> Entrevista de validación realizada a Wilson Zapata, participante del segmento Conductores en Zonas Urbanas</i>
  </p>
</div>

##### Resumen de la entrevista

Durante la sesión con el segmento de conductores, se presentó el Landing Page de ParkShare, explicando el funcionamiento del proyecto y su calculadora de tarifas. Posteriormente, el entrevistado —Wilson Zapata, de 46 años y residente en Breña— interactuó con la plataforma revisando el proceso de búsqueda, registro de vehículo y reserva de espacios.

El participante realizo la observación en ajustar la lista de opciones para seleccionar en tipo de vehículo, ya que no se encuentra la opción de camioneta. Además, sugirió que se pueda visualizar el tamaño del espacio de estacionamiento para poder reservarlo según el tipo de vehículo. Además en la seccion de registrar o actualizar su vehiculo de su perfil recomienda establecer un formato en el campo de la placa de vehiculo con el guion fijado y un límite de caracteres para una placa de vehiculo de acuerdo a las normas del MTC, y que las mayusculas al introducir la placa del vehiculo se encuentren en mayúsculas. Además, en el campo de modelos de vehiculo deberia haber una tabla estándar para los modelos de vehiculos. También recomendó que se pueda visualizar la cantidad de cocheras disponibles en el mapa sin necesidad de reservarlas, para poder elegir la mejor opción según su ubicación y precio. Además que en el mapa digital se muestren los precios diferenciados de las cocheras con un juego de colores para poder diferenciar los precios más económicos de los más caros.

En cuanto al proceso de reserva y gestión de cuenta, encontró los pasos claros y valoró poder registrar los datos de su vehículo. No obstante, recomendó mostrar un resumen del costo total antes de pagar, separar las reservas por estado (activas, próximas y pasadas), explicar mejor la verificación de identidad y las políticas de cancelación, y añadir secciones de soporte, métodos de pago y preguntas frecuentes.

Finalmente, calificó la facilidad de uso con **4 de 5** y afirmó que utilizaría y recomendaria ParkShare diariamente porque frecuentemente usa este tipo de servicios si levantamos las observaciones clave como mostrar en el mapa la cantidad de cocheras disponibles sin reservar en una posicion del mapa.

---

#### Entrevista de Validación 1 — Segmento 2: Propietarios de Espacios y Negocios

**Datos del entrevistado**

- **Nombres y apellidos:** Daniel Pinedo Gonzalez
- **Edad:** 21 años
- **Distrito:** Ventanilla
- **Segmento:** Propietarios de Espacios y Negocios
- **Inicio de la entrevista:** 00:00
- **Duración aproximada:** 8 minutos 30 segundos
- **URL del video:** https://www.youtube.com/watch?v=lqYY3AHs86Y

<div align="center">
  <img src="../assets/chapter-05/interview-daniel.png" alt="Entrevista de validación a Daniel Pinedo Gonzalez">
  <p>
    <i><b>Figura X.</b> Entrevista de validación realizada a Daniel Pinedo Gonzalez, participante del segmento Propietarios de Espacios y Negocios.</i>
  </p>
</div>

##### Resumen de la entrevista

Durante la sesión se presentó inicialmente el Landing Page de ParkShare, explicando la propuesta de valor de la plataforma para conductores y propietarios. Posteriormente se realizó un recorrido por la Web Application desde la perspectiva del propietario, mostrando el dashboard, la administración de cocheras, el formulario para publicar un nuevo espacio y la sección destinada a ingresos y transferencias.

El entrevistado manifestó comprender con facilidad la propuesta de ParkShare y consideró útil la posibilidad de publicar espacios disponibles para generar ingresos adicionales. Asimismo, indicó que la organización de las opciones dentro de la plataforma resulta ordenada y que las principales funcionalidades pueden identificarse con relativa facilidad después de un breve recorrido.

Respecto al proceso de publicación de una cochera, consideró adecuados los datos solicitados, especialmente la dirección, tarifa, características, horarios y fotografías. También señaló que la configuración de la tarifa y de los periodos de disponibilidad resulta sencilla de comprender.

En relación con la administración de los espacios publicados, el participante consideró que la información disponible es suficiente, aunque sugirió mostrar de manera más visible la cantidad de reservas realizadas en cada cochera.

La sección de ingresos también fue percibida positivamente debido a la separación entre balance y transacciones, así como a la posibilidad de solicitar transferencias desde la misma plataforma.

En cuanto a seguridad, el entrevistado manifestó que sería importante conocer información del conductor como su nombre, estado de verificación, calificación y datos básicos del vehículo. Asimismo, señaló que los mecanismos de verificación tanto para conductores como para propietarios incrementarían su confianza al momento de ofrecer un espacio.

Como principal oportunidad de mejora, propuso incorporar estadísticas más detalladas para cada cochera, como los horarios con mayor cantidad de reservas y los ingresos generados individualmente por cada espacio.

Finalmente, calificó la facilidad de administración de una cochera con **4 de 5** y afirmó que utilizaría ParkShare para ofrecer un espacio disponible, especialmente como una alternativa para aprovechar una cochera que permanece vacía durante determinadas horas y generar ingresos adicionales.

#### Entrevista de Validación 2 — Segmento 2: Propietarios de Espacios y Negocios

**Datos del entrevistado**

- **Nombres y apellidos:** Jilbert Rivera
- **Edad:** 50 años
- **Distrito:** Jesús María
- **Segmento:** Propietarios de Espacios y Negocios
- **Inicio de la entrevista:** 00:00
- **Duración aproximada:** 14 minutos 10 segundos
- **URL del video:** https://youtu.be/kjyZiVDKnZY

<div align="center">
  <img src="../assets/chapter-05/validation-interview-jilbert.png" alt="Entrevista de validación a Jilbert Rivera">
  <p>
    <i><b>Figura X.</b> Entrevista de validación realizada a Jilbert Rivera, participante del segmento Propietarios de Espacios y Negocios.</i>
  </p>
</div>

##### Resumen de la entrevista

Durante la sesión se presentó inicialmente el Landing Page de ParkShare, explicando la propuesta de valor de la plataforma para conductores y propietarios. Posteriormente se realizó un recorrido por la Web Application desde la perspectiva del propietario, mostrando el dashboard, la administración de cocheras, el formulario para publicar un nuevo espacio y la sección destinada a ingresos y transferencias.

Entre sus observaciones el entrevistado indicó que la información mostrada en el dashboard es clara pero que en la organización de las opciones para administrar una cochera consideremos realizar mayor contraste entre las opciones para editar la tarifa del uso de la cochera por hora y cambiar de horarios o asignarle a un solo boton de editar el poder modificar todos los campos del registro de una cochera. Asimismo, consideró adecuado el proceso de publicación de un nuevo espacio, destacando la importancia de incluir fotografías y detalles sobre las características del estacionamiento.

La sección de ingresos también fue percibida positivamente debido a la separación entre balance y transacciones, así como a la posibilidad de solicitar transferencias desde la misma plataforma.

Finalmente, calificó la facilidad de administración de una cochera con 4 de 5 y afirmó que utilizaría ParkShare como una alternativa para aprovechar una cochera que permanece vacía durante determinadas horas y generar ingresos adicionales.

---

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se realizaron actividades orientadas a la consolidación del despliegue de los productos digitales de ParkShare, manteniendo la infraestructura establecida durante los incrementos anteriores e incorporando las nuevas funcionalidades correspondientes al sistema de autenticación, gestión de usuarios y vinculación de perfiles.

La arquitectura de despliegue mantiene una separación entre el Landing Page, la Web Application y los Web Services, permitiendo que cada producto sea administrado desde su respectivo repositorio y entorno de ejecución.

La configuración de despliegue correspondiente a ParkShare se presenta a continuación:

| Product              | Technology             | Deployment Platform            | Status                               |
| -------------------- | ---------------------- | ------------------------------ | ------------------------------------ |
| Landing Page         | HTML, CSS y JavaScript | GitHub Pages                   | Desplegado en incrementos anteriores |
| Web Application      | Angular                | GitHub Pages y GitHub Actions  | Despliegue actualizado               |
| RESTful Web Services | Spring Boot y Java 21  | Render                         | Servicios accesibles                 |
| Database             | PostgreSQL             | Integrada con los Web Services | Configurada                          |

##### Landing Page Deployment

El Landing Page de ParkShare mantiene el despliegue realizado durante los incrementos anteriores mediante GitHub Pages.

Este producto constituye el punto de presentación de la propuesta de valor de ParkShare, proporcionando información relacionada con las funcionalidades disponibles para conductores y propietarios de espacios de estacionamiento.

Repositorio:

[landing-page-ParkShare](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare)

Producto desplegado:

[ParkShare Landing Page](https://1asi0729-7793-parkshare.github.io/landing-page-ParkShare/)

<div align="center">

![Landing Page Deployment](../assets/chapter-05/deployment-landing-page.png)

_Evidencia del Landing Page desplegado mediante GitHub Pages, correspondiente al incremento anterior. Fuente: elaboración propia._

</div>

Durante el Sprint 4 no se identificaron modificaciones adicionales en el código fuente del Landing Page, por lo que se mantiene la versión publicada durante los incrementos anteriores.

##### Web Application Deployment

La Web Application de ParkShare se encuentra desplegada mediante GitHub Pages, utilizando un proceso automatizado de construcción y publicación mediante GitHub Actions.

Repositorio:

[ParkShare-frontend](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend)

Producto desplegado:

[ParkShare Web Application](https://1asi0729-7793-parkshare.github.io/ParkShare-frontend/)

Durante el Sprint 4 se incorporaron funcionalidades relacionadas con el registro de usuarios, inicio de sesión, gestión de sesiones, visualización de la cuenta autenticada y utilización de los perfiles asociados a cada usuario.

Estas modificaciones fueron incorporadas en la rama main del repositorio, activando el proceso automatizado de construcción y despliegue de la aplicación.

##### Continuous Integration and Deployment

El proceso automatizado de despliegue se encuentra definido en el archivo `.github/workflows/deploy.yml` del repositorio ParkShare-frontend.

[Deployment Workflow Configuration](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/blob/main/.github/workflows/deploy.yml)

El workflow denominado Deploy to GitHub Pages se ejecuta automáticamente ante cambios en la rama main y contempla las siguientes actividades:

1. Obtención del código fuente mediante actions/checkout.
2. Configuración del entorno de Node.js 22.
3. Instalación de las dependencias mediante npm ci.
4. Construcción de la aplicación Angular utilizando la configuración de producción.
5. Configuración del mecanismo de navegación SPA para GitHub Pages.
6. Generación y publicación del artefacto de despliegue.
7. Despliegue de la aplicación en el environment github-pages.

El comando utilizado para generar la versión de producción es:

```bash
npx ng build --configuration production --base-href /ParkShare-frontend/
```

Asimismo, se utiliza un archivo 404.html generado a partir del archivo index.html para facilitar la navegación mediante las rutas definidas en Angular.

```bash
cp dist/parkshare/browser/index.html dist/parkshare/browser/404.html
```

La publicación del artefacto generado se realiza mediante actions/deploy-pages@v4.

##### Sprint 4 Deployment Result

Como evidencia del despliegue correspondiente al Sprint 4, se identificó una ejecución satisfactoria del workflow Deploy to GitHub Pages realizada el 1 de diciembre de 2026.

| Attribute              | Value                  |
| ---------------------- | ---------------------- |
| Repository             | ParkShare-frontend     |
| Workflow               | Deploy to GitHub Pages |
| Branch                 | main                   |
| Commit ID              | 86ca805                |
| Workflow Run ID        | 46707002673            |
| Execution Date         | 01/12/2026             |
| Status                 | Completed              |
| Conclusion             | Success                |
| Deployment Environment | github-pages           |

La ejecución corresponde al commit:

[86ca805 - Use the signed-in account profile instead of fixed demo ids](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commit/86ca805)

El registro del proceso automatizado se encuentra disponible en:

[GitHub Actions - Sprint 4 Deployment Run](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/actions/runs/46707002673)

El resultado satisfactorio del workflow constituye evidencia de la construcción y publicación del frontend correspondiente a las modificaciones de autenticación y gestión de usuarios incorporadas durante este incremento.

Como evidencia complementaria de la ejecución de la Web Application, se presentan las interfaces de autenticación incorporadas durante el Sprint 4.

<div align="center">

![Deployed Web Application Authentication](../assets/chapter-05/sprint-4/sign-in.png)

_Interfaz de autenticación correspondiente al incremento del Sprint 4. Fuente: elaboración propia._

</div>

<div align="center">

![Deployed Driver Application](../assets/chapter-05/sprint-4/driver-home.png)

_Interfaz de la Web Application correspondiente a una cuenta autenticada con rol de conductor. Fuente: elaboración propia._

</div>

##### RESTful Web Services Deployment

Los Web Services de ParkShare mantienen la infraestructura de despliegue establecida durante el Sprint 3, utilizando Spring Boot, Java 21, Docker y Render.

Repositorio:

[ParkShare-Platform](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform)

URL base de los Web Services:

`https://parkshare-platform.onrender.com/api/v1`

Documentación de los servicios desplegados:

[ParkShare Platform API - Swagger UI](https://parkshare-platform.onrender.com/swagger-ui/index.html)

La configuración de construcción mediante Docker se encuentra disponible en:

[ParkShare Platform - Dockerfile](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/blob/main/Dockerfile)

La infraestructura establecida permite construir la aplicación mediante Maven y ejecutar el archivo JAR generado utilizando un entorno Java 21.

Durante el Sprint 4 se incorporaron modificaciones en el backend relacionadas con los siguientes aspectos:

- Vinculación de las cuentas de usuario con sus respectivos perfiles.
- Incorporación de roles y profileId en las respuestas de autenticación.
- Creación automática de perfiles durante el registro de usuarios.
- Creación de registros de documentos de identidad asociados a las cuentas.

La disponibilidad de los servicios actualizados se encuentra respaldada por las pruebas realizadas mediante Swagger UI, documentadas en el apartado 5.2.4.6.

En particular, las respuestas obtenidas durante las operaciones de registro y autenticación permiten identificar la disponibilidad de los servicios REST correspondientes a los avances del Sprint 4.

| HTTP Method | Endpoint         | Observed HTTP Status |
| ----------- | ---------------- | -------------------- |
| POST        | `/api/v1/users`  | 201 Created          |
| POST        | `/api/v1/users`  | 409 Conflict         |
| POST        | `/api/v1/tokens` | 200 OK               |
| POST        | `/api/v1/tokens` | 401 Unauthorized     |

Estos resultados corresponden a solicitudes realizadas contra el backend desplegado mediante Render, incluyendo escenarios satisfactorios y respuestas de validación ante datos incorrectos.

<div align="center">

![Deployed Web Services Execution](../assets/chapter-05/sprint-4/swagger-sign-up-1.png)

_Respuesta HTTP 201 obtenida mediante la ejecución del servicio de registro de usuarios desplegado en Render. Fuente: elaboración propia._

</div>

##### Database Configuration

Los Web Services mantienen la configuración de persistencia mediante PostgreSQL establecida durante los incrementos anteriores.

La configuración de conexión contempla el uso de variables de entorno para administrar los parámetros correspondientes a la base de datos y las credenciales de conexión.

Esta separación permite gestionar los parámetros de infraestructura sin incorporar directamente los valores sensibles dentro del código fuente de la aplicación.

La ejecución satisfactoria del registro de usuarios y su posterior autenticación proporciona evidencia funcional de la conservación de la información correspondiente a la cuenta creada.

##### Deployment Architecture

La arquitectura de despliegue de ParkShare mantiene los siguientes componentes:

- Landing Page publicado mediante GitHub Pages.
- Web Application Angular publicada mediante GitHub Pages.
- GitHub Actions para la construcción y despliegue automatizado del frontend.
- RESTful Web Services desarrollados con Spring Boot y desplegados mediante Render.
- PostgreSQL como sistema de persistencia configurado para los Web Services.
- Comunicación entre la Web Application y el backend mediante solicitudes HTTPS.

La separación de los componentes permite mantener ciclos de desarrollo y actualización independientes, facilitando la evolución de los diferentes productos digitales de ParkShare.

##### Final Deployment URLs

A continuación, se presentan los enlaces correspondientes a los productos digitales y las principales evidencias de despliegue del proyecto.

| Resource                     | URL                                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Landing Page                 | [ParkShare Landing Page](https://1asi0729-7793-parkshare.github.io/landing-page-ParkShare/)                  |
| Web Application              | [ParkShare Web Application](https://1asi0729-7793-parkshare.github.io/ParkShare-frontend/)                   |
| Web Services Base URL        | [ParkShare Platform API](https://parkshare-platform.onrender.com/api/v1)                                     |
| OpenAPI Documentation        | [Swagger UI](https://parkshare-platform.onrender.com/swagger-ui/index.html)                                  |
| Frontend Deployment Evidence | [GitHub Actions Run](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/actions/runs/46707002673) |
| GitHub Organization          | [ParkShare Repositories](https://github.com/orgs/1ASI0729-7793-ParkShare/repositories)                       |

##### Deployment Summary

Como resultado del Sprint 4, se dispone de evidencias de actualización del despliegue de la Web Application y de ejecución de los servicios REST correspondientes al registro y autenticación de usuarios.

El proceso automatizado de GitHub Actions permitió construir y publicar el incremento del frontend, mientras que la ejecución de solicitudes HTTP mediante Swagger UI permitió documentar la disponibilidad de los servicios de autenticación y gestión de usuarios en el backend desplegado.

La infraestructura utilizada proporciona una base para mantener la disponibilidad de los productos digitales de ParkShare y facilitar la incorporación de futuras actualizaciones.

Las evidencias presentadas corresponden al alcance funcional verificado durante el Sprint 4 y complementan las actividades de desarrollo, ejecución y documentación de servicios realizadas para la Release Review.

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, el equipo orientó sus actividades colaborativas hacia la consolidación de la versión final de ParkShare, considerando la implementación de nuevas funcionalidades, la revisión de los artefactos del proyecto, la validación de los productos digitales y la preparación de los entregables correspondientes a la Release Review.

Para el seguimiento de las actividades se utilizaron los repositorios oficiales de GitHub y el tablero de gestión de tareas establecido en Trello. Asimismo, la planificación del Sprint contempló la coordinación de los integrantes mediante reuniones virtuales en Discord.

La organización del trabajo consideró los diferentes frentes establecidos en la sección Aspect Leaders and Collaborators, incluyendo IAM & Profile, Frontend Integration, Requirements & Architecture, Validation & Deployment y Final Documentation.

##### Source Code Management and Collaboration

Durante este incremento se mantuvo el uso de GitHub como plataforma de gestión del código fuente y documentación del proyecto.

Los principales repositorios utilizados fueron:

- [ParkShare-Platform](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform): implementación de los Web Services.
- [ParkShare-frontend](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend): implementación de la Web Application.
- [landing-page-ParkShare](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare): implementación y actualización del Landing Page.
- [ParkShare-Project-Report](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report): documentación técnica y académica del proyecto.

Las contribuciones de implementación identificadas durante el Sprint 4 se encuentran registradas en las ramas main de los repositorios de software, mientras que las actualizaciones correspondientes al informe se consolidaron en la rama develop.

Para facilitar la identificación de las modificaciones realizadas se utilizaron mensajes descriptivos de commits, incluyendo convenciones como feat, refactor, fix y docs.

##### Collaborative Integration Evidence

Como parte de las actividades de integración del informe, se identificó una operación de merge destinada a resolver conflictos generados durante la actualización simultánea del Capítulo V.

La evidencia correspondiente se encuentra registrada en el commit:

[6e78536 - Resolve Conflict in Chapter 05 and Add Sprint 4 Backlog Image](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commit/6e78536).

Esta actividad permitió consolidar las modificaciones realizadas por diferentes integrantes del equipo en el mismo documento, manteniendo las secciones del Sprint 4 y sus respectivas evidencias.

Asimismo, las contribuciones realizadas en el repositorio de la Web Application activaron el proceso automatizado de construcción y despliegue mediante GitHub Actions.

La ejecución satisfactoria correspondiente al Sprint 4 se encuentra disponible en:

[Deploy to GitHub Pages - Workflow Run 46707002673](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/actions/runs/46707002673).

##### Collaboration Traceability

| Work Area                           | Contributors identified | Main Evidence                                                | Result                                                                         |
| ----------------------------------- | ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| IAM & Profile                       | F4bris                  | Commits 93f538a, 99dcdfd y 089bb71                           | Actualización de los Web Services de autenticación y perfiles.                 |
| Frontend Integration                | F4bris                  | Commits 9d6694e, 71d72da y 86ca805                           | Integración de las funcionalidades de autenticación en la Web Application.     |
| Requirements & Architecture         | u20241d945              | Commits e5cfa77, 0dc9207, 0ba9ce9 y da58156                  | Actualización de requerimientos, trazabilidad y documentación de arquitectura. |
| Validation & Deployment             | u20241d945, F4bris      | Commits 7d9a440, 7f724a4 y 11e1ee0; Workflow Run 46707002673 | Documentación de evidencias de ejecución, servicios REST y despliegue.         |
| Final Documentation                 | Daroh19, u20241d945     | Historial de commits del Project Report                      | Consolidación de los apartados correspondientes al Sprint 4.                   |
| Landing Page & Audiovisual Material | OscarCheca              | Commit 058954b                                               | Incorporación del video About-the-Team en el Landing Page.                     |

La matriz presenta las contribuciones que cuentan con referencias identificables en los repositorios consultados.

##### Task Management Evidence

Para el seguimiento de las actividades correspondientes al Sprint 4 se utilizó el tablero de Trello denominado ParkShare – Sprint Backlog 4.

El tablero permite organizar las tareas de acuerdo con los estados To-Do, In Progress, To Review y Done, facilitando la identificación de las actividades de implementación, documentación, validación y preparación de los entregables finales.

[ParkShare – Sprint Backlog 4](https://trello.com/b/bySQh4bX/parkshare-sprint-backlog-4)

La evidencia gráfica del tablero y la matriz de trazabilidad de las tareas se encuentran documentadas en el apartado 5.2.4.3 Sprint Backlog 4.

##### GitHub Collaboration Evidence

Como complemento de las métricas específicas del Sprint 4, se recopilaron evidencias gráficas mediante la sección Contributors de GitHub Insights.

Esta herramienta permite visualizar la distribución de las contribuciones de los integrantes, los commits registrados y su evolución durante el periodo seleccionado.

Las siguientes evidencias corresponden a las estadísticas acumuladas de las ramas main de los repositorios oficiales, excluyendo los commits de merge.

###### Web Services Collaboration Evidence

<div align="center">

![Backend Contributors](../assets/chapter-05/sprint-4/backend-contributors.png)

_Estadísticas de contribución de los integrantes en el repositorio ParkShare-Platform mediante GitHub Insights. Fuente: elaboración propia._

</div>

En el repositorio correspondiente a los Web Services se identifican contribuciones de los cinco integrantes del equipo, con un total de 57 commits reflejados en la evidencia recopilada.

Las contribuciones corresponden al desarrollo de los servicios REST, la implementación de los bounded contexts, la integración de funcionalidades y las actualizaciones realizadas durante el ciclo de vida del backend.

###### Web Application Collaboration Evidence

<div align="center">

![Frontend Contributors](../assets/chapter-05/sprint-4/frontend-contributors.png)

_Estadísticas de contribución de los integrantes en el repositorio ParkShare-frontend mediante GitHub Insights. Fuente: elaboración propia._

</div>

En el repositorio correspondiente a la Web Application se identifican 134 commits acumulados, distribuidos entre los cinco integrantes del equipo.

Estas contribuciones corresponden al desarrollo de las interfaces de usuario, implementación de los bounded contexts del frontend, integración con los Web Services y mejoras funcionales realizadas durante los diferentes incrementos.

###### Landing Page Collaboration Evidence

<div align="center">

![Landing Page Contributors](../assets/chapter-05/sprint-4/landing-contributors.png)

_Estadísticas de contribución de los integrantes en el repositorio landing-page-ParkShare mediante GitHub Insights. Fuente: elaboración propia._

</div>

La evidencia correspondiente al Landing Page presenta un total de 28 commits acumulados entre los integrantes del equipo.

Estas contribuciones se relacionan con la implementación de la estructura del sitio, estilos visuales, secciones informativas, internacionalización y materiales audiovisuales destinados a comunicar la propuesta de valor de ParkShare.

###### Project Report Collaboration Evidence

<div align="center">

![Project Report Contributors](../assets/chapter-05/sprint-4/report-contributors.png)

_Estadísticas de contribución de los integrantes en el repositorio ParkShare-Project-Report mediante GitHub Insights. Fuente: elaboración propia._

</div>

Las estadísticas correspondientes al informe presentan 75 commits acumulados en la rama main, de acuerdo con la evidencia recopilada.

Debido a que las actualizaciones correspondientes a la TB2 se encuentran registradas principalmente en la rama develop, estas contribuciones recientes se documentan de manera complementaria mediante el historial de commits presentado en la sección Team Contribution Metrics.

###### Accumulated Contribution Metrics

A continuación, se presentan las contribuciones acumuladas de los integrantes según las estadísticas visualizadas mediante GitHub Insights.

| GitHub Username | Web Services | Web Application | Landing Page | Project Report |   Total |
| --------------- | -----------: | --------------: | -----------: | -------------: | ------: |
| F4bris          |           17 |              37 |            2 |             14 |      70 |
| OscarCheca      |           20 |              34 |            7 |             19 |      80 |
| u20241d945      |            4 |              10 |            1 |             12 |      27 |
| Daroh19         |            7 |               3 |            1 |             20 |      31 |
| BeyaminUv       |            9 |              50 |           17 |             10 |      86 |
| **Total**       |       **57** |         **134** |       **28** |         **75** | **294** |

Las estadísticas presentadas corresponden al periodo seleccionado en GitHub Insights y consideran las contribuciones incorporadas en las ramas main de los repositorios, excluyendo los commits de merge.

Estas métricas complementan las estadísticas específicas del Sprint 4, proporcionando una perspectiva acumulada de las contribuciones realizadas durante el desarrollo del proyecto.

Debido a las diferencias entre las ramas y los periodos analizados, los valores correspondientes a GitHub Insights y al historial específico del Sprint 4 no deben sumarse directamente.

##### Collaboration Reference Links

Los historiales de contribuciones correspondientes a los repositorios del proyecto se encuentran disponibles en los siguientes enlaces:

| Repository               | Commit History                                                                                  | Contributors                                                                                            |
| ------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| ParkShare-Platform       | [Commits](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/commits/main/)          | [Contributors](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Platform/graphs/contributors)       |
| ParkShare-frontend       | [Commits](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/commits/main/)          | [Contributors](https://github.com/1ASI0729-7793-ParkShare/ParkShare-frontend/graphs/contributors)       |
| landing-page-ParkShare   | [Commits](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare/commits/main/)      | [Contributors](https://github.com/1ASI0729-7793-ParkShare/landing-page-ParkShare/graphs/contributors)   |
| ParkShare-Project-Report | [Commits](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/commits/develop/) | [Contributors](https://github.com/1ASI0729-7793-ParkShare/ParkShare-Project-Report/graphs/contributors) |

Las estadísticas acumuladas de GitHub complementan la información correspondiente al historial de commits, permitiendo visualizar las contribuciones realizadas durante el ciclo de vida del proyecto.

##### Team Collaboration Summary

Durante el Sprint 4, las actividades registradas se concentraron en la consolidación funcional de ParkShare y la preparación de la documentación correspondiente a la entrega final.

La implementación de las funcionalidades de autenticación y gestión de usuarios, junto con la actualización de los artefactos técnicos y las evidencias de validación, permitió documentar la evolución del producto y establecer una mayor relación entre los requerimientos, las decisiones de arquitectura y los resultados de implementación.

El uso de GitHub, Trello y los mecanismos de coordinación del equipo facilitó el seguimiento de las actividades y la integración de las contribuciones realizadas durante este incremento.

Asimismo, las estadísticas acumuladas permiten identificar la participación de los integrantes en los diferentes productos digitales desarrollados durante el ciclo de vida de ParkShare.

Finalmente, las evidencias de colaboración obtenidas complementan el registro de participación individual de los integrantes y proporcionan información verificable para la evaluación correspondiente a la Release Review.

### 5.3.3. Evaluaciones según heurísticas

**Escala utilizada (criterio de evaluación):**

- 1 = Cumplimiento muy bajo (requiere rediseño)
- 2 = Cumplimiento bajo (requiere correcciones mayores)
- 3 = Cumplimiento aceptable (requiere mejoras)
- 4 = Cumplimiento bueno (ajustes menores)
- 5 = Cumplimiento completo (sin observaciones críticas)

| Heurística                    | Hallazgo principal                                  | Evidencia observada                                        | Puntaje (1-5) |
| :---------------------------- | :-------------------------------------------------- | :--------------------------------------------------------- | :-----------: |
| Relación sistema–mundo real   | Terminología alineada al negocio de cocheras        | Entrevistados comprenden módulos sin capacitación previa   |       5       |
| Consistencia y estándares     | Coherencia visual entre landing y web app           | Design system uniforme en colores, tipografía y navegación |       5       |
| Flexibilidad y eficiencia     | Dashboard accesible desde navegador sin instalación | Acceso desde Chrome en desktop y móvil                     |       4       |
| Diseño estético y minimalista | Interfaz limpia orientada a datos operativos        | Entrevistados no reportan sobrecarga visual                |       5       |

## 5.4. Video About-the-Product

El Video About-the-Product de **ParkShare** presenta qué es la plataforma, cómo funciona nuestro modelo de negocio y qué puede hacer cada usuario dentro de la aplicación web. El video se construyó a partir de la versión final del frontend, mostrando las pantallas reales del producto ya funcional, conectadas al backend desplegado.

### Público objetivo

El video está dirigido a dos segmentos:

1. **Visitantes del Landing Page**, que quieren entender el modelo de negocio de ParkShare y conocer las características principales del producto antes de registrarse: una plataforma que conecta a **propietarios con cocheras disponibles** con **conductores que necesitan estacionar** en Lima, Perú.
2. **Usuarios de la aplicación** (conductores y propietarios), que quieren aprender a realizar las tareas de cada rol: buscar y reservar una cochera, publicar y administrar espacios, cobrar ingresos, reportar incidencias o pedir ayuda rápida en caso de emergencia.

### Tono de comunicación

El video mantiene el mismo tono que nuestro producto: **cercano, claro y directo**. Se habla al usuario de "tú", se evita el lenguaje técnico y cada función se explica con una acción concreta ("busca una cochera cerca de ti", "publica tu espacio", "transfiere tus ingresos a tu banco"). Los textos en pantalla coinciden con los de la interfaz, que está disponible en **español e inglés**, de forma que lo que el espectador ve en el video es exactamente lo que encontrará al usar la aplicación.

### Contenido del video

| Momento           | Contenido                                                                                                                                                                                                           | Pantalla mostrada                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Introducción      | Qué es ParkShare y qué problema resuelve: conductores sin dónde estacionar y propietarios con espacios sin uso.                                                                                                     | Pantalla principal y selector de rol (Conductor / Propietario) |
| Modelo de negocio | El propietario publica su cochera y fija su tarifa por hora; el conductor reserva y paga por el tiempo usado. ParkShare cobra una **tarifa por servicio del 10%** sobre cada cobro.                                 | Tarifa por hora y detalle de cobros                            |
| Rol Conductor     | Buscar cocheras en el mapa, ver sus características, reservar, seguir la reserva activa, consultar el historial, calificar al propietario y gestionar su perfil, vehículo y documentos verificados.                 | Buscar cochera, Mi reserva, Historial, Mi perfil               |
| Rol Propietario   | Ver el panel con ingresos y reservas, aceptar o rechazar solicitudes, publicar y editar cocheras (horario, tarifa, pausar publicación) y revisar los ingresos acumulados con la opción de transferirlos a su banco. | Dashboard, Solicitudes, Mis cocheras, Mis ingresos             |
| Seguridad         | Reporte de incidencias con foto y ubicación, y botón de **emergencia SOS** (incendio, robo, accidente u otro) que comparte la ubicación del propietario.                                                            | Incidencias y Emergencia SOS                                   |
| Cierre            | Invitación a probar la plataforma y enlace al Landing Page.                                                                                                                                                         | Pantalla de cierre con el logo de ParkShare                    |

### Testimonio de un usuario validado

> _"Antes me costaba publicitar mi cochera y tener un seguimiento de mis ingresos sin tener que hacer un conteo manual diariamente, cuando descubrí ParkShare me encantó el diseño tan simple de la interfaz y la facilidad con la que se pueden acceder a las funciones, gracias a ParkShare ahora puedo tener un seguimiento de mis ingresos con exactitud y también hacer un análisis de mis ganancias durante la semana o el mes."_
>
> — **Jilbert Rivera**, Propietario de una cochera, participante de las entrevistas de validación

### Datos de publicación

| Elemento                                               | Detalle                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Duración (timing)**                                  | 04:06                                                                                                                                                                                                                                                                                                                                                         |
| **Versión en Microsoft Stream**                        | [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202113310_upc_edu_pe/IQDJPErLZyVjQalCjndhOg0wAceyBGE5uWrxyyasJBYWUlI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pOpjFx) |
| **Versión en YouTube** (incrustada en el Landing Page) | [Ver video en YouTube](https://www.youtube.com/watch?v=CDJ3CpESB9U)                                                                                                                                                                                                                                                                                           |
| **Screenshot**                                         | ver imagen siguiente                                                                                                                                                                                                                                                                                                                                          |

![Screenshot del Video About-the-Product de ParkShare](../report/assets/product-parkshared.png)

_Figura: captura del Video en Youtube en About-the-Product de ParkShare._
