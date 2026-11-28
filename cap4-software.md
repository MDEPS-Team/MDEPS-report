<div style="page-break-before: always;"></div>

# IV Product Implementation, Validation & Deployment

## 4.1. Software Configuration Management
<a id="5-1-software-configuration-management"></a>


### 4.1.1. Software Development Environment Configuration
<a id="5-1-1-software-development-environment-configuration"></a>

A continuación, se listan las herramientas, tecnologías y estándares adoptados por el equipo para el desarrollo colaborativo, diseño, implementación y despliegue de los diferentes componentes del sistema:

| Actividad | Herramienta / Guía | Propósito | Tipo de acceso / Ruta |
| ----------------------- | ----------------------- | ----------------------- | ----------------------- |
| Project Management | Trello | Seguimiento del Product Backlog, tareas y planificación de sprints. | SaaS – [https://trello.com/](https://trello.com/) |
| Requirements Management | Gherkin Conventions | Escritura legible de requisitos y criterios de aceptación mediante la estructura Given/When/Then. | [https://cucumber.io/docs/gherkin/](https://cucumber.io/docs/gherkin/) |
| Product UX/UI Design | Figma | Elaboración de prototipos, interfaces y diseños de la solución. | SaaS – [https://www.figma.com/](https://www.figma.com/) |
| Landing Page Development | HTML, CSS, JavaScript y Vue.js | Construcción de la interfaz web responsive del producto. | [https://vuejs.org/guide/introduction.html](https://vuejs.org/guide/introduction.html) |
| Android Mobile Application Development | Android Studio, Kotlin y Jetpack Compose | Desarrollo de la aplicación móvil nativa para Android y construcción de sus interfaces de usuario. | [https://developer.android.com/studio](https://developer.android.com/studio) |
| Flutter Mobile Application Development | Flutter SDK y Dart | Desarrollo de la versión multiplataforma de la aplicación móvil. | [https://flutter.dev/](https://flutter.dev/) / [https://dart.dev/](https://dart.dev/) |
| Backend & RESTful API Development | ASP.NET Core y C# | Implementación de los servicios web RESTful y la lógica del backend. | [https://learn.microsoft.com/en-us/aspnet/core/](https://learn.microsoft.com/en-us/aspnet/core/) |
| Database Management | MySQL | Almacenamiento y gestión de los datos utilizados por el sistema. | [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/) |
| User Personas, Empathy Journey Mapping & Impact Mapping | UXPressia | Elaboración de mapas de experiencia del usuario, personas y mapas de impacto. | [https://uxpressia.com/](https://uxpressia.com/) |
| Class Diagram and Database Diagram | Lucidchart | Organización y modelado de las clases, entidades y estructuras de datos del proyecto. | [https://www.lucidchart.com/](https://www.lucidchart.com/) |
| Code Standards | Google HTML/CSS Style Guide, Vue Style Guide, Kotlin Coding Conventions, Dart Effective Dart, Microsoft C# Coding Conventions y Gherkin Conventions | Aplicación de buenas prácticas y convenciones de nomenclatura y programación en los diferentes componentes del sistema. | [Kotlin](https://kotlinlang.org/docs/coding-conventions.html) / [Dart](https://dart.dev/effective-dart) / [C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) |
| Version Control | Git y GitHub | Control de versiones, gestión de ramas y colaboración en los repositorios del proyecto. | [https://github.com/](https://github.com/) |
| Integrated Development Environments | Android Studio y Visual Studio Code | Edición, desarrollo y mantenimiento del código fuente de las aplicaciones y demás componentes del sistema. | [Android Studio](https://developer.android.com/studio) / [Visual Studio Code](https://code.visualstudio.com/) |
| Software Deployment | GitHub Pages, Railway y Render | Despliegue y publicación de los componentes web y servicios backend en entornos accesibles mediante internet. | [GitHub Pages](https://pages.github.com/) / [Railway](https://railway.app/) / [Render](https://render.com/) |
| EventStorming | Miro | Herramienta colaborativa utilizada para modelar procesos, eventos y conceptos del dominio del negocio. | [https://miro.com/](https://miro.com/) |

### 4.1.2. Source Code Management
<a id="5-1-2-source-code-management"></a>

Para la gestión del código fuente del proyecto, el equipo utiliza Git como sistema de control de versiones y GitHub como plataforma central para el almacenamiento, seguimiento y colaboración en los diferentes componentes del sistema.

Se adoptó una estrategia de ramificación basada en una versión simplificada de **Git Flow**, organizada mediante las siguientes ramas:

- **main:** contiene la versión estable del proyecto, donde se integran los cambios que han sido revisados y validados por el equipo.
- **develop:** funciona como rama de integración, donde se reúnen los avances desarrollados antes de incorporarlos a la versión estable.
- **feature/***: ramas destinadas al desarrollo independiente de funcionalidades, mejoras o apartados específicos del proyecto. Cada integrante puede trabajar en sus respectivos cambios sin afectar directamente las demás ramas.

Una vez finalizados los cambios, estos se integran progresivamente mediante las ramas correspondientes, permitiendo mantener un desarrollo organizado y facilitar la revisión de las modificaciones antes de su incorporación a la versión estable.

### URL de los Repositorios

- **Organización:** https://github.com/MDEPS-Team
- **Reporte:** https://github.com/MDEPS-Team/MDEPS-report
- **Landing Page:** https://github.com/MDEPS-Team/MDEPS-Landing-page
- **Backend:** https://github.com/MDEPS-Team/MDEPS-Back-End
- **Aplicación móvil Flutter:** https://github.com/MDEPS-Team/MDEPS-flutter
- **Aplicación móvil Android:** https://github.com/MDEPS-Team/MDEPS-Front-End

### Versionado Semántico

Se aplicará el esquema de **Semantic Versioning 2.0.0**, con el siguiente formato:

- **MAJOR:** incompatibilidades en la API.
- **MINOR:** nuevas funcionalidades sin romper compatibilidad.
- **PATCH:** correcciones de errores menores y ajustes sin afectar funcionalidades.

*Ejemplo de versión:* `v1.3.4`

### Convenciones de Commits

Se utilizará el estándar de **Conventional Commits** para la redacción de los mensajes de commit, permitiendo identificar claramente el propósito de cada modificación y mantener un historial organizado del desarrollo.

**Ejemplos:**

- `feat: add project creation form`
- `fix: resolve error in task assignment module`
- `docs: update user stories and diagrams`
- `chore: update dependencies`

### 4.1.3. Source Code Style Guide & Conventions

<a id="5-1-3-source-code-style-guide-conventions"></a>

El código desarrollado por los miembros del equipo debe estar redactado
en inglés, incluyendo nombres de variables, funciones, clases, métodos,
archivos y comentarios. Se establecen las siguientes convenciones para
mantener la consistencia, legibilidad y mantenibilidad del código
fuente.

## **HTML**

-   **Use Lowercase Element Names**: Se recomienda utilizar minúsculas
    para todos los elementos HTML.

``` html
<section class="hero">
  <h1>Centralize your projects</h1>
</section>
```

-   **Close All HTML Elements**: Los elementos deben cerrarse
    correctamente cuando corresponda.

``` html
<p>Centralize your projects, control your future.</p>
<a href="#contact">Request a demo</a>
```

-   **Use Lowercase Attribute Names**: Los atributos deben escribirse en
    minúsculas.

``` html
<input type="email" placeholder="user@example.com" id="email" />
```

-   **Use Semantic HTML Elements**: Se deben utilizar etiquetas
    semánticas para mejorar la estructura y accesibilidad.

``` html
<nav>...</nav>
<section id="features">...</section>
<footer>...</footer>
```

-   **Use Descriptive IDs and Classes**: Los nombres deben ser claros y
    representar su función.

``` html
<section id="contact">
  <div class="contact-form">...</div>
</section>
```

## **CSS**

-   **Use Kebab-Case for Class Names**: Las clases deben escribirse en
    minúsculas separadas por guiones.

``` css
.contact-form {
  display: flex;
}
```

-   **Use CSS Variables for Colors**: Se deben definir colores
    reutilizables en `:root`.

``` css
:root {
  --blue: #1E40AF;
  --navy: #0F172A;
}
```

-   **Group Styles by Sections**: El código CSS debe organizarse por
    secciones del sitio.

``` css
/* NAV */
nav { ... }

/* HERO */
.hero { ... }

/* FOOTER */
footer { ... }
```

-   **Use Consistent Spacing**: Se debe mantener consistencia en
    márgenes, padding y alineación.

``` css
.section {
  padding: 6rem 2rem;
}
```

-   **Responsive Design with Media Queries**: Se deben utilizar
    breakpoints para adaptar la interfaz a diferentes dispositivos.

``` css
@media (max-width: 600px) {
  .hero {
    padding: 4rem 1rem;
  }
}
```

## **JavaScript**

-   **Use camelCase for Variables and Functions**: Las variables y
    funciones deben utilizar camelCase.

``` js
function sendForm() {
  const userName = document.getElementById('userName').value;
}
```

-   **Keep Functions Simple and Clear**: Las funciones deben ser cortas
    y fáciles de entender.

``` js
function validateForm(name, email) {
  if (!name || !email) {
    return false;
  }
  return true;
}
```

-   **Use Meaningful Variable Names**: Los nombres deben representar
    claramente su propósito.

``` js
const navLinks = document.getElementById('navLinks');
const hamburger = document.getElementById('hamburger');
```

-   **Avoid Inline JavaScript**: Se debe mantener la lógica separada del
    HTML.

``` html
<button id="submitButton" type="button">Submit</button>
```

``` js
const submitButton = document.getElementById('submitButton');
submitButton.addEventListener('click', sendForm);
```

-   **Prefer const and Use let When Necessary**: Se debe utilizar
    `const` cuando la variable no necesita reasignación y `let` cuando
    su valor deba cambiar. Se debe evitar `var`.

``` js
const apiUrl = '/api/projects';
let currentPage = 1;
```

## **Kotlin**

-   **Use UpperCamelCase for Classes and Interfaces**: Las clases e
    interfaces deben utilizar UpperCamelCase.

``` kotlin
class ProjectRepository
interface UserService
```

-   **Use lowerCamelCase for Properties and Functions**: Las
    propiedades, variables y funciones deben comenzar con minúscula.

``` kotlin
val projectName = "Vantage PMO"

fun getProjectDetails() {
    // Retrieve project information
}
```

-   **Use UPPER_SNAKE_CASE for Compile-Time Constants**: Las constantes
    declaradas con `const val` deben utilizar mayúsculas separadas por
    guiones bajos.

``` kotlin
const val MAX_RETRY_COUNT = 3
```

-   **Prefer val Over var**: Se debe utilizar `val` para valores que no
    necesitan reasignación y reservar `var` para aquellos que requieren
    modificaciones.

``` kotlin
val userId = 1001
var projectStatus = "In Progress"
```

-   **Apply Null Safety**: Se deben utilizar los tipos anulables y
    operadores de seguridad de Kotlin, evitando el uso innecesario del
    operador `!!`.

``` kotlin
val projectName: String? = getProjectName()
val displayName = projectName ?: "Unknown Project"
```

-   **Follow Jetpack Compose Naming Conventions**: Las funciones
    composables que representan elementos de interfaz deben utilizar
    UpperCamelCase.

``` kotlin
@Composable
fun ProjectCard(projectName: String) {
    Text(text = projectName)
}
```

## **Dart**

-   **Use snake_case for File Names**: Los archivos Dart deben utilizar
    nombres en minúsculas separados por guiones bajos.

``` text
project_repository.dart
login_screen.dart
user_profile.dart
```

-   **Use UpperCamelCase for Classes and Widgets**: Las clases, widgets,
    enumeraciones y extensiones deben utilizar UpperCamelCase.

``` dart
class ProjectCard extends StatelessWidget {
  // Widget implementation
}
```

-   **Use lowerCamelCase for Variables and Methods**: Las variables,
    propiedades y métodos deben comenzar con minúscula.

``` dart
final projectName = 'Vantage PMO';

void loadProjectDetails() {
  // Load project information
}
```

-   **Use Underscores for Private Members**: Los identificadores
    privados deben comenzar con un guion bajo.

``` dart
class ProjectRepository {
  final String _apiEndpoint = '/api/projects';
}
```

-   **Prefer final and const**: Se deben utilizar `final` cuando un
    valor no necesita reasignación y `const` para valores constantes en
    tiempo de compilación.

``` dart
const maxRetryCount = 3;
final userName = 'Alexander';
```

-   **Apply Null Safety and Standard Formatting**: Se deben declarar
    correctamente los tipos anulables y utilizar `dart format` para
    mantener un formato consistente.

``` dart
String? projectName;

void displayProject() {
  final name = projectName ?? 'Unknown Project';
  print(name);
}
```

## **C#**

-   **Use PascalCase for Types, Methods and Properties**: Las clases,
    interfaces, métodos y propiedades deben utilizar PascalCase. Las
    interfaces deben comenzar con el prefijo `I`.

``` csharp
public interface IProjectRepository
{
    Task<Project?> GetProjectAsync(int projectId);
}

public class ProjectService
{
    // Service implementation
}
```

-   **Use camelCase for Parameters and Local Variables**: Los parámetros
    y variables locales deben comenzar con minúscula.

``` csharp
public void CreateProject(string projectName)
{
    var projectStatus = "Active";
}
```

-   \*\*Use \_camelCase for Private Fields\*\*: Los campos privados de
    instancia deben utilizar un guion bajo seguido de un nombre
    camelCase.

``` csharp
private readonly IProjectRepository _projectRepository;
```

-   **Use the Async Suffix for Asynchronous Methods**: Los métodos
    asíncronos deben finalizar con el sufijo `Async`.

``` csharp
public async Task<Project?> GetProjectAsync(int projectId)
{
    return await _projectRepository.GetByIdAsync(projectId);
}
```

-   **Use Consistent Indentation and Braces**: Se deben utilizar cuatro
    espacios para la indentación y mantener una estructura consistente
    de llaves.

``` csharp
public class ProjectService
{
    public void CreateProject()
    {
        // Project creation logic
    }
}
```

-   **Apply Nullable Reference Types**: Se deben utilizar las
    características de nulabilidad de C# para identificar y controlar
    los valores que pueden ser nulos.

``` csharp
string? projectName = null;
string displayName = projectName ?? "Unknown Project";
```

## **Gherkin**

-   **Use English for Feature Files and Scenarios**: Los archivos
    `.feature`, nombres de funcionalidades y escenarios deben redactarse
    en inglés.
-   **Use Standard Gherkin Keywords**: Se deben utilizar `Feature`,
    `Rule`, `Scenario`, `Background`, `Given`, `When`, `Then`, `And` y
    `But`.
-   **Follow the Given-When-Then Structure**: Cada escenario debe
    describir el contexto inicial, la acción realizada y el resultado
    esperado.

``` gherkin
Feature: Project Registration

  Scenario: Register a project successfully
    Given the project manager is authenticated
    And all required project details are available
    When the project manager submits the registration form
    Then the project should be created successfully
    And it should appear in the project portfolio
```

-   **Use Descriptive Scenario Names**: Los escenarios deben tener
    nombres claros que describan el comportamiento que se desea validar.
-   **Keep Scenarios Independent and Focused**: Cada escenario debe
    comprobar un comportamiento específico.
-   **Use And and But to Improve Readability**: Se deben utilizar estas
    palabras clave para complementar pasos anteriores y evitar
    repeticiones innecesarias.

### 4.1.4. Software Deployment Configuration

<a id="5-1-4-software-deployment-configuration"></a>

La solución Vantage PMO está compuesta por una Landing Page, una API
REST con su base de datos y dos clientes móviles: una aplicación nativa
para Android y una versión multiplataforma desarrollada con Flutter.
Cada componente utiliza un mecanismo de despliegue acorde con su
tecnología y entorno de ejecución.

#### **Landing Page Deployment**

La Landing Page se encuentra alojada mediante **GitHub Pages**,
utilizando el repositorio `MDEPS-Landing-page`.

La configuración contempla las siguientes actividades:

1.  Mantener el código fuente de la Landing Page en el repositorio
    correspondiente.
2.  Configurar GitHub Pages para publicar el contenido desde la rama y
    el directorio definidos en los ajustes del repositorio, o mediante
    el flujo de publicación configurado.
3.  Verificar que el directorio publicado contenga el archivo de entrada
    `index.html` y los recursos estáticos necesarios.
4.  Comprobar que la URL pública permita acceder correctamente a la
    Landing Page y que sus recursos se carguen mediante HTTPS.

Si el frontend requiere un proceso de compilación, se debe publicar el
directorio de salida generado por dicho proceso.

**Repositorio:** https://github.com/MDEPS-Team/MDEPS-Landing-page

**Plataforma:** https://pages.github.com/

#### **Backend and RESTful API Deployment**

La API REST se encuentra desplegada en **Railway**, utilizando el
repositorio `MDEPS-Back-End` y el archivo
`vantagePMO-platform/Dockerfile` para construir el entorno de ejecución
basado en **ASP.NET Core / .NET 10**. El contexto de construcción es la
raíz del repositorio, de acuerdo con las rutas COPY del archivo.

El proceso de despliegue contempla:

1.  Vincular el repositorio `MDEPS-Back-End` con un servicio de Railway.
2.  Configurar la construcción de la aplicación mediante el
    `Dockerfile`.
3.  Provisionar el servicio de base de datos **MySQL** en Railway.
4.  Configurar las variables de entorno necesarias para que la API pueda
    conectarse a la base de datos.
5.  Verificar que el servicio se encuentre disponible mediante su URL
    pública y que los endpoints REST respondan correctamente.

Entre las variables de configuración se considera la cadena de conexión:

``` text
ConnectionStrings__DefaultConnection
```

Esta variable debe configurarse en Railway y no almacenar credenciales
reales dentro del repositorio.

Para el entorno público se debe utilizar
`ASPNETCORE_ENVIRONMENT=Production`. Si se requiere exponer la
documentación Swagger/OpenAPI, esta debe habilitarse explícitamente
mediante la configuración correspondiente de la aplicación, sin depender
de mantener el entorno en `Development`.

**Repositorio:** https://github.com/MDEPS-Team/MDEPS-Back-End

**Plataforma:** https://railway.app/

#### **Database Deployment**

La base de datos relacional **MySQL** se encuentra provisionada como un
servicio administrado en Railway. La API REST utiliza la cadena de
conexión configurada mediante variables de entorno para acceder a la
base de datos.

La comunicación con MySQL se realiza desde el backend, evitando que las
aplicaciones cliente accedan directamente a la base de datos. De esta
manera, las operaciones de consulta y modificación se gestionan a través
de los endpoints de la API REST.

#### **Android Application Deployment**

La aplicación móvil nativa se desarrolla con **Kotlin y Jetpack
Compose**, utilizando Android Studio y Gradle. Su código fuente se
encuentra en el repositorio `MDEPS-Front-End`.

Para generar una compilación de prueba en formato APK se utiliza:

``` bash
./gradlew assembleDebug
```

En Windows, el comando equivalente es:

``` powershell
.\gradlew.bat assembleDebug
```

El APK generado permite instalar y ejecutar la aplicación en
dispositivos o emuladores Android para verificar sus funcionalidades y
su comunicación con la API REST desplegada en Railway.

Para una compilación de distribución se debe generar una versión
`release` y configurar la firma correspondiente antes de distribuir el
artefacto.

**Repositorio:** https://github.com/MDEPS-Team/MDEPS-Front-End

**Entorno de ejecución:** Dispositivos y emuladores Android.

#### **Flutter Application Deployment**

La versión multiplataforma se desarrolla utilizando **Flutter y Dart**,
y su código fuente se encuentra en el repositorio `MDEPS-flutter`.

Para generar una compilación Android en formato APK se utiliza:

``` bash
flutter build apk --release
```

También es posible generar un Android App Bundle:

``` bash
flutter build appbundle
```

Los artefactos generados permiten instalar y validar la aplicación en
dispositivos Android. La aplicación utiliza los servicios expuestos por
la API REST, por lo que debe configurarse la dirección base del backend
desplegado y verificar la comunicación mediante HTTPS.

La generación de estos artefactos permite realizar pruebas de
funcionamiento y preparar la distribución de la aplicación. La
publicación en tiendas requiere completar adicionalmente los procesos de
firma, configuración y validación correspondientes.

**Repositorio:** https://github.com/MDEPS-Team/MDEPS-flutter

**Entorno de ejecución:** Dispositivos y emuladores compatibles con
Flutter.

#### **Deployment Diagram**

El siguiente diagrama representa la distribución de los componentes de
Vantage PMO y las conexiones entre los clientes, los servicios alojados
y la base de datos.

``` mermaid
flowchart TB
    subgraph CLIENTS["Client Layer"]
        WEB["Web Browser"]
        ANDROID["Android App<br/>Kotlin / Jetpack Compose"]
        FLUTTER["Flutter App<br/>Dart"]
    end

    subgraph HOSTING["Cloud Deployment"]
        PAGES["GitHub Pages<br/>Landing Page"]
        API["Railway<br/>ASP.NET Core REST API"]
        DB[("Railway<br/>MySQL Database")]
    end

    subgraph SOURCE["Source Code Repositories"]
        WEB_REPO["MDEPS-Landing-page"]
        API_REPO["MDEPS-Back-End"]
        ANDROID_REPO["MDEPS-Front-End"]
        FLUTTER_REPO["MDEPS-flutter"]
    end

    WEB_REPO -->|"Publish static files"| PAGES
    API_REPO -->|"Build and deploy"| API

    WEB -->|"HTTPS"| PAGES
    ANDROID -->|"HTTPS / REST"| API
    FLUTTER -->|"HTTPS / REST"| API
    API -->|"Database connection"| DB

    ANDROID_REPO -.->|"Build APK / AAB"| ANDROID
    FLUTTER_REPO -.->|"Build APK / AAB"| FLUTTER
```

El diagrama muestra que la Landing Page se publica como contenido web
estático en GitHub Pages, mientras que las aplicaciones móviles consumen
los servicios REST del backend desplegado en Railway. La API centraliza
el acceso a la base de datos MySQL, evitando conexiones directas desde
los clientes móviles.

# 4.2. Landing Page & Mobile Application Implementation

## 4.2.1. Sprint 1

### 4.2.1.1. Sprint Planning 1

En esta sección se presenta la planificación correspondiente al Sprint 1
de Vantage PMO, incluyendo las historias de usuario seleccionadas, el
objetivo del sprint y los datos de planificación. La fecha y hora se
presentan como una programación referencial anterior a la entrega TB1;
la capacidad de referencia se alinea con los 24 Story Points del alcance
seleccionado.

La distribución de historias de usuario y Story Points considerada en el
Product Backlog es la siguiente:

| Sprint   | User Stories previstas en el Product Backlog | Story Points |
|:---------|:---------------------------------------------|:------------:|
| Sprint 1 | US03, US01, US04, US05, US16, US02, US17     |      24      |
| Sprint 2 | US11, US12, US13, US07, US09                 |      28      |
| Sprint 3 | US08, US14, US06, US10, US15                 |      26      |

| **Sprint \#**                        | **Sprint 1**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|:-------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Date**                             | 2026-10-02 (fecha referencial previa a la entrega TB1 del 2026-10-05)                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Time**                             | 08:00 PM (hora de Lima; horario referencial)                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Location**                         | Reunión virtual (modalidad referencial de planificación) |
| **Prepared By**                      | Fuentes Alvarez, Angiela Stephany                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Attendees**                        | Fuentes Alvarez, Angiela Stephany / Guillen Giraldo, Mike Dylan / Mendoza Machoa, Lionel Snayder / Pacheco Lavado, Rafael Agustin / Quiliano Motta, Kirk Douglas                                                                                                                                                                                                                                                                                                                                        |
| **Sprint n-1 Review Summary**        | No aplica, debido a que corresponde al primer sprint.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Sprint n-1 Retrospective Summary** | No aplica, debido a que corresponde al primer sprint.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Sprint Goal**                      | Permitir que el Project Manager registre y consulte sus proyectos, defina fases e hitos, asigne tareas y actualice su estado para organizar y seguir el trabajo desde un punto centralizado. Complementar este flujo con una Landing Page donde los visitantes conozcan la propuesta de valor y los medios de contacto de Vantage PMO. El objetivo se considerará cumplido cuando las siete historias seleccionadas (US03, US01, US04, US05, US16, US02 y US17) satisfagan sus criterios de aceptación; el seguimiento se realizará mediante la cantidad de historias aceptadas respecto de las siete comprometidas. |
| **Sprint 1 Velocity**                | 24 Story Points como capacidad de referencia para esta planificación, tomando el alcance seleccionado en el Product Backlog.                                                                                                                                                                                                                                                                                                                                                                            |
| **Sum of Story Points**              | 24 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

Las historias de usuario consideradas para el Sprint 1 son **US03, US01,
US04, US05, US16, US02 y US17**.

| **User Story ID** | **Title**                                    |
|:------------------|:---------------------------------------------|
| US03              | Consultar el estado de múltiples proyectos   |
| US01              | Registrar un nuevo proyecto                  |
| US04              | Asignar tareas a responsables                |
| US05              | Actualizar el estado de una tarea            |
| US16              | Conocer la propuesta de valor de Vantage PMO |
| US02              | Definir fases e hitos del proyecto           |
| US17              | Consultar medios de contacto del producto    |

------------------------------------------------------------------------

### 4.2.1.2. Aspect Leaders and Collaborators

En el marco del Sprint 1, se priorizaron las actividades relacionadas
con la transformación de los requerimientos y hallazgos obtenidos
durante las etapas de análisis en propuestas concretas de diseño y
planificación para Vantage PMO. Los esfuerzos del equipo se orientaron
hacia el diseño del Landing Page, el diseño UX/UI de la aplicación
móvil, la elaboración de flujos de usuario y prototipos, así como las
actividades relacionadas con la implementación y documentación de la
solución.

Para organizar el trabajo y mantener una distribución clara de
responsabilidades, se utilizó la matriz de Liderazgo y Colaboración
(LACX). En ella se identifican los responsables principales (**L**) y
los colaboradores (**C**) para cada aspecto del Sprint 1.

| **Team Member (Last Name, First Name)** | **GitHub Username**   | **Landing Page** | **Mobile App UX/UI** | **User Flows & Prototyping** | **Implementation** | **Testing** | **Documentation** |
|:----------------------------------------|:----------------------|:----------------:|:--------------------:|:----------------------------:|:------------------:|:-----------:|:-----------------:|
| Fuentes Alvarez, Angiela Stephany       | angielafuentes        |        L         |          C           |              C               |         C          |      C      |         L         |
| Guillen Giraldo, Mike Dylan             | FullHous              |        C         |          L           |              C               |         C          |      C      |         C         |
| Mendoza Machoa, Lionel Snayder          | mendozalionel745-ctrl |        C         |          C           |              L               |         C          |      C      |         C         |
| Pacheco Lavado, Rafael Agustin          | RafaelAgustin21       |        C         |          C           |              C               |         L          |      C      |         C         |
| Quiliano Motta, Kirk Douglas            | Kirkcito              |        C         |          C           |              C               |         C          |      L      |         C         |

La matriz representa la distribución de liderazgo y colaboración
definida para el sprint. La participación de los integrantes se presenta
también en la sección **4.2.1.9. Team Collaboration Insights during
Sprint**.

------------------------------------------------------------------------

### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog 1 reúne las siete historias de usuario seleccionadas
para la consulta y el registro de proyectos, la definición de fases e
hitos, la asignación y actualización de tareas y la presentación pública
de Vantage PMO y sus medios de contacto. Su alcance corresponde a
**24 Story Points**, de acuerdo con el Product Backlog de la sección
**2.4.3**.

Entre las actividades documentadas se encuentran el diseño del Landing
Page, el desarrollo de la experiencia UX/UI de la aplicación móvil, la
elaboración de Wireflows y User Flows, la creación de Mock-ups y el
desarrollo del prototipo. Estas actividades buscan mantener la
coherencia de la solución con los User Personas, User Journey Maps,
Empathy Maps y demás artefactos desarrollados durante el proceso de
Requirements Elicitation & Analysis.

#### Sprint Backlog Board

**Evidencia del tablero de trabajo:**

<figure>
<img src="assets/images/chapter-4/sprint_backlog/SprintBacklog.png" alt="Sprint Backlog" />
<figcaption aria-hidden="true">
Sprint Backlog
</figcaption>
</figure>

**Trello:** [Aplicaciones
Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles)

#### User Stories y Engineering Tasks

Las estimaciones y los estados de las tareas US16-T3, US02-T1–US02-T4 y US17-T1–US17-T2 corresponden a las tarjetas visibles en la captura del tablero.

| **User Story ID** | **User Story**                               | **Work-item / Task ID** | **Work-item / Task**              | **Description**                                                                                                                                       | **Estimation (hours)** | **Assigned To** | **Status** |
|:------------------|:---------------------------------------------|:------------------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------:|:----------------|:----------:|
| US03              | Consultar el estado de múltiples proyectos   | \-                      | \-                                | \-                                                                                                                                                    |           \-           | \-              |     \-     |
| US01              | Registrar un nuevo proyecto                  | \-                      | \-                                | \-                                                                                                                                                    |           \-           | \-              |     \-     |
| US04              | Asignar tareas a responsables                | \-                      | \-                                | \-                                                                                                                                                    |           \-           | \-              |     \-     |
| US05              | Actualizar el estado de una tarea            | \-                      | \-                                | \-                                                                                                                                                    |           \-           | \-              |     \-     |
| US16              | Conocer la propuesta de valor de Vantage PMO | T001                    | Elaboración de Wireframes         | Diseñar la estructura visual y organización de contenidos del Landing Page considerando las necesidades identificadas durante el proceso de análisis. |           \-           | \-              |     \-     |
| US16              | Conocer la propuesta de valor de Vantage PMO | T002                    | Elaboración de Mock-ups           | Desarrollar los Mock-ups del Landing Page aplicando los lineamientos visuales y de experiencia de usuario definidos para Vantage PMO.                 |           \-           | \-              |     \-     |
| US16 | Conocer la propuesta de valor de Vantage PMO | US16-T3 | Validar presentación de la propuesta de valor | Validar la presentación de la propuesta de valor de Vantage PMO. | 2 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T1 | Implementar formulario de fases e hitos | Implementar formulario de fases e hitos. | 4 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T2 | Guardar fases e hitos asociados al proyecto | Guardar fases e hitos asociados al proyecto. | 5 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T3 | Implementar consulta de fases e hitos | Implementar consulta de fases e hitos. | 4 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T4 | Probar relación entre proyectos, fases e hitos | Probar la relación entre proyectos, fases e hitos. | 2 | \- | To-do |
| US17 | Consultar medios de contacto del producto | US17-T1 | Implementar sección de medios de contacto | Implementar la sección de medios de contacto del producto. | 2 | \- | To-do |
| US17 | Consultar medios de contacto del producto | US17-T2 | Verificar enlaces de contacto y diseño responsive | Verificar los enlaces de contacto y el diseño responsive. | 1 | \- | To-do |
| \-                | \-                                           | T003                    | Elaboración de Wireframes         | Diseñar los Wireframes de las aplicaciones móviles considerando los User Personas y las necesidades identificadas durante el proceso de Needfinding.  |           \-           | \-              |     \-     |
| \-                | \-                                           | T004                    | Elaboración de Wireflow Diagrams  | Definir los flujos de interacción de las aplicaciones mediante Wireflows asociados a los principales objetivos de los usuarios.                       |           \-           | \-              |     \-     |
| \-                | \-                                           | T005                    | Elaboración de Mock-ups           | Desarrollar los Mock-ups de la aplicación móvil incorporando los principios de diseño, arquitectura de información y lineamientos visuales definidos. |           \-           | \-              |     \-     |
| \-                | \-                                           | T006                    | Elaboración de User Flow Diagrams | Representar los flujos de interacción esperados para los principales objetivos de los usuarios, incluyendo los caminos principales y alternativos.    |           \-           | \-              |     \-     |
| \-                | \-                                           | T007                    | Desarrollo del prototipo          | Integrar los Mock-ups y flujos definidos para construir un prototipo navegable que permita validar la experiencia propuesta.                          |           \-           | \-              |     \-     |

------------------------------------------------------------------------

### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 se registraron avances en la implementación de los
componentes de Vantage PMO. En particular, se documentó el desarrollo
inicial de la estructura del backend, incorporando componentes
correspondientes a las capas de dominio, aplicación, infraestructura e
interfaces REST.

El código fuente se mantiene en repositorios de GitHub, donde se
registran los cambios mediante commits. La siguiente relación utiliza
como corte documental la entrega TB1 del **2026-10-05**, registrada en el
README del informe. Las fechas de los commits se expresan en **UTC**.

| **Repository**                                                            | **Branch** | **Commit ID** | **Commit Message**      | **Commit Message Body** | **Committed on (Date)** |
|:--------------------------------------------------------------------------|:-----------|:--------------|:------------------------|:------------------------|:------------------------|
| [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | main       | 062e857       | feat: backend migration | \-                      | 2026-10-04              |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | main | [7e53621](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/7e53621) | feat: Uploading landing page; changes updated. | \- | 2026-10-05 |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | main | [be5861e](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/be5861e) | feat: subir archivos del Landing Page | \- | 2026-10-05 |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | main | [f386787](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/f386787) | fix: resolver conflicto de merge en index.html | \- | 2026-10-05 |

El commit `062e857` corresponde a la incorporación de la implementación
inicial del backend de Vantage PMO, incluyendo la estructura de los
módulos del dominio y los servicios REST necesarios para exponer las
funcionalidades del sistema.

------------------------------------------------------------------------

La versión de la Landing Page al cierre de TB1 contiene el documento
`index.html`, la pantalla `Session_registration.html`, los recursos
visuales y los módulos JavaScript de navegación, internacionalización e
interactividad. Los commits de carga y la resolución del conflicto en
`index.html` documentan su incorporación al repositorio.

El commit inicial de Android, `e8a7b59` del 2026-10-02 (UTC), contiene
únicamente `README.md`. El historial consultado de Flutter comienza con
`1c28135` del 2026-11-09 (UTC). Estos registros se distinguen de las
implementaciones posteriores de las aplicaciones móviles.

### 4.2.1.5. Testing Suite Evidence for Sprint Review

Durante el Sprint 1 se documentó una suite de pruebas automatizadas para
validar componentes del backend de Vantage PMO. Las pruebas fueron
desarrolladas utilizando **xUnit** sobre **.NET 10** e incluyen pruebas
unitarias, una prueba de integración y una prueba de aceptación bajo el
enfoque Behavior-Driven Development (BDD).

Las pruebas descritas se relacionan con el módulo Analytics y con
**US11 — Consultar indicadores de desempeño**, asignada al **Sprint 2**
en el Product Backlog. Su código se incorporó al repositorio el
**2026-10-05** mediante el commit `ff70649`, cuyo mensaje las identifica
como suite del Sprint 1. Este registro de implementación se distingue
de la evidencia de ejecución presentada en el Test Explorer.

La suite permite verificar el comportamiento de objetos individuales del
dominio, la interacción entre componentes de persistencia y la
satisfacción de un escenario de aceptación definido mediante Gherkin.

#### Unit Tests

Para las pruebas unitarias se seleccionaron objetos de valor
pertenecientes al módulo Analytics. El objetivo fue comprobar que los
objetos mantengan correctamente la información proporcionada durante su
creación.

| **Test ID** | **Test Type** | **Related User Story** | **Class**      | **Test**                                 | **Description**                                                                                                                                                                                 |
|:------------|:--------------|:-----------------------|:---------------|:-----------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UT01        | Unit Test     | US11                   | `SummaryKpis`  | `Constructor_ShouldAssignProvidedValues` | Verifica que los valores correspondientes a fondos disponibles, índice de velocidad, exposición al riesgo y planes de mitigación sean asignados correctamente al crear un objeto `SummaryKpis`. |
| UT02        | Unit Test     | US11                   | `PortfolioRoi` | `Constructor_ShouldAssignProvidedValues` | Verifica que el porcentaje de ROI, nivel de eficiencia, valor objetivo y valor proyectado sean almacenados correctamente en un objeto `PortfolioRoi`.                                           |

Estas pruebas permiten validar de manera aislada los objetos utilizados
para representar los principales indicadores de desempeño mostrados por
el módulo Analytics.

#### Integration Tests

Para validar la interacción entre la capa de persistencia y el dominio
se implementó una prueba de integración utilizando **Entity Framework
Core InMemory**.

| **Test ID** | **Test Type**    | **Related User Story** | **Component**                  | **Test**                                              | **Description**                                                                                                                                                                  |
|:------------|:-----------------|:-----------------------|:-------------------------------|:------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IT01        | Integration Test | US11                   | `AnalyticsDashboardRepository` | `AddAndList_ShouldPersistAndReturnAnalyticsDashboard` | Verifica que un objeto `AnalyticsDashboard` pueda almacenarse mediante el repositorio y posteriormente recuperarse correctamente, conservando sus indicadores y datos asociados. |

La prueba utiliza Entity Framework Core InMemory para comprobar la
integración entre `AppDbContext` y `AnalyticsDashboardRepository`. Su
alcance es la persistencia con el proveedor en memoria; la conexión y
el comportamiento de MySQL se evalúan por separado.

#### Acceptance Tests

Para validar el comportamiento esperado desde la perspectiva del usuario
se implementó un Acceptance Test bajo el enfoque **Behavior-Driven
Development (BDD)**.

El escenario se relaciona con la consulta de indicadores de desempeño,
donde el Project Manager debe poder consultar los indicadores
correspondientes al desempeño del portafolio.

El escenario fue definido mediante un archivo `.feature` utilizando
Gherkin:

``` gherkin
Feature: Analytics Dashboard

  As a Project Manager
  I want to consult portfolio performance indicators
  So that I can identify the current state and performance of the projects

  Scenario: Consult portfolio performance indicators successfully
    Given that analytics information exists for the portfolio
    When the Project Manager requests the analytics dashboard
    Then the system returns the portfolio performance indicators
```

Los Steps correspondientes fueron implementados en la clase
`AnalyticsDashboardSteps`. En el paso `Given` se prepara información de
Analytics utilizando una base de datos en memoria; en el paso `When` se
consulta la información mediante `AnalyticsDashboardRepository`;
finalmente, en el paso `Then` se verifica que el sistema retorne
correctamente los indicadores de desempeño esperados.

| **Test ID** | **Test Type**         | **Related User Story** | **Feature**         | **Scenario**                                          |
|:------------|:----------------------|:-----------------------|:--------------------|:------------------------------------------------------|
| AT01        | Acceptance Test - BDD | US11                   | Analytics Dashboard | Consult portfolio performance indicators successfully |

#### Testing Execution Evidence

La captura del Test Explorer de Visual Studio acredita una ejecución
de cuatro pruebas, con cuatro resultados satisfactorios, cero errores
y cero omisiones. La fecha del commit corresponde a la incorporación
del código; la captura presenta los resultados de ejecución:

| **Test Type**     | **Tests Executed** | **Passed** | **Failed** |
|:------------------|:------------------:|:----------:|:----------:|
| Unit Tests        |         2          |     2      |     0      |
| Integration Tests |         1          |     1      |     0      |
| Acceptance Tests  |         1          |     1      |     0      |
| **Total**         |       **4**        |   **4**    |   **0**    |

La ejecución reportada confirmó que las cuatro pruebas implementadas
finalizaron correctamente, sin presentar errores ni pruebas omitidas.

<figure>
<img src="assets/images/chapter-4/testing/testing-suite-sprint-1.png" alt="Testing Suite Execution - Sprint 1" />
<figcaption aria-hidden="true">
Testing Suite Execution - Sprint 1
</figcaption>
</figure>

*Figura. Ejecución de la suite de pruebas del backend de Vantage PMO en
Visual Studio, mostrando cuatro pruebas superadas y cero errores.*

Asimismo, la siguiente evidencia muestra el escenario de aceptación
definido mediante Gherkin para la consulta de indicadores de desempeño.

<figure>
<img src="assets/images/chapter-4/testing/analytics-dashboard-feature.png" alt="Analytics Dashboard Feature" />
<figcaption aria-hidden="true">
Analytics Dashboard Feature
</figcaption>
</figure>

*Figura. Escenario de Acceptance Test en Gherkin correspondiente a la
consulta de indicadores de desempeño.*

#### Testing Repository and Commits

Los archivos correspondientes a las pruebas automatizadas se encuentran
almacenados dentro del repositorio del backend de Vantage PMO, en el
proyecto `vantagePMO-platform.Tests`.

**Repository:**
[MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End)

Los principales archivos incorporados para la suite de pruebas son:

- `vantagePMO-platform.Tests/SummaryKpisTests.cs`
- `vantagePMO-platform.Tests/PortfolioRoiTests.cs`
- `vantagePMO-platform.Tests/AnalyticsDashboardRepositoryIntegrationTests.cs`
- `vantagePMO-platform.Tests/Features/analytics-dashboard.feature`
- `vantagePMO-platform.Tests/Features/Steps/AnalyticsDashboardSteps.cs`
- `vantagePMO-platform.Tests/vantagePMO-platform.Tests.csproj`

A continuación, se presenta el commit relacionado con la implementación
de las pruebas:

| **Repository**                                                            | **Branch**              | **Commit ID** | **Commit Message**                    | **Commit Message Body** | **Committed on (Date)** |
|:--------------------------------------------------------------------------|:------------------------|:--------------|:--------------------------------------|:------------------------|:------------------------|
| [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | feature/4.2.1.5-testing | ff70649       | test: add sprint 1 backend test suite | \-                      | 2026-10-05              |

------------------------------------------------------------------------

### 4.2.1.6. Execution Evidence for Sprint Review

La versión de la Landing Page registrada al cierre de TB1 presenta la
propuesta de valor, las capacidades generales del producto y las
secciones informativas de Vantage PMO, relacionadas con US16. La captura
incluida muestra el encabezado, la navegación, el mensaje principal y
las acciones de entrada al producto.

El código histórico permite identificar los siguientes elementos:

- **Navegación e interactividad:** menú móvil, desplazamiento a secciones,
  carrusel de productos y animaciones activadas por la navegación.
- **Internacionalización:** selección de inglés y español mediante
  `public/js/i18n.js`, con persistencia de la preferencia en
  `localStorage`.
- **Personalización visual:** cambio entre tema claro y oscuro mediante
  `public/js/main.js`, conservando la preferencia localmente.
- **Acceso al producto:** enlace de inicio de sesión hacia
  `https://vantagepmo-297ec.web.app`, declarado en el HTML de la landing.

La autenticación del backend se implementa mediante los servicios de
IAM y la generación de tokens JWT descritos en la documentación de
servicios. El enlace de acceso de la landing y la autenticación del
backend son elementos distintos de esta experiencia.

A continuación, se presenta el recurso audiovisual y las evidencias
gráficas de las vistas implementadas.

**Video de demostración y navegación:** [Ver video de
demostración](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202417433_upc_edu_pe/IQBngnzzXajyRpPAik2w-PdQAW6q0V01RTT5qhqPQLRNLcg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVkcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=SXvFNG)

**Screenshots de la implementación:**

<figure>
<img src="assets/images/img_1.png" alt="Evidencia de implementación" />
<figcaption aria-hidden="true">
Evidencia de implementación
</figcaption>
</figure>

#### Ejecución e interactividad del backend

Además del entorno web, se documentó el despliegue del backend de
Vantage PMO, basado en arquitectura DDD y CQRS. A través de la interfaz
interactiva de Swagger se mostró la documentación y ejecución de
endpoints pertenecientes a distintos bounded contexts, entre ellos
Authentication, Projects y Analytics.

La captura de ejecución muestra una petición `GET` a
`/api/v1/admin-policy`, sin parámetros, con respuesta HTTP **200** y un
cuerpo JSON de configuración de políticas. Esta evidencia acredita la
consulta del servicio desplegado en el entorno mostrado en la captura.

<figure>
<img src="assets/img5.png" alt="Swagger - documentación de servicios" />
<figcaption aria-hidden="true">
Swagger - documentación de servicios
</figcaption>
</figure>

*Figura. Interfaz interactiva de Swagger con la documentación de los
bounded contexts del sistema.*

<figure>
<img src="assets/img7.png" alt="Swagger - ejecución de endpoint" />
<figcaption aria-hidden="true">
Swagger - ejecución de endpoint
</figcaption>
</figure>

*Figura. Consulta GET de `/api/v1/admin-policy` con respuesta HTTP 200 y
representación JSON de las políticas de administración.*

------------------------------------------------------------------------

### 4.2.1.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 1 se documentaron y verificaron servicios REST del
backend de Vantage PMO mediante la interfaz interactiva de Swagger. La
documentación disponible en el informe identifica distintos bounded
contexts, entre ellos **Authentication, Projects y Analytics**.

Los controladores incorporados en el commit `062e857` definen las
operaciones de autenticación, consulta y gestión de proyectos descritas
a continuación. Las respuestas indicadas son los contratos documentados
en el código; la ejecución visible en las capturas corresponde a
`GET /api/v1/admin-policy`.

Las capturas de Swagger y de la ejecución de peticiones se presentan en
la sección **4.2.1.6. Execution Evidence for Sprint Review**.

#### Endpoints documentados

| **Bounded Context** | **HTTP Method** | **Endpoint / Route** | **Description** | **Parameters** | **Response** |
|:--------------------|:---------------:|:---------------------|:----------------|:---------------|:-------------|
| Authentication | POST | `/api/v1/authentication/sign-in` | Autenticar al usuario. | Cuerpo JSON: `username`, `password`. | HTTP 200: usuario autenticado y token JWT. |
| Authentication | POST | `/api/v1/authentication/sign-up` | Registrar la cuenta y su perfil. | Cuerpo JSON: `fullName`, `username`, `role`, `dateOfBirth`, `email`, `password`, `confirmPassword`. | HTTP 200: identificador del usuario y mensaje de creación; HTTP 400 o 409 según la validación. |
| Projects | GET | `/api/v1/projects` | Consultar los proyectos disponibles (US03). | Sin parámetros de entrada. | HTTP 200: colección de `ProjectResource`. |
| Projects | GET | `/api/v1/projects/{id}` | Consultar el detalle de un proyecto (US03). | `id`: identificador entero en la ruta. | HTTP 200: `ProjectResource`; HTTP 404 si el proyecto no existe. |
| Projects | POST | `/api/v1/projects` | Registrar un proyecto (US01), incluyendo los hitos admitidos por el recurso (US02). | Cuerpo `CreateProjectResource`: `name`, `category`, `description`, `progress`, `status`, `startDate`, `endDate`, `dueDate`, `manager`, `userId`, `teamMembers`, `milestones`. | HTTP 201: `ProjectResource` y ubicación del recurso creado. |
| Projects | PUT | `/api/v1/projects/{id}` | Actualizar la información del proyecto. | `id` en la ruta y cuerpo `UpdateProjectResource`. | HTTP 200: proyecto actualizado; HTTP 400 o 404 según el resultado. |

La captura general también muestra `GET /api/v1/analytics`. Esta operación
se relaciona con US11 y se distingue del alcance comprometido del Sprint 1.

**Documentación de servicios registrada en la captura:** [Swagger UI](https://mdeps-back-end-production.up.railway.app/swagger).

**Definición OpenAPI registrada en la captura:** [Swagger JSON](https://mdeps-back-end-production.up.railway.app/swagger/v1/swagger.json).

La siguiente solicitud reproduce la consulta visible en la captura de ejecución:

```bash
curl -X GET 'https://mdeps-back-end-production.up.railway.app/api/v1/admin-policy' -H 'accept: */*'
```

La respuesta mostrada es HTTP **200**. Entre los campos visibles del JSON
se encuentran `passwordPolicy` con valor `moderate`, `mfaRequired` con
valor `true` y `sessionTimeout` con valor `30`.

**Repositorio de Web Services:**
[MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End).

#### Evidencia de documentación y ejecución

<figure>
<img src="assets/img5.png" alt="Swagger - documentación de servicios" />
<figcaption aria-hidden="true">
Swagger - documentación de servicios
</figcaption>
</figure>
<figure>
<img src="assets/img7.png" alt="Swagger - ejecución de endpoint" />
<figcaption aria-hidden="true">
Swagger - ejecución de endpoint
</figcaption>
</figure>

**Commits relacionados con la documentación de servicios:**

| **Repository**                                                            | **Branch** | **Commit ID** | **Commit Message** | **Commit Message Body** | **Committed on (Date)** |
|:--------------------------------------------------------------------------|:-----------|:--------------|:-------------------|:------------------------|:------------------------|
| [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | main | [062e857](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/062e85788c3d756926cc1bb5a2e93f3f95262508) | feat: backend migration | \- | 2026-10-04 |

------------------------------------------------------------------------

### 4.2.1.8. Software Deployment Evidence for Sprint Review

La solución Vantage PMO contempla una Landing Page, servicios backend
RESTful con una base de datos MySQL y aplicaciones móviles. La
configuración general de despliegue de estos componentes se describe en
la sección **4.1.4. Software Deployment Configuration**.

Durante el Sprint 1 se consideran los siguientes componentes y entornos
de despliegue:

| **Component**       | **Repository**                                                                    | **Deployment Platform / Environment** | **Public URL / Access** | **Evidence** |
|:--------------------|:----------------------------------------------------------------------------------|:--------------------------------------|:------------------------|:-------------|
| Landing Page        | [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | GitHub Pages                          | \-                      | \-           |
| Backend / REST API  | [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End)         | Railway | URL registrada: https://mdeps-back-end-production.up.railway.app | Capturas `assets/img5.png` y `assets/img7.png` de la sección 4.2.1.6 |
| Database            | Servicio MySQL asociado al backend                                                | Railway                               | \-                      | \-           |
| Android Application | [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End)       | Dispositivo o emulador Android        | \-                      | \-           |
| Flutter Application | [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter)           | Dispositivo o emulador compatible     | \-                      | \-           |

#### Landing Page Deployment

La Landing Page utiliza **GitHub Pages** como plataforma de publicación.
El código fuente se encuentra en el repositorio `MDEPS-Landing-page`.

**Repositorio:**
[MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page)

**Plataforma:** [GitHub Pages](https://pages.github.com/)

**URL desplegada:** -

#### Backend and Database Deployment

El backend de Vantage PMO utiliza **Railway** como plataforma de
despliegue y se encuentra asociado al repositorio `MDEPS-Back-End`. La
solución utiliza una base de datos MySQL alojada en la misma plataforma.

**Repositorio:**
[MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End)

**Plataforma:** [Railway](https://railway.app/)

**URL del backend registrada en la evidencia:** https://mdeps-back-end-production.up.railway.app

**URL de Swagger registrada en la evidencia:** https://mdeps-back-end-production.up.railway.app/swagger

El commit `062e857` incluye el archivo
`vantagePMO-platform/Dockerfile`, con construcción en etapas mediante el
SDK .NET 10, publicación en configuración Release y ejecución con la
imagen ASP.NET 10. El punto de entrada es `vantagePMO-platform.dll`.
Este archivo documenta la preparación del contenedor; las capturas de
Swagger muestran la API accesible en el dominio Railway registrado.

La respuesta HTTP 200 de `GET /api/v1/admin-policy` se presenta en la
sección 4.2.1.6. La configuración de la base de datos se describe por
separado en 4.1.4.


#### Mobile Applications Deployment

Las aplicaciones móviles se desarrollan en repositorios independientes.
La aplicación nativa para Android utiliza Kotlin y Jetpack Compose,
mientras que la versión multiplataforma utiliza Flutter y Dart.

**Android**

- **Repositorio:**
  [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End).
- **Entorno de ejecución:** dispositivos o emuladores Android.
- **Evidencia de ejecución:** -

**Flutter**

- **Repositorio:**
  [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter).
- **Entorno de ejecución:** dispositivos o emuladores compatibles con
  Flutter.
- **Evidencia de ejecución:** -

------------------------------------------------------------------------

### 4.2.1.9. Team Collaboration Insights during Sprint

La matriz LACX de la sección **4.2.1.2** registra las responsabilidades
planificadas. Para contrastarla con las contribuciones de código, se
consultaron los historiales de las ramas `main` de los cuatro
repositorios de producto y sus Pull Requests, utilizando como corte la
entrega TB1 del **2026-10-05**. Las fechas se expresan en UTC.

El recuento incluye los commits iniciales y los commits de merge. Cada
commit se cuenta una vez por repositorio y se atribuye al usuario autor
identificado por GitHub; los Pull Requests se atribuyen a quien los
abrió. Estos datos describen los historiales consultados y no equivalen
a horas trabajadas ni al total de aportes de diseño o documentación.

#### Participación por integrante

| **Team Member** | **GitHub Username** | **Commits al corte TB1** | **Pull Requests al corte TB1** | **Contribuciones identificadas** |
|:----------------|:--------------------|:-----------------------:|:-----------------------------:|:--------------------------------|
| Fuentes Alvarez, Angiela Stephany | angielafuentes | 0 | 0 | Su participación de diseño y documentación se presenta en la matriz LACX y en el repositorio del informe. |
| Guillen Giraldo, Mike Dylan | FulLHous | 0 | 0 | Su participación de diseño se presenta en la matriz LACX; los commits móviles posteriores se distinguen de este corte. |
| Mendoza Machoa, Lionel Snayder | mendozalionel745-ctrl | 3 | 0 | Implementación inicial del backend, inicialización y carga de la Landing Page. |
| Pacheco Lavado, Rafael Agustin | RafaelAgustin21 | 4 | 2 | Suite de pruebas del backend, limpieza del repositorio de la landing e integración de ambos Pull Requests. |
| Quiliano Motta, Kirk Douglas | Kirkcito | 4 | 0 | Inicialización de backend y Android, carga de archivos de la landing y resolución de un conflicto en `index.html`. |
| **Total** | | **11** | **2** | Historial de los cuatro repositorios de producto al corte TB1. |

#### Actividad por repositorio

| **Repository** | **Commits al corte TB1** | **Pull Requests integrados al corte TB1** | **Evidencia consultable** |
|:---------------|:-----------------------:|:---------------------------------------:|:-------------------------|
| MDEPS-Back-End | 4 | 1 | [Commits hasta TB1](https://github.com/MDEPS-Team/MDEPS-Back-End/commits/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9) y [PR #1](https://github.com/MDEPS-Team/MDEPS-Back-End/pull/1). |
| MDEPS-Landing-page | 6 | 1 | [Commits hasta TB1](https://github.com/MDEPS-Team/MDEPS-Landing-page/commits/f3867876e365063b909556f2a907f4d7f33d65cf) y [PR #1](https://github.com/MDEPS-Team/MDEPS-Landing-page/pull/1). |
| MDEPS-Front-End | 1 | 0 | [Commit inicial](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/e8a7b59), con `README.md`. |
| MDEPS-flutter | 0 | 0 | [Historial del repositorio](https://github.com/MDEPS-Team/MDEPS-flutter/commits/main), cuyo primer registro es del 2026-11-09. |

#### Pull Requests documentados

| **Repository** | **Pull Request** | **Author** | **Source Branch** | **Target Branch** | **Merged on (UTC)** |
|:---------------|:-----------------|:-----------|:------------------|:------------------|:--------------------|
| MDEPS-Back-End | [#1 — test: add sprint 1 backend test suite](https://github.com/MDEPS-Team/MDEPS-Back-End/pull/1) | RafaelAgustin21 | `feature/4.2.1.5-testing` | `main` | 2026-10-05 |
| MDEPS-Landing-page | [#1 — chore: remove IDE files from repository](https://github.com/MDEPS-Team/MDEPS-Landing-page/pull/1) | RafaelAgustin21 | `chore/repository-cleanup` | `main` | 2026-10-05 |

#### Análisis de colaboración

La actividad de código al corte TB1 se concentra en el backend y la
Landing Page. El backend reúne la implementación inicial y la suite de
pruebas incorporada mediante Pull Request. La landing registra la carga
de archivos, la limpieza de recursos del entorno de desarrollo y la
resolución de un conflicto de integración. Android cuenta con la
inicialización de su repositorio en este corte, mientras que el historial
de Flutter comienza en noviembre.

La comparación muestra dos dimensiones complementarias: la matriz LACX
expresa la organización del trabajo y el historial acredita las
contribuciones registradas en cada repositorio. La ausencia de commits
en estos cuatro repositorios al corte no demuestra ausencia de trabajo
en entrevistas, diseño, prototipado o elaboración del informe. Los
recuentos permiten describir la actividad registrada sin equiparar el
volumen de commits con la calidad o el esfuerzo individual.

------------------------------------------------------------------------

### 4.2.2. Sprint 2 — AV2

<a id="4-2-2-sprint-2"></a>

El Sprint 2 comprende US11, US12, US13, US07 y US09, con 28 Story Points,
y los spikes SP01 y SP02. Las evidencias de código se contrastan con la
actividad posterior a TB1 disponible en los repositorios: del 2026-10-06
al 2026-11-11 (UTC). Este intervalo es un corte documental del historial;
la fecha de planificación se presenta como programación referencial.

#### 4.2.2.1. Sprint Planning 2

<a id="4-2-2-1-sprint-planning-2"></a>

| **Sprint #** | **Sprint 2** |
|:-------------|:-------------|
| **Date** | 2026-11-03 (programación referencial) |
| **Time** | 08:00 PM (hora de Lima; horario referencial) |
| **Location** | Reunión virtual (modalidad referencial) |
| **Prepared By** | Equipo MDEPS (propuesta documental de planificación). |
| **Attendees (to planning meeting)** | Participantes previstos: Fuentes Alvarez, Angiela Stephany; Guillen Giraldo, Mike Dylan; Mendoza Machoa, Lionel Snayder; Pacheco Lavado, Rafael Agustin; Quiliano Motta, Kirk Douglas. |
| **Sprint 1 Review Summary** | El corte TB1 registra la implementación inicial del backend, la incorporación de la landing y una suite de cuatro pruebas del módulo Analytics. El repositorio Android contiene su inicialización; Flutter comienza su historial en noviembre. Véase 4.2.1.4–4.2.1.9. |
| **Sprint 1 Retrospective Summary** | Oportunidades identificadas al revisar las evidencias: mantener trazabilidad entre historias y pruebas; distinguir cambios de código de resultados de ejecución; registrar los avances por plataforma y separar la fecha de un commit de la fecha de despliegue. |
| **Sprint 2 Goal** | Permitir al Project Manager consultar indicadores, elaborar reportes y detectar riesgos y alertas para apoyar el seguimiento del portafolio, incorporando la centralización documental prevista. El cumplimiento se evaluará mediante las historias aceptadas respecto de las cinco comprometidas, usando sus criterios de aceptación. |
| **Sprint 2 Velocity** | 28 Story Points como capacidad de referencia, alineada con el alcance seleccionado. |
| **Sum of Story Points** | 28 Story Points: US11 (5), US12 (8), US13 (5), US07 (5), US09 (5). |

El resumen retrospectivo expresa conclusiones de la revisión documental,
no una transcripción de intervenciones en una ceremonia. SP01 y SP02
conservan su naturaleza de investigación y no se suman a los 28 puntos.

#### 4.2.2.2. Aspect Leaders and Collaborators

<a id="4-2-2-2-aspect-leaders-and-collaborators"></a>

El Reporte de Participación de AV2 identifica a **Guillen Giraldo, Mike
Dylan** como Team Leader y describe responsabilidades de los cinco
integrantes. La matriz relaciona esas responsabilidades con los aspectos
del sprint y complementa la evidencia de autoría de los repositorios.

**Leyenda:** L = responsable principal del aspecto según las actividades
reportadas; C = colaboración documentada; — = sin responsabilidad
específica atribuida para ese aspecto en las fuentes consultadas.

| **Team Member** | **GitHub Username** | **Android UI & Navigation** | **Backend, Network & Deployment** | **Wireflows & User Flows** | **Architecture & Report Consistency** | **Landing Evidence & Configuration Documentation** |
|:----------------|:--------------------|:--------------------------:|:--------------------------------:|:-------------------------:|:-------------------------------------:|:--------------------------------------------------:|
| Fuentes Alvarez, Angiela Stephany | angielafuentes | — | — | — | C | L |
| Guillen Giraldo, Mike Dylan | FulLHous | L | C | — | — | — |
| Mendoza Machoa, Lionel Snayder | mendozalionel745-ctrl | C | L | — | — | — |
| Pacheco Lavado, Rafael Agustin | RafaelAgustin21 | — | — | L | — | — |
| Quiliano Motta, Kirk Douglas | Kirkcito | — | — | — | L | C |

- **Angiela:** revisión de observaciones del docente en 3.1.3 y 4.1,
  organización y carga de evidencias de la landing, estructura de recursos
  gráficos y referencias HTML; preparación de la rama
  `fix/professor-feedback` desde `develop` para integración mediante PR.
- **Dylan:** desarrollo visual y funcional de la aplicación Android con
  Jetpack Compose, pantallas de varios bounded contexts, navegación y
  experiencia de usuario; despliegue en Firebase según el reporte.
- **Lionel:** despliegue de ASP.NET Core y MySQL en Railway, capa de red
  Retrofit, integración y validación de Sign-In y Sign-Up con la API,
  configuración JWT y resolución de conflictos de integración.
- **Rafael:** corrección de Wireflows y User Flows de 3.1.4.2 y 3.1.4.4;
  actualización de UG-03 a UG-07, decisiones, validaciones, alternativas,
  descripciones y recursos gráficos, con registro de cambios en GitHub.
- **Kirk:** revisión de carátula y Capítulo I, coherencia entre problema,
  propuesta de valor y alcance; mantenimiento de Collaboration Insights
  y Student Outcome y revisión de arquitectura estratégica y diseño UI.

Las contribuciones adicionales de Android, Flutter y landing
identificadas en GitHub se detallan en 4.2.2.4 y 4.2.2.9. El alcance de
las responsabilidades documentales comprende la revisión de artefactos
previos para AV2 y se distingue de las historias de desarrollo móvil.

#### 4.2.2.3. Sprint Backlog 2

<a id="4-2-2-3-sprint-backlog-2"></a>

El alcance mantiene los identificadores, prioridades y estimaciones del
Product Backlog. El tablero de referencia es
[Trello — Aplicaciones Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles).

**Historias incluidas en el Sprint 2**

| **Story ID** | **Title**                                                                   | **Priority** | **Epic** | **Story Points** |
|:-------------|:----------------------------------------------------------------------------|:------------:|:--------:|:----------------:|
| US11         | Consultar indicadores de desempeño                                          |     Alta     |   EP06   |        5         |
| US12         | Generar reportes de desempeño                                               |     Alta     |   EP06   |        8         |
| US13         | Recibir alertas sobre eventos relevantes                                    |     Alta     |   EP07   |        5         |
| US07         | Registrar y realizar seguimiento de riesgos                                 |     Alta     |   EP03   |        5         |
| US09         | Centralizar documentos de los proyectos                                     |    Media     |   EP05   |        5         |
| SP01         | Investigar estrategia de persistencia y sincronización de información móvil |     Alta     |   EP07   |        \-        |
| SP02         | Investigar tecnología externa para notificaciones móviles                   |     Alta     |   EP07   |        \-        |

**Actividades técnicas identificadas en el código**

| **Story** | **Actividad** | **Descripción y referencia verificable** |
|:----------|:--------------|:-----------------------------------------|
| US11 | Calcular y presentar indicadores. | Android: AnalyticsViewModel combina información de proyectos, tareas, riesgos e hitos. Flutter: analytics_controller.dart y analytics_screen.dart. |
| US12 | Construir el contenido exportable del portafolio. | PortfolioReportExporter.kt y portfolio_report_exporter.dart generan indicadores en formato CSV o resumen de texto. |
| US07 | Gestionar y presentar riesgos. | Android: RiskMatrixScreen, RiskDao y OfflineFirstRiskRepository; commits 296b277 y 8a65627. Flutter: risk_matrix_screen.dart y commit 873f2da. |
| US13 | Mostrar alertas derivadas de riesgos. | AnalyticsViewModel deriva riesgos críticos y proyectos con exposición; se distingue de un servicio externo de entrega de notificaciones. |
| SP01 | Explorar persistencia móvil. | Android incorpora Room y repositorios de riesgos con persistencia local; su presencia en el código evidencia la alternativa implementada. |

Estas actividades se reconstruyen desde las fuentes de implementación.
No constituyen un registro de estimaciones en horas, asignaciones o
estados de tarjetas del tablero. Los resultados de investigación de los
spikes se distinguen de la presencia de una tecnología en el producto.

**Actividades de soporte documentadas para AV2**

| **Actividad transversal** | **Responsable reportado** | **Trabajo realizado** |
|:--------------------------|:---------------------------|:-----------------------|
| Integración y despliegue | Lionel Mendoza Machoa | Backend y MySQL en Railway; Retrofit, Sign-In/Sign-Up, JWT y resolución de conflictos. |
| Interfaz y publicación Android | Guillen Giraldo, Mike Dylan | Pantallas y navegación con Jetpack Compose, desarrollo de varios bounded contexts y despliegue en Firebase. |
| Corrección de flujos UX | Pacheco Lavado, Rafael Agustin | Actualización de UG-03–UG-07, validaciones, rutas alternativas, descripciones y recursos de Wireflows y User Flows. |
| Revisión de arquitectura e informe | Quiliano Motta, Kirk Douglas | Coherencia de Capítulo I, arquitectura estratégica, diseño UI y apartados de colaboración y Student Outcome. |
| Evidencias y documentación de configuración | Fuentes Alvarez, Angiela Stephany | Revisión de 3.1.3 y 4.1, carga y organización de imágenes y referencias HTML. |

La asignación de estas actividades procede del Reporte de Participación
AV2. Su clasificación transversal evita adjudicarles identificadores de
User Stories o de tarjetas que el reporte no especifica.


#### 4.2.2.4. Development Evidence for Sprint Review

<a id="4-2-2-4-development-evidence-for-sprint-review"></a>

Los siguientes commits documentan avances de Android, Flutter y landing.
La columna de rama identifica su integración en el historial consultado
de main; las ramas de trabajo se identifican mediante los Pull Requests
en 4.2.2.9. Las fechas corresponden al committer en UTC.

| **Repository** | **Branch** | **Commit ID** | **Commit Message** | **Commit Message Body** | **Committed on (Date)** |
|:---------------|:-----------|:--------------|:-------------------|:------------------------|:------------------------|
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [a2595b0](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/a2595b03abdaa10db1275c95eb27fff84143451e) | feat(ass): implement AnalyticsViewModel to calculate real cross-module KPIs from PTO and GRO data | Sin cuerpo adicional. | 2026-11-07 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [296b277](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/296b2776187f55ac08039db7525a2035fc0bc960) | feat(gro): build interactive Risk Matrix UI with i18n, a11y and swipe-to-resolve gestures | Sin cuerpo adicional. | 2026-11-05 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [8a65627](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/8a65627cdab5a4ea78b0a8717152beb873cea214) | feat(gro): implement Room local database and offline-first repositories for risks and milestones | Sin cuerpo adicional. | 2026-11-05 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [9d3de76](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/9d3de76f5ffabfa467c671f57bcd886d0508e673) | feat(gro): implement GroViewModel, UDF state management and navigation for interactive B2B dashboards | Sin cuerpo adicional. | 2026-11-06 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [09ffd31](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/09ffd31ccce2cc412c1368926987546e2c107111) | feat(android): connect Sign-In and Sign-Up flows with Railway backend and fix JWT token settings | Sin cuerpo adicional. | 2026-11-10 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | main (historial integrado) | [b14932e](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/b14932e9c724ae52a9e2234076dacbd4145e54be) | Connection-backend-and-frontend | Sin cuerpo adicional. | 2026-11-11 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | main (historial integrado) | [9dd42dd](https://github.com/MDEPS-Team/MDEPS-flutter/commit/9dd42dde61e315de25c1814ac42f3a58e77286ef) | feat(ass): add advanced analytics dashboard | Period chips, efficiency trend and health donut charts, KPI cards, budget and capacity breakdowns, risk drill-down and export sheet. | 2026-11-10 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | main (historial integrado) | [4a6de8d](https://github.com/MDEPS-Team/MDEPS-flutter/commit/4a6de8db12eedc4414c244a62edc987bcbae32ad) | feat(ass): add analytics controller and report exporter | Period-scoped KPIs (efficiency, SPI/CPI, budget, health, capacity) aggregating PTO and GRO data, and the executive export builder. | 2026-11-10 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | main (historial integrado) | [873f2da](https://github.com/MDEPS-Team/MDEPS-flutter/commit/873f2da91c639d2729871300cf2f7f47778c1f3c) | feat(gro): add governance hub, risk matrix and milestone timeline | Compliance hero, frameworks, bandwidth, optimization, budget and policy toggles, swipe-to-resolve risks and toggleable gate timeline. | 2026-11-10 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | main (historial integrado) | [e89023b](https://github.com/MDEPS-Team/MDEPS-flutter/commit/e89023b005f5608d29de7470ede96a5f514728b4) | test: cover auth, navigation, profile and layout overflow | Registration validation, five-tab tour, language switch, profile modals and logout, project hub to kanban, and phone-width overflow smoke tests in light and dark themes. | 2026-11-10 |
| [MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | main (historial integrado) | [a58b55f](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/a58b55f8971486baaf6da1176d2ab7f7576cceb9) | feat: rediseño "Observatorio" de la landing con orrery 3D | - Hero con vista 3D del portafolio en canvas (sin librerías): órbitas = avance,   luz = salud; arrastre, teclado, inclinación con scroll, chips y lectura. - Orrery narrativo en "Resultados" que se ordena con el scroll. - Carrusel 3D de módulos con tarjetas que giran (frente/reverso). - Asistente IA accesible (tabs con flechas, recorrido pausable), tablero   con valores que voltean y pronóstico a escala con fechas localizadas. - Sistema de tokens plate/paper, tema claro/oscuro sin destello, foco   visible, skip link, prefers-reduced-motion, objetivos táctiles de 44px. - Imágenes a WebP con dimensiones (5,8 MB -> 0,35 MB); sin 404 de i18n. - Registro rediseñado con validación accesible y plan preseleccionado. - Copy: precios reescritos para un PMO SaaS (borrador), enlaces muertos   eliminados, PRODUCT.md, DESIGN.md y brief de Impeccable. | 2026-11-05 |

El backend consultado conserva como último commit ee8bf96 del
2026-10-05. Sus servicios se utilizan como base previa; no se atribuyen
nuevos commits del backend al intervalo documental del Sprint 2.

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

<a id="4-2-2-5-testing-suite-evidence-for-sprint-review"></a>

La suite de backend relacionada con US11 se incorporó mediante
ff70649 el 2026-10-05. Incluye SummaryKpisTests, PortfolioRoiTests,
AnalyticsDashboardRepositoryIntegrationTests y el escenario BDD
analytics-dashboard.feature con sus definiciones AnalyticsDashboardSteps.
El código Gherkin, la descripción de los Steps y la captura de cuatro
pruebas satisfactorias se conservan en **4.2.1.5**, sin duplicar esa
evidencia ni atribuirle una ejecución nueva durante el Sprint 2.

En Flutter, el commit
[e89023b](https://github.com/MDEPS-Team/MDEPS-flutter/commit/e89023b)
del 2026-11-10 incorpora test/widget_test.dart. El archivo contiene
pruebas de widgets para acceso, registro, navegación, idioma, perfil,
pantallas secundarias y apertura de proyectos/Kanban.

| **Tipo** | **Escenario inspeccionado** | **Resultado esperado definido en el código** |
|:---------|:---------------------------|:---------------------------------------------|
| Widget test | Login, onboarding y recorrido de cinco pestañas. | Encontrar los encabezados de Home, Projects, Analytics, Governance y Profile. |
| Widget test | Pantallas secundarias en temas claro y oscuro. | Abrir pantallas, incluida la matriz de riesgos, y comprobar textos esperados sin errores de layout. |
| Widget test | Cambio de idioma desde el perfil. | Mostrar las etiquetas de navegación en inglés. |
| Widget test | Perfil y cierre de sesión. | Mostrar los diálogos de edición y cierre; regresar al acceso después de confirmar. |

La inspección acredita la existencia y las aserciones del código de
pruebas; se diferencia del resultado de una ejecución. Las pruebas de
interfaz no sustituyen pruebas de integración del backend ni demuestran
por sí solas la aceptación completa de US11–US13, US07 y US09.

#### 4.2.2.6. Execution Evidence for Sprint Review

<a id="4-2-2-6-execution-evidence-for-sprint-review"></a>

Las fuentes inspeccionadas presentan las siguientes vistas y mecanismos.
La descripción corresponde al código de las versiones consultadas.

| **User Story** | **Vista o funcionalidad identificada** | **Alcance documentado** |
|:---------------|:---------------------------------------|:------------------------|
| US11 | Analytics en Android y Flutter. | Indicadores de eficiencia, avance, riesgos y proyectos; Android combina repositorios locales y datos remotos en AnalyticsViewModel. |
| US12 | Exportación de indicadores. | Android escribe CSV o texto en caché y obtiene una URI con FileProvider. Flutter construye contenido CSV/texto. |
| US07 | Matriz de riesgos y gobernanza. | Pantallas de riesgos, severidad y seguimiento; Android incorpora persistencia Room. |
| US13 | Indicadores de alerta del portafolio. | Cálculo de riesgos críticos y proyectos con exposición; este comportamiento se distingue de notificaciones push externas. |

En PortfolioReportExporter.kt, la opción denominada PDF_SUMMARY genera
un archivo .txt. El exportador Flutter utiliza csv o summary y nombres
.csv o .txt. Por ello, esta evidencia describe CSV y texto; no se
presenta como generación de PDF o XLSX.

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

<a id="4-2-2-7-services-documentation-evidence-for-sprint-review"></a>

La API del backend disponible al corte conserva los servicios de
Analytics y Reports incorporados antes del Sprint 2. Los siguientes
contratos proceden de sus controladores, no de solicitudes ejecutadas
durante esta revisión.

| **Story** | **HTTP Method** | **Endpoint** | **Parameters** | **Request** | **Response documentado** |
|:----------|:---------------|:-------------|:---------------|:------------|:-------------------------|
| US11 | GET | /api/v1/analytics | Sin parámetros de entrada. | GET /api/v1/analytics | HTTP 200: colección de AnalyticsDashboardResource. |
| US12 | GET | /api/v1/reports | Sin parámetros de entrada. | GET /api/v1/reports | HTTP 200: colección de ReportResource. |

GET /api/v1/reports consulta reportes existentes; la exportación móvil
descrita en 4.2.2.6 es una operación distinta.

**Repositorio:** [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End).

**Commit de origen de los servicios:**
[062e857](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/062e857),
2026-10-04 (UTC), feat: backend migration.

**Swagger registrado en las evidencias del informe:**
https://mdeps-back-end-production.up.railway.app/swagger

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

<a id="4-2-2-8-software-deployment-evidence-for-sprint-review"></a>

Se distinguen la integración del código, la preparación de artefactos y
la publicación efectiva de cada componente.

| **Producto** | **Preparación e integración identificada** | **Referencia** |
|:-------------|:-------------------------------------------|:---------------|
| Landing Page | Rediseño incorporado a develop y posteriormente a main. | PR #2 y #3 de MDEPS-Landing-page, integrados el 2026-11-07 y 2026-11-10 (UTC). |
| Backend | Dockerfile .NET 10 ya incorporado en TB1 y referencia histórica al dominio Railway. | 4.1.4 y 4.2.1.8. |
| Android | Cambios de conexión con el backend e integración en main. | Commits 09ffd31 y b14932e; PR #9 y #10. |
| Flutter | Integración de interfaz, navegación y pruebas en main. | PR #4 y #5, integrados el 2026-11-10 y 2026-11-11 (UTC). |

Las fechas de integración anteriores pertenecen a GitHub; no equivalen
a fechas de publicación de la landing o de distribución de APK.

**Actividades de despliegue declaradas en AV2**

El Reporte de Participación atribuye a Lionel el despliegue integral del
backend ASP.NET Core y la base de datos MySQL en Railway, junto con la
configuración de variables de entorno JWT. También registra la
integración funcional y validación de Sign-In y Sign-Up entre Android y
la API real. Estas actividades pueden realizarse en la plataforma de
despliegue sin producir un nuevo commit del backend.

El mismo reporte atribuye a Dylan el despliegue en Firebase. La
plataforma queda identificada por esta declaración, que no especifica
el servicio concreto de Firebase ni el mecanismo de distribución de APK.


#### 4.2.2.9. Team Collaboration Insights during Sprint

<a id="4-2-2-9-team-collaboration-insights-during-sprint"></a>

El intervalo documental comprende actividad posterior a TB1 hasta los
últimos commits consultados del 2026-11-11. Se cuentan commits del
historial de main, incluidos merges. Los Pull Requests abiertos y los
integrados se presentan por separado.

| **Repository** | **Commits** | **PR abiertos en el intervalo** | **PR integrados** |
|:---------------|:-----------:|:------------------------------:|:----------------:|
| MDEPS-Back-End | 0 | 0 | 0 |
| MDEPS-Front-End | 53 | 10 | 9 |
| MDEPS-flutter | 44 | 5 | 5 |
| MDEPS-Landing-page | 5 | 2 | 2 |
| **Total** | **102** | **17** | **16** |

**Participación registrada**

| **Cuenta GitHub** | **Commits** | **PR abiertos** |
|:------------------|:-----------:|:---------------:|
| FulLHous | 56 | 2 |
| mendozalionel745-ctrl | 45 | 14 |
| mendozalionel740-dev | 1 | 1 |
| angielafuentes | 0 | 0 |
| RafaelAgustin21 | 0 | 0 |
| Kirkcito | 0 | 0 |

La cuenta mendozalionel740-dev se mantiene separada para evitar atribuir
su actividad a otra identidad sin verificación.

**Participación documentada en el Reporte de Participación AV2**

| **Integrante** | **Aporte en AV2** |
|:---------------|:-----------------|
| Fuentes Alvarez, Angiela Stephany | Correcciones de 3.1.3 y 4.1, organización de recursos y evidencias visuales de la landing y preparación de cambios en fix/professor-feedback. |
| Guillen Giraldo, Mike Dylan | Team Leader; desarrollo de interfaz Android con Jetpack Compose, pantallas, bounded contexts, navegación y despliegue en Firebase. |
| Mendoza Machoa, Lionel Snayder | Despliegue en Railway de backend y MySQL, Retrofit en Android, integración de autenticación, configuración JWT y resolución de conflictos. |
| Pacheco Lavado, Rafael Agustin | Corrección de diagramas Wireflow y User Flow, UG-03–UG-07, validaciones y rutas alternativas; actualización de descripciones y recursos gráficos en GitHub. |
| Quiliano Motta, Kirk Douglas | Revisión de Capítulo I, coherencia del producto, Collaboration Insights y Student Outcome; revisión de arquitectura estratégica y diseño UI. |

Los ceros del recuento anterior se limitan a los cuatro repositorios de
producto y al intervalo consultado. El reporte de AV2 documenta también
trabajo en el repositorio del informe y en artefactos de diseño.

**Ramas de colaboración identificadas**

Android registra Pull Requests desde feature/iam, feature/gro,
feature/core-integration, feature/home-project-improvements,
feature/android-network-iam y feature/Connection-backend-and-frontend.
Flutter utiliza feature/flutter-core-arch, feature/flutter-iam-ui,
feature/flutter-pm-ui y feature/flutter-figma-ui. La landing integra
feat/landing-3d-redesign hacia develop y posteriormente develop hacia main.

**Análisis de colaboración**

La mayor actividad de código se concentra en las aplicaciones móviles.
FulLHous y mendozalionel745-ctrl registran cambios de interfaz,
integración, persistencia y analítica. La landing incorpora un rediseño
y el código del backend mantiene la base previa, mientras el reporte de
AV2 registra labores de despliegue en Railway e integración con Android.
La participación de Rafael, Kirk y Angiela en correcciones de flujos,
arquitectura y documentación complementa el desarrollo de producto y
queda descrita por integrante en el reporte de participación. Android PR #8 figura cerrado sin
integración y no se cuenta como PR integrado. Los recuentos no equivalen
a esfuerzo, horas ni calidad individual; tampoco incluyen aportes fuera
de estos repositorios, como entrevistas, diseño o documentación.

**Historiales y Pull Requests:**
[Android](https://github.com/MDEPS-Team/MDEPS-Front-End/pulls?q=is%3Apr),
[Flutter](https://github.com/MDEPS-Team/MDEPS-flutter/pulls?q=is%3Apr),
[Landing Page](https://github.com/MDEPS-Team/MDEPS-Landing-page/pulls?q=is%3Apr)
y [Backend](https://github.com/MDEPS-Team/MDEPS-Back-End/commits/main).

------------------------------------------------------------------------

### 4.2.3. Sprint 3 — TB2

<a id="4-2-3-sprint-3"></a>

El tercer sprint corresponde a la preparación de la entrega final TB2.
Su alcance conserva las cinco historias asignadas en el Product Backlog:
US08, US14, US06, US10 y US15, con un total de **26 Story Points**.
El propósito es integrar la gestión de capacidad, el acceso móvil a
proyectos, la comunicación de bloqueos, la captura de evidencias y el
control de acceso por roles dentro de una experiencia consistente.

La documentación distingue el compromiso del sprint de los componentes
ya presentes en las versiones consultadas. El historial de las ramas
main mantiene las versiones descritas en AV2; por ello, los componentes
reutilizados se identifican como base técnica y no como nuevos avances
producidos durante el Sprint 3.

#### 4.2.3.1. Sprint Planning 3

<a id="4-2-3-1-sprint-planning-3"></a>

La programación siguiente es referencial y posterior al corte documental
utilizado para AV2. La capacidad se alinea con las historias del backlog.

| **Sprint #** | **Sprint 3** |
|:-------------|:-------------|
| **Date** | 2026-11-12 (programación referencial). |
| **Time** | 08:00 PM (hora de Lima; horario referencial). |
| **Location** | Reunión virtual (modalidad referencial). |
| **Prepared By** | Equipo MDEPS (propuesta de planificación). |
| **Attendees (to planning meeting)** | Participantes previstos: Fuentes Alvarez, Angiela Stephany; Guillen Giraldo, Mike Dylan; Mendoza Machoa, Lionel Snayder; Pacheco Lavado, Rafael Agustin; Quiliano Motta, Kirk Douglas. |
| **Sprint 2 Review Summary** | AV2 reúne interfaces Android y Flutter, navegación, persistencia e integración Android con la API. El reporte de participación registra despliegue en Railway y Firebase. El código consultado distingue exportación CSV/texto de PDF y cámara Android de cámara simulada Flutter. Las evidencias del Sprint 2 se presentan en 4.2.2. |
| **Sprint 2 Retrospective Summary** | La revisión documental identifica como oportunidades conservar trazabilidad entre historias, plataformas y versiones; separar pruebas definidas de pruebas ejecutadas; y vincular cada evidencia a su resultado y fecha. Estas conclusiones orientan la preparación final y no representan una transcripción de una ceremonia. |
| **Sprint 3 Goal** | Permitir que el Project Manager consulte proyectos desde el móvil y gestione la capacidad de sus recursos, mientras los miembros comunican bloqueos y adjuntan evidencias y el administrador controla el acceso por roles. El cumplimiento se evaluará mediante las historias aceptadas respecto de las cinco comprometidas, considerando los dos escenarios de aceptación de cada historia. |
| **Sprint 3 Velocity** | 26 Story Points como capacidad de referencia para el alcance seleccionado. |
| **Sum of Story Points** | 26 Story Points: US08 (8), US14 (5), US06 (3), US10 (5), US15 (5). |

El plan prioriza las dependencias entre consulta de proyectos, tareas y
evidencias. La comprobación de permisos atraviesa esos recorridos;
la asignación de recursos debe evaluar tanto disponibilidad como
sobrecarga y la consulta móvil debe contrastar información local y remota.

#### 4.2.3.2. Aspect Leaders and Collaborators

<a id="4-2-3-2-aspect-leaders-and-collaborators"></a>

La matriz propone continuidad respecto de las responsabilidades
registradas en el Reporte de Participación AV2, descritas en 4.2.2.2.
Es una distribución de trabajo para el Sprint 3, diferenciada de la
autoría y de las actividades ya ejecutadas en AV2.

**Leyenda:** L = liderazgo propuesto; C = colaboración propuesta.

| **Team Member** | **Mobile UI & Integration** | **API, Access & Deployment** | **UX Flows & Acceptance Traceability** | **Architecture & Consistency** | **Configuration Documentation & Evidence** |
|:----------------|:--------------------------:|:---------------------------:|:------------------------------------:|:------------------------------:|:-----------------------------------------:|
| Fuentes Alvarez, Angiela Stephany | C | C | C | C | L |
| Guillen Giraldo, Mike Dylan | L | C | C | C | C |
| Mendoza Machoa, Lionel Snayder | C | L | C | C | C |
| Pacheco Lavado, Rafael Agustin | C | C | L | C | C |
| Quiliano Motta, Kirk Douglas | C | C | C | L | C |

La propuesta mantiene la participación compartida en integración y
validación, mientras asigna un referente por aspecto. Su ejecución debe
relacionarse con las tareas y contribuciones documentadas del sprint.

#### 4.2.3.3. Sprint Backlog 3

<a id="4-2-3-3-sprint-backlog-3"></a>

El Sprint Backlog conserva los identificadores, prioridades y puntos de
la sección 2.4.3. El tablero del proyecto es
[Trello — Aplicaciones Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles).

| **Story ID** | **Title** | **Priority** | **Epic** | **Story Points** |
|:-------------|:----------|:------------:|:--------:|:----------------:|
| US08 | Asignar recursos considerando su capacidad | Alta | EP04 | 8 |
| US14 | Consultar información de proyectos desde un dispositivo móvil | Alta | EP07 | 5 |
| US06 | Comunicar bloqueos y observaciones de una tarea | Media | EP02 | 3 |
| US10 | Registrar evidencia utilizando un recurso del dispositivo | Media | EP05 | 5 |
| US15 | Gestionar roles y permisos | Media | EP08 | 5 |
| **Total** | | | | **26** |

**Descomposición técnica del trabajo**

| **Story** | **Actividad de ingeniería** | **Resultado a comprobar** |
|:----------|:----------------------------|:--------------------------|
| US08 | Conectar la vista de capacidad con la información de recursos y proyectos. | Consultar disponibilidad y asignaciones consistentes con los datos del portafolio. |
| US08 | Validar una nueva asignación y recalcular la capacidad comprometida. | Registrar la asignación y detectar cuando exceda la capacidad disponible. |
| US14 | Integrar listado y detalle de proyectos con el repositorio móvil. | Consultar los proyectos del usuario autorizado. |
| US14 | Comprobar actualización local desde la fuente central con conectividad. | Recuperar cambios remotos y reflejarlos en la consulta móvil. |
| US06 | Registrar el motivo de bloqueo asociado a una tarea. | Recuperar el bloqueo y su relación con la tarea después del registro. |
| US06 | Registrar y consultar comentarios del historial de la tarea. | Conservar el contenido y la asociación de cada comentario. |
| US10 | Integrar captura mediante el recurso del dispositivo y asociarla a proyecto o tarea. | Obtener una evidencia válida y recuperar su asociación desde el flujo de trabajo. |
| US10 | Validar permisos del recurso y la cancelación del flujo. | Denegar la captura sin permiso y conservar la información existente. |
| US15 | Aplicar asignación de roles y permisos a un usuario registrado. | Conservar el rol asignado y sus permisos asociados. |
| US15 | Validar autorización en las operaciones protegidas. | Rechazar acciones no autorizadas sin exponer ni modificar el recurso protegido. |

La tabla descompone los escenarios existentes de 2.4.1 en trabajo técnico;
no atribuye identificadores, horas o estados de tarjetas de Trello a
actividades que no figuran en las fuentes consultadas.

#### 4.2.3.4. Development Evidence for Sprint Review

<a id="4-2-3-4-development-evidence-for-sprint-review"></a>

La revisión de las ramas principales no identifica nuevos commits
posteriores a las versiones documentadas para AV2. Se conservan las
siguientes referencias como base de comparación de la entrega final.

| **Repository** | **Branch** | **Baseline Commit** | **Commit Message** | **Committed on (UTC)** |
|:---------------|:-----------|:--------------------|:-------------------|:-----------------------|
| MDEPS-Back-End | main | [ee8bf96](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9) | Merge pull request #1 from MDEPS-Team/feature/4.2.1.5-testing | 2026-10-05 |
| MDEPS-Front-End | main | [6bcaad1](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/6bcaad1) | Merge pull request #10 from MDEPS-Team/feature/Connection-backend-and-frontend | 2026-11-11 |
| MDEPS-flutter | main | [c26c691](https://github.com/MDEPS-Team/MDEPS-flutter/commit/c26c691) | Merge pull request #5 from MDEPS-Team/develop | 2026-11-11 |
| MDEPS-Landing-page | main | [9c3c684](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/9c3c684) | Merge pull request #3 from MDEPS-Team/develop | 2026-11-10 |

**Trazabilidad de la base técnica**

| **Story** | **Componente inspeccionado** | **Alcance observado en el código** |
|:----------|:----------------------------|:----------------------------------|
| US08 | ResourcePlanningController y ResourcePlanningDashboardResource, backend. | Consulta del resumen de recursos, utilización por departamento, asignaciones y brechas de capacidad. El controlador expone GET. |
| US14 | ApiBackedProjectRepository, Android. | Consulta local de proyectos, refreshFromRemote y syncProject mediante la API; actualización de proyectos y tareas en el repositorio local. |
| US06 | Task y CollaborationTaskResource. | Android mantiene estado, descripción y responsable. El recurso de la API incluye un contador Comments; un contador no representa el contenido de un historial de comentarios. |
| US10 | CameraScreen, ProjectDetailScreen y Task.evidencePhotoUri, Android. | Captura CameraX, solicitud de permiso CAMERA, archivo JPG en caché y asociación de una URI a la tarea. |
| US10 | EvidenceCameraScreen, Flutter. | Interfaz de cámara simulada que devuelve una referencia mock-evidence; no utiliza un plugin de cámara física. |
| US15 | Modelo User y RegistrationDraft, Flutter; controladores de backend. | Existen campos de rol en los modelos. Su presencia se distingue de la asignación administrativa de permisos y su aplicación en cada operación. |

Estos elementos permiten delimitar el trabajo de integración y las
comprobaciones de aceptación sin presentar la base de AV2 como un
incremento nuevo del Sprint 3.

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

<a id="4-2-3-5-testing-suite-evidence-for-sprint-review"></a>

La validación se deriva de los criterios de aceptación de las cinco
historias. La siguiente tabla especifica los resultados esperados;
no representa resultados de pruebas ejecutadas.

| **Story** | **Comprobación funcional o de integración** | **Resultado esperado** |
|:----------|:-------------------------------------------|:-----------------------|
| US08 | Asignar un recurso disponible. | Persistir la asignación y actualizar la capacidad comprometida. |
| US08 | Evaluar una asignación superior a la disponibilidad. | Identificar la condición de sobrecarga. |
| US14 | Consultar proyectos con acceso autorizado. | Mostrar los proyectos bajo responsabilidad del usuario. |
| US14 | Sincronizar después de un cambio remoto. | Actualizar la información local con los datos de la fuente central. |
| US06 | Registrar un bloqueo con su motivo. | Conservar el bloqueo vinculado a la tarea. |
| US06 | Registrar un comentario y consultar el historial. | Recuperar el comentario asociado a la tarea. |
| US10 | Capturar evidencia con permiso. | Asociar la evidencia válida al proyecto o tarea seleccionados. |
| US10 | Intentar capturar sin autorización del recurso. | No realizar la captura ni alterar los datos existentes. |
| US15 | Asignar un rol válido a un usuario registrado. | Registrar el rol y los permisos asociados. |
| US15 | Ejecutar una operación sin permiso. | Rechazar la operación y conservar el recurso protegido. |

**Especificaciones de aceptación Gherkin**

Los siguientes escenarios expresan comprobaciones para la validación
final. Son especificaciones documentales, diferenciadas de archivos
.feature y Step Definitions implementados y ejecutados.

```gherkin
Feature: Mobile portfolio operations and access control

  Scenario: Detect resource over-allocation
    Given a resource has a defined available capacity
    When a project assignment exceeds that capacity
    Then the system identifies the over-allocation condition

  Scenario: Refresh project information from the central service
    Given an authorized project manager has local project information
    And the central service contains a newer project update
    When the connected mobile application synchronizes
    Then the local project information reflects the central update

  Scenario: Preserve a task comment in its history
    Given a team member has access to a project task
    When the member registers a comment for that task
    Then the comment is retained in the task history

  Scenario: Deny evidence capture without device permission
    Given access to the device camera is not authorized
    When the team member attempts to capture evidence
    Then no evidence is captured
    And the existing task information remains unchanged

  Scenario: Reject an operation without the required permission
    Given a registered user does not have permission for an operation
    When the user requests that protected operation
    Then the system rejects the operation
    And the protected information remains unchanged
```

Como regresión preexistente, Flutter contiene test/widget_test.dart,
incorporado en e89023b y descrito en 4.2.2.5. Esa suite aborda navegación,
registro, perfil e interfaz; no se atribuye a ella una nueva ejecución ni
la cobertura integral de los escenarios anteriores. Las pruebas de
Analytics de 4.2.1.5 se mantienen vinculadas a US11.

#### 4.2.3.6. Execution Evidence for Sprint Review

<a id="4-2-3-6-execution-evidence-for-sprint-review"></a>

Los recorridos de validación final conectan las funcionalidades del
sprint con sus condiciones de aceptación. La base inspeccionada presenta
los siguientes mecanismos por plataforma.

| **Recorrido** | **Android** | **Flutter / backend** |
|:--------------|:------------|:----------------------|
| Consulta móvil y sincronización (US14) | ApiBackedProjectRepository combina consulta local y recuperación remota. | Flutter dispone de InMemoryProjectRepository con datos de demostración; su almacenamiento en memoria se distingue de persistencia y sincronización con la API. |
| Captura de evidencia (US10) | ProjectDetailScreen solicita permiso CAMERA, abre CameraScreen y registra la URI en la tarea. | EvidenceCameraScreen devuelve una referencia simulada y una miniatura gráfica. |
| Bloqueos y observaciones (US06) | Task incorpora estado y descripción; esos campos no acreditan un historial de bloqueos y comentarios. | La API de tareas expone un contador de comentarios; la persistencia del contenido requiere un recorrido específico de aceptación. |
| Recursos y capacidad (US08) | El recorrido de usuario debe relacionar la asignación con su capacidad disponible. | El backend expone la consulta ResourcePlanningDashboardResource con asignaciones y capacidad; la consulta es distinta de registrar una nueva asignación. |
| Roles y permisos (US15) | La validación contempla cada operación protegida, además del acceso inicial. | Los campos de rol del modelo no equivalen a autorización administrativa. Los controladores de ResourcePlanning y TaskCollaboration consultados utilizan AllowAnonymous. |

El archivo de cámara Android utiliza el directorio de caché y produce
una URI local. Este mecanismo debe distinguirse de la carga de evidencia
a un servidor o su conservación permanente entre dispositivos. La
validación de cada plataforma debe respetar estas diferencias.

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

<a id="4-2-3-7-services-documentation-evidence-for-sprint-review"></a>

Los contratos siguientes proceden de la base del backend consultada.
Las respuestas se describen según el código del controlador y no se
presentan como llamadas ejecutadas durante el Sprint 3.

| **Story / relación** | **HTTP Method** | **Endpoint** | **Parameters / body** | **Respuesta definida en código** |
|:---------------------|:---------------|:-------------|:----------------------|:--------------------------------|
| US08: consulta de capacidad | GET | /api/v1/resource-planning | Sin parámetros de entrada. | HTTP 200: colección de ResourcePlanningDashboardResource. |
| US14: consulta de proyectos | GET | /api/v1/projects | Sin parámetros de entrada. | HTTP 200: colección de ProjectResource. |
| US14: detalle de proyecto | GET | /api/v1/projects/{id} | id entero en la ruta. | HTTP 200: ProjectResource; HTTP 404 si no existe. |
| Consulta de tareas asociadas al trabajo de US06 | GET | /api/v1/tasks | boardId entero opcional; scope opcional. Con scope=collaboration o boardId se consultan tareas colaborativas. | HTTP 200: colección de tareas del ámbito seleccionado. |
| Actualización general de tareas | PUT | /api/v1/tasks/{id} | id entero y UpdateCollaborationTaskResource en el cuerpo. | HTTP 200: tarea actualizada; HTTP 404 si no existe. |

ResourcePlanningDashboardResource incluye SummaryKpis, DepartmentCapacity,
Allocations y CapacityGaps. UpdateCollaborationTaskResource contiene
BoardId, Project, Title, Description, Assignee y sus atributos visuales,
Status, Priority y PriorityColor, Completed, Comments, Attachments,
DueDate, Progress y Department. Comments y Attachments son contadores;
no representan por sí mismos un servicio de historial o carga de archivos.

**Sintaxis de consulta para la validación de los contratos:**

```http
GET /api/v1/resource-planning
GET /api/v1/projects
GET /api/v1/tasks?scope=collaboration
```

El código de los controladores pertenece a la implementación previa
incorporada en 062e857, no a un commit nuevo del Sprint 3.

**Repositorio:** [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End).

**Swagger registrado en las evidencias previas:**
https://mdeps-back-end-production.up.railway.app/swagger

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

<a id="4-2-3-8-software-deployment-evidence-for-sprint-review"></a>

La preparación de la entrega final contempla la disponibilidad de la
landing, el backend con documentación pública, la base de datos y la
distribución de las aplicaciones mediante Firebase App Distribution u
otro servicio similar, conforme al enunciado de TB2.

| **Componente** | **Base documentada** | **Comprobación para la entrega final** |
|:---------------|:---------------------|:--------------------------------------|
| Landing Page | Repositorio MDEPS-Landing-page y despliegue GitHub Pages descrito en el informe. | Acceso público a la versión final y carga de recursos y enlaces. |
| Backend | ASP.NET Core con contenedor .NET 10; despliegue Railway declarado en AV2. | Disponibilidad de la API y su documentación pública con la versión distribuida a los clientes. |
| Base de datos | MySQL en Railway declarado en AV2. | Persistencia y recuperación de los datos utilizados en los flujos de validación. |
| Android | Proyecto Kotlin/Jetpack Compose; despliegue en Firebase declarado por Dylan en AV2. | Identificación de versión, artefacto distribuido, servicio utilizado e instalación en dispositivo físico. |
| Flutter | Proyecto multiplataforma integrado en main en AV2. | Generación y distribución del artefacto final, instalación y ejecución de los flujos comprometidos. |

La declaración de Firebase del reporte AV2 no identifica específicamente
Firebase App Distribution. La preparación del contenedor, un merge de
código o una compilación local son registros distintos de la publicación
y distribución final de las aplicaciones.

#### 4.2.3.9. Team Collaboration Insights during Sprint

<a id="4-2-3-9-team-collaboration-insights-during-sprint"></a>

La comparación conserva como referencia los últimos commits de main
identificados en 4.2.3.4. Al momento de esta revisión, los historiales
consultados no incorporan cambios posteriores a esos cortes.

| **Repository** | **Referencia de comparación** | **Commits posteriores en main identificados** |
|:---------------|:-----------------------------|:--------------------------------------------:|
| MDEPS-Back-End | ee8bf96 | 0 |
| MDEPS-Front-End | 6bcaad1 | 0 |
| MDEPS-flutter | c26c691 | 0 |
| MDEPS-Landing-page | 9c3c684 | 0 |

Este recuento compara versiones consultadas; no representa un conteo de
horas ni demuestra ausencia de trabajo fuera de main. Los aportes y
recuentos de AV2 se conservan en 4.2.2.9 y no se vuelven a contabilizar
como contribuciones nuevas del Sprint 3. El Reporte de Participación AV2
sustenta la distribución de continuidad propuesta, no resultados de TB2.

La lectura conjunta de backlog, contratos de API y código móvil permite
definir una validación final por historia y plataforma. Las evidencias
resultantes deben relacionar el comportamiento observado con su versión,
los criterios de aceptación y las contribuciones registradas del equipo.

**Historiales de referencia:**
[Backend](https://github.com/MDEPS-Team/MDEPS-Back-End/commits/main),
[Android](https://github.com/MDEPS-Team/MDEPS-Front-End/commits/main),
[Flutter](https://github.com/MDEPS-Team/MDEPS-flutter/commits/main) y
[Landing Page](https://github.com/MDEPS-Team/MDEPS-Landing-page/commits/main).

------------------------------------------------------------------------

## 4.3. Validation Interviews

<a id="4-3-validation-interviews"></a>

La validación de Vantage PMO se diseña para observar cómo los usuarios
de los segmentos objetivo comprenden la propuesta de valor y realizan
tareas con la Landing Page y las aplicaciones móviles. Su propósito es
contrastar la experiencia del producto con los problemas de dispersión
de información, seguimiento de proyectos y consolidación de reportes
identificados durante la investigación.

El diseño considera los segmentos definidos en 1.3 y estudiados en el
Capítulo II: **líderes y jefes de gestión de proyectos** y **empresas
medianas y grandes con múltiples portafolios**, representadas en las
sesiones por profesionales que participan en su gestión o supervisión.
Las entrevistas de 2.2 exploran necesidades y prácticas actuales; las
sesiones de esta sección se orientan a la interacción con el producto.

### 4.3.1. Diseño de Entrevistas

<a id="4-3-1-diseno-de-entrevistas"></a>

**Objetivos de validación**

El protocolo busca evaluar la comprensión de la propuesta de valor,
la facilidad para encontrar información relevante y la capacidad de
completar los recorridos principales. También considera mensajes de
confirmación y error, recuperación ante dificultades, accesibilidad,
consistencia entre plataformas y utilidad percibida para el trabajo real.

La evaluación utiliza tareas observables y preguntas abiertas. Las
respuestas no se interpretarán como demostración de reducción de tiempos,
productividad o ahorro económico si la sesión no contiene una medición
que permita contrastar esas hipótesis.

**Participantes y productos**

Se prevé realizar **entre 3 y 5 entrevistas por segmento**, conforme al
enunciado, para un total de 6 a 10 registros. Cada participante se
vinculará al segmento por sus responsabilidades y experiencia, no solo
por su cargo. Para el segundo segmento se consultará a representantes
que puedan describir las necesidades de una organización con varios
proyectos o portafolios.

Las sesiones incluirán la Landing Page y la experiencia móvil disponible
para el segmento. El registro identificará si la interacción corresponde
a Android nativo o Flutter, la versión instalada y el dispositivo
utilizado. Cuando se evalúen ambas aplicaciones, se registrarán sus
resultados por separado y se identificará el orden de uso.

**Preparación de la sesión**

El moderador explicará el propósito académico y solicitará autorización
para grabar y utilizar la información acordada en el informe. Se
utilizarán cuentas y datos de prueba autorizados, evitando exponer
credenciales o información empresarial reservada. Antes de comenzar,
se identificará la versión del producto, conectividad y disponibilidad
de las funciones que se van a evaluar.

Una interfaz de diseño o una simulación se identificará como tal. Por
ejemplo, la cámara simulada de Flutter descrita en 4.2.3 no se utilizará
como demostración de captura desde el dispositivo físico. El alcance de
la sesión debe corresponder a la versión que utiliza el participante.

**Preguntas de presentación y contexto**

- ¿Cuál es su nombre, apellido, edad y distrito de residencia, según los
  datos que autorice registrar para esta evaluación?
- ¿Cuál es su función y qué responsabilidades tiene sobre los proyectos?
- ¿Qué información necesita consultar para conocer el estado de su trabajo?
- ¿Qué herramientas utiliza para coordinar, consultar avances o reportar?
- ¿En qué situaciones necesita acceder a esa información desde el móvil?

**Tareas comunes de la Landing Page**

Las consignas se presentan sin indicar el botón o la ruta exacta para
resolverlas, de modo que permitan observar la comprensión y navegación.

| **Consigna** | **Aspecto a observar** | **Trazabilidad** |
|:-------------|:-----------------------|:----------------|
| Explique con sus palabras qué ofrece Vantage PMO y a quién está dirigido. | Comprensión de propuesta de valor, segmentos y beneficios. | US16. |
| Localice la información que usaría para decidir si la solución responde a su organización. | Claridad de contenido, etiquetas y acceso a información relevante. | US16 y necesidades del Capítulo II. |
| Encuentre cómo solicitar información adicional al equipo. | Visibilidad y funcionamiento del canal de contacto. | US17. |
| Acceda a la experiencia del producto desde la landing. | Comprensión del llamado a la acción y continuidad del recorrido. | Acceso complementario UG-01 y UG-02. |
| Cambie el idioma y revise nuevamente una sección. | Localización del control y consistencia del contenido traducido. | Requisito transversal de internacionalización. |

**Segmento 1 — Líderes y jefes de gestión de proyectos**

| **Consigna de interacción móvil** | **Aspecto a observar** | **User Flow / User Story** |
|:---------------------------------|:-----------------------|:---------------------------|
| Consulte el estado de los proyectos e identifique uno que requiera atención. | Comprensión del dashboard, indicadores y relación con el detalle. | UG-03; US03 y US14. |
| Registre un proyecto utilizando los datos de prueba de la sesión. | Reconocimiento de campos, validaciones y confirmación del registro. | UG-04; US01. |
| Cree y asigne una tarea y consulte su estado en el tablero. | Comprensión del Kanban, responsables y retroalimentación. | UG-05; US04 y US05. |
| Consulte un indicador y obtenga un reporte con las opciones disponibles. | Comprensión de KPIs, filtros y formato efectivamente generado. | UG-06; US11 y US12. |
| Revise una alerta o riesgo e identifique la acción que tomaría. | Interpretación de prioridad, causa y alternativas de atención. | UG-07; US07 y US13. |

Preguntas posteriores para este segmento:

- ¿Qué información le ayudó a reconocer el estado del proyecto?
- ¿En qué paso tuvo dudas o necesitó ayuda? ¿Qué esperaba encontrar?
- ¿Cómo usaría estos indicadores y reportes en su trabajo actual?
- ¿Qué necesitaría para confiar en la actualización de la información?
- ¿Qué parte del recorrido cambiaría primero y por qué?

**Segmento 2 — Empresas con múltiples portafolios**

La sesión se dirige a profesionales que representan la perspectiva
organizacional: comparación de proyectos, disponibilidad de información,
coordinación y control de acceso.

| **Consigna de interacción móvil** | **Aspecto a observar** | **User Flow / User Story** |
|:---------------------------------|:-----------------------|:---------------------------|
| Obtenga una visión general del portafolio y seleccione un proyecto para revisarlo. | Jerarquía de información, orientación y consulta del detalle. | UG-03; US03 y US14. |
| Compare los indicadores disponibles y obtenga información para una revisión ejecutiva. | Comprensión de métricas y utilidad del reporte. | UG-06; US11 y US12. |
| Revise una alerta y explique qué decisión comunicaría al equipo. | Claridad del impacto y de las acciones disponibles. | UG-07; US07 y US13. |
| Revise la disponibilidad de un recurso y evalúe una asignación. | Comprensión de capacidad y sobrecarga. | US08. |
| Consulte las opciones de rol y pruebe una operación con una cuenta autorizada y otra sin el permiso correspondiente. | Comprensión del acceso y respuesta ante una operación no autorizada. | US15. |

Preguntas posteriores para este segmento:

- ¿Qué información utilizaría para comparar proyectos y priorizar decisiones?
- ¿Qué datos faltan para que esta vista sea útil para su organización?
- ¿Cómo se relacionaría el producto con las herramientas que ya utilizan?
- ¿Qué expectativas tiene sobre roles, permisos y separación de información?
- ¿Qué condiciones necesitaría cumplir el producto para que su organización lo adopte?

**Recorridos complementarios de la entrega final**

Cuando la versión evaluada incluya las funciones del Sprint 3, se
incorporarán tareas para registrar un bloqueo y un comentario (US06),
capturar una evidencia y asociarla a una tarea (US10), y consultar cambios
remotos desde el dispositivo (US14). La sesión distinguirá el resultado
de la acción de la percepción del participante sobre su facilidad de uso.
También se observarán la actualización del perfil y el cierre de sesión
mediante UG-08 y UG-09.

**Procedimiento de moderación y observación**

1. Presentar la sesión, registrar el segmento y obtener autorización
   para la grabación y el uso de los datos acordados.
2. Registrar dispositivo, plataforma, versión, idioma y condiciones de
   conectividad que puedan afectar el recorrido.
3. Comenzar con la landing y solicitar al participante que explique
   qué entiende de la propuesta antes de describirle el producto.
4. Presentar las consignas móviles de su segmento una por una y solicitar
   que explique qué intenta hacer y qué espera que ocurra.
5. Observar sin dirigir el recorrido. Si solicita ayuda, registrar la
   intervención y distinguir el resultado asistido del independiente.
6. Después de cada tarea, preguntar por dudas, mensajes e interpretación
   del resultado. Registrar el resultado observable y su evidencia.
7. Cerrar con preguntas de utilidad y mejoras, y confirmar el alcance
   autorizado de uso de la grabación y las respuestas.

**Resultados que se registrarán por tarea**

Cada tarea se clasificará como completada sin ayuda, completada con ayuda
o no completada. Se registrarán errores, retrocesos, solicitudes de ayuda
y apreciaciones del participante. Si se mide el tiempo, se utilizará el
inicio de la consigna y el final de la acción con el mismo criterio entre
sesiones, conservando los tiempos reales del video.

El análisis separará segmentos y plataformas y distinguirá los datos
observados de las opiniones. Las proporciones se calcularán con el
número real de participantes o intentos correspondientes, sin generalizar
los resultados a toda la población ni atribuir efectos económicos a
una muestra de validación de interfaz.

### 4.3.2. Registro de Entrevistas

<a id="4-3-2-registro-de-entrevistas"></a>

El registro se organizará por segmento y, dentro de cada segmento, por
sesión. Cada entrevista conservará una relación directa entre la persona,
el producto probado, las tareas y los fragmentos del video que permiten
consultar la evidencia.

| **Elemento del registro** | **Contenido a documentar en cada sesión** |
|:--------------------------|:------------------------------------------|
| Participante y segmento | Nombre, apellidos, edad, distrito y relación de su experiencia con el segmento objetivo. |
| Contexto de evaluación | Fecha real, plataforma, versión del producto, dispositivo e idioma utilizados. |
| Evidencia audiovisual | Captura representativa, URL del video en el OneDrive indicado por el docente, minuto y segundo de inicio y duración real de la entrevista. |
| Interacción observada | Tareas realizadas, resultados, ayudas, errores y referencias temporales a los fragmentos correspondientes. |
| Resumen individual | Descripción de las apreciaciones, dificultades y expectativas respecto de las tareas realizadas. |
| Relación con la evaluación | Problemas observados y su correspondencia con las categorías de 4.3.3. |

Los resúmenes individuales describirán las respuestas e interacciones
registradas. Las citas textuales conservarán su significado y se
separarán de la interpretación del equipo. Las entrevistas de
investigación de 2.2 permanecerán diferenciadas de este registro de
interacción con la solución.

### 4.3.3. Evaluaciones según heurísticas

<a id="4-3-3-evaluaciones-segun-heuristicas"></a>

El procedimiento de evaluación seguirá el Anexo E del enunciado:
**UX Heuristics & Principles Evaluation — Usability, Inclusive Design e
Information Architecture**. La aplicación del formato se vinculará a
los recorridos y observaciones de las sesiones, diferenciando el diseño
de la evaluación de sus resultados.

**Identificación y alcance de la evaluación**

| **Dato de diseño** | **Descripción** |
|:-------------------|:----------------|
| Carrera | Ingeniería de Software. |
| Curso | 1ACC0238 — Aplicaciones para Dispositivos Móviles. |
| NRC | 13975. |
| Docente | David Gerardo Quevedo Velasco. |
| Equipo evaluador | MDEPS. |
| Producto a evaluar | Vantage PMO: Landing Page y aplicaciones Android y Flutter, identificando la versión utilizada. |
| Personas participantes previstas | Representantes de los dos segmentos objetivo definidos en 1.3. |
| Tareas incluidas en el diseño | Consignas de la sección 4.3.1, con su relación a User Flows e historias de usuario. |
| Fuera del alcance de esta evaluación de UX | Auditoría de seguridad, certificación de accesibilidad, pruebas de carga y comprobación de ahorros económicos a largo plazo. |

**Criterios de observación**

| **Categoría** | **Criterio** | **Qué se observará** |
|:--------------|:-------------|:--------------------|
| Usability | Visibilidad del estado del sistema. | Si el usuario reconoce el resultado de guardar, exportar, sincronizar o cerrar sesión. |
| Usability | Libertad y control del usuario. | Si puede cancelar, regresar o recuperarse sin perder datos inesperadamente. |
| Usability | Consistencia y prevención de errores. | Si etiquetas, formatos y validaciones orientan la acción y evitan interpretaciones equivocadas. |
| Inclusive Design | Experiencias comparables. | Si el significado de estados y acciones se comunica con texto y otros recursos, además del color o un icono aislado. |
| Inclusive Design | Opciones de interacción. | Si los controles resultan utilizables con las formas de interacción observadas en el dispositivo. |
| Inclusive Design | Comprensión en distintos contextos. | Si el idioma, las etiquetas y la presentación de mensajes permiten interpretar la tarea. |
| Information Architecture | Facilidad para encontrar información. | Si el usuario localiza proyectos, indicadores, alertas, contacto y opciones de cuenta. |
| Information Architecture | Claridad de etiquetas y organización. | Si entiende las categorías y puede anticipar dónde encontrará una función. |
| Information Architecture | Utilidad del recorrido. | Si la navegación conecta la información general con la acción y el detalle necesarios. |

**Escala de severidad**

La severidad se asignará a problemas observados, tomando como referencia
la frecuencia, el impacto y la posibilidad de continuar la tarea. Se
utilizará la escala de cuatro niveles del Anexo E:

| **Nivel** | **Clasificación** | **Criterio de aplicación** |
|:----------|:------------------|:--------------------------|
| 1 | Superficial | Dificultad de poca frecuencia y fácil de superar; mejora de baja urgencia. |
| 2 | Menor | Dificultad más frecuente o que requiere mayor esfuerzo; prioridad baja para la siguiente versión. |
| 3 | Mayor | Dificultad frecuente o difícil de resolver por el usuario; corrección de prioridad alta. |
| 4 | Muy grave | Problema de gran impacto que impide continuar; corrección necesaria antes del lanzamiento. |

**Consolidación y descripción de problemas**

La tabla resumen de resultados tendrá las columnas exigidas por el
Anexo E: número de problema, descripción, escala de severidad y
heurística o principio afectado. La numeración se asignará a los
hallazgos observados y cada fila se relacionará con una descripción
detallada que contenga:

- Nombre del problema, severidad y heurística o principio afectado.
- Plataforma, versión, tarea y contexto en que se produjo.
- Descripción del comportamiento observado y su efecto sobre la tarea.
- Captura ilustrativa y referencia al fragmento del video de la sesión.
- Recomendación concreta relacionada con la causa del problema.

Los problemas repetidos se consolidarán conservando las sesiones que
los respaldan. Una limitación identificada únicamente por inspección de
código se distinguirá de un problema observado durante una sesión.
La ausencia de observaciones sobre una tarea no se interpretará como
conformidad ni como prueba de que todos sus usuarios pueden completarla.
