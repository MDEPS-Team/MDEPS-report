<div style="page-break-before: always;"></div>

<a id="capitulo-iv-product-implementation-validation"></a>
# Capítulo IV: Product Implementation & Validation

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

![Repositorio de la Landing Page](assets/images/img.png)

**URL pública de la Landing Page:** https://mdeps-team.github.io/MDEPS-Landing-page/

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

**Documentación pública del backend:** https://mdeps-back-end-production-1d49.up.railway.app/swagger

Android utiliza esta base en RetrofitClient.kt:
https://mdeps-back-end-production-1d49.up.railway.app/.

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

<a id="42-landing-page-mobile-application-implementation"></a>
# 4.2. Landing Page & Mobile Application Implementation

<a id="421-sprint-1"></a>
## 4.2.1. Sprint 1

<a id="4211-sprint-planning-1"></a>
### 4.2.1.1. Sprint Planning 1

En esta sección se presenta la planificación correspondiente al Sprint 1
de Vantage PMO, incluyendo las historias de usuario seleccionadas, el
objetivo del sprint y los datos de planificación. La fecha, hora y modalidad conservan el registro de main; la
capacidad de referencia se alinea con el backlog actualizado.

La distribución de historias de usuario y Story Points considerada en el
Product Backlog es la siguiente:

| Sprint | Historias previstas en el Product Backlog | Story Points |
|:-------|:------------------------------------------|:------------:|
| Sprint 1 | US01, US02, US04, US05, US03, US16, US22, US17, US23, US24, TS01, TS04 | 42 |
| Sprint 2 | US07, US11, US12, US13, US09, SP01, SP02 | 34 |
| Sprint 3 | US08, US14, US06, US10, US19, US18, US15, US20, US21, TS02, TS03 | 43 |

| **Sprint \#**                        | **Sprint 1**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|:-------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Date** | 2026-10-08 (registro de main) |
| **Time** | 01:00 PM (registro de main) |
| **Location** | Zoom (registro de main) |
| **Prepared By**                      | Fuentes Alvarez, Angiela Stephany                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Attendees**                        | Fuentes Alvarez, Angiela Stephany / Guillen Giraldo, Mike Dylan / Mendoza Machoa, Lionel Snayder / Pacheco Lavado, Rafael Agustin / Quiliano Motta, Kirk Douglas                                                                                                                                                                                                                                                                                                                                        |
| **Sprint n-1 Review Summary**        | No aplica, debido a que corresponde al primer sprint.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Sprint n-1 Retrospective Summary** | No aplica, debido a que corresponde al primer sprint.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Sprint Goal**                      | Permitir que el Project Manager registre y consulte sus proyectos, defina fases e hitos, asigne tareas y actualice su estado para organizar y seguir el trabajo desde un punto centralizado. Complementar este flujo con una Landing Page donde los visitantes conozcan la propuesta de valor y los medios de contacto de Vantage PMO. El objetivo se considerará cumplido cuando las doce historias del backlog actualizado satisfagan sus criterios de aceptación; el seguimiento se realizará mediante la cantidad de historias aceptadas respecto de las doce comprometidas. |
| **Sprint 1 Velocity** | 42 Story Points como capacidad de referencia del backlog actualizado. |
| **Sum of Story Points** | 42 Story Points: US01 (3), US02 (5), US04 (3), US05 (3), US03 (5), US16 (3), US22 (1), US17 (2), US23 (2), US24 (2), TS01 (8), TS04 (5). |

El alcance del Sprint 1 incluye US01, US02, US04, US05, US03, US16, US22, US17, US23, US24, TS01, TS04.


El alcance incorpora acceso desde la landing, testimonios y boletín (US22–US24), API y seguridad de servicios (TS01 y TS04).

<a id="4212-aspect-leaders-and-collaborators"></a>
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

<a id="4213-sprint-backlog-1"></a>
### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog 1 reúne las historias de usuario y actividades priorizadas por el equipo para el desarrollo del Sprint 1 de Vantage PMO. El trabajo está orientado a transformar los requerimientos y necesidades identificados durante las etapas anteriores en propuestas concretas de diseño, planificación y desarrollo de la solución.

Durante este sprint se consideran actividades relacionadas con el diseño de la Landing Page, el desarrollo de la experiencia UX/UI de la aplicación móvil, la elaboración de Wireflows y User Flows, la creación de Mock-ups, el desarrollo del prototipo y las funcionalidades correspondientes a las historias de usuario seleccionadas.

Las actividades de diseño UX/UI y prototipado de la aplicación se consideran tareas complementarias de apoyo al desarrollo del producto, por lo que no cuentan con un identificador de User Story específico en el Product Backlog.

**Alcance del backlog actualizado**

| # Orden | Story ID | Título | Prioridad | Story Points | Sprint |
|:--------:|:---------|:-------|:---------:|:------------:|:-------:|
| 1 | US01 | Registrar un nuevo proyecto | Alta | 3 | Sprint 1 |
| 2 | US02 | Definir fases e hitos del proyecto | Alta | 5 | Sprint 1 |
| 3 | US04 | Asignar tareas a responsables | Alta | 3 | Sprint 1 |
| 4 | US05 | Actualizar el estado de una tarea | Alta | 3 | Sprint 1 |
| 5 | US03 | Consultar el estado de múltiples proyectos | Alta | 5 | Sprint 1 |
| 6 | US16 | Conocer la propuesta de valor de Vantage PMO | Alta | 3 | Sprint 1 |
| 7 | US22 | Acceder al registro o inicio de sesión desde el Landing Page | Alta | 1 | Sprint 1 |
| 8 | US17 | Consultar medios de contacto del producto | Media | 2 | Sprint 1 |
| 9 | US23 | Consultar testimonios de clientes | Media | 2 | Sprint 1 |
| 10 | US24 | Suscribirse al boletín informativo | Media | 2 | Sprint 1 |
| 11 | TS01 | Implementar RESTful API para las capacidades principales | Alta | 8 | Sprint 1 |
| 12 | TS04 | Implementar autenticación y autorización para los servicios | Alta | 5 | Sprint 1 |

**Screenshot del Board**

![Sprint Backlog](assets/images/chapter-4/sprint_backlog/SprintBacklog.png)

*Trello:* [Aplicaciones Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles)

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 01</th>
  </tr>
  <tr>
    <th colspan="2">User Story</th>
    <th colspan="2">Work-item / Task</th>
    <th colspan="4"></th>
  </tr>
  <tr>
    <th>ID</th>
    <th>Title</th>
    <th>ID</th>
    <th>Title</th>
    <th>Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>
  <tr>
    <td>US16</td>
    <td>Conocer la propuesta de valor de Vantage PMO</td>
    <td>T001</td>
    <td>Elaboración de Wireframes</td>
    <td>Diseñar la estructura visual y organización de contenidos del Landing Page considerando las necesidades identificadas durante el proceso de análisis.</td>
    <td>4 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T002</td>
    <td>Elaboración de Mock-ups</td>
    <td>Desarrollar los Mock-ups del Landing Page aplicando los lineamientos visuales y de experiencia de usuario definidos para Vantage PMO.</td>
    <td>5 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>—</td>
    <td>Diseño UX/UI de la Aplicación Móvil</td>
    <td>T003</td>
    <td>Elaboración de Wireframes</td>
    <td>Diseñar los Wireframes de la aplicación móvil considerando los User Personas y las necesidades identificadas durante el proceso de Needfinding.</td>
    <td>5 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T004</td>
    <td>Elaboración de Wireflow Diagrams</td>
    <td>Definir los flujos de interacción de la aplicación mediante Wireflows asociados a los principales objetivos de los usuarios.</td>
    <td>4 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T005</td>
    <td>Elaboración de Mock-ups</td>
    <td>Desarrollar los Mock-ups de la aplicación móvil incorporando los principios de diseño, arquitectura de información y lineamientos visuales definidos.</td>
    <td>6 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T006</td>
    <td>Elaboración de User Flow Diagrams</td>
    <td>Representar los flujos de interacción esperados para los principales objetivos de los usuarios, incluyendo los caminos principales y alternativos.</td>
    <td>4 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>—</td>
    <td>Prototipado de la Aplicación</td>
    <td>T007</td>
    <td>Desarrollo del prototipo</td>
    <td>Integrar los Mock-ups y flujos definidos para construir un prototipo navegable que permita validar la experiencia propuesta.</td>
    <td>8 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US01</td>
    <td>Registrar un nuevo proyecto</td>
    <td>T008</td>
    <td>Diseño del formulario de registro</td>
    <td>Definir los campos y elementos de interfaz necesarios para registrar un nuevo proyecto.</td>
    <td>3 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T009</td>
    <td>Desarrollo del registro de proyectos</td>
    <td>Implementar la funcionalidad de registro de proyectos y las validaciones correspondientes.</td>
    <td>5 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US02</td>
    <td>Definir fases e hitos del proyecto</td>
    <td>T010</td>
    <td>Diseño de fases e hitos</td>
    <td>Definir la estructura para organizar las fases y los hitos asociados a cada proyecto.</td>
    <td>3 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T011</td>
    <td>Gestión de fases e hitos</td>
    <td>Implementar las operaciones necesarias para registrar y administrar las fases e hitos de un proyecto.</td>
    <td>5 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US03</td>
    <td>Consultar el estado de múltiples proyectos</td>
    <td>T012</td>
    <td>Diseño de vista del portafolio</td>
    <td>Diseñar una vista que permita visualizar información general y estados de los proyectos registrados.</td>
    <td>3 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T013</td>
    <td>Consulta de proyectos</td>
    <td>Implementar la consulta y presentación del estado de múltiples proyectos del portafolio.</td>
    <td>5 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US04</td>
    <td>Asignar tareas a responsables</td>
    <td>T014</td>
    <td>Diseño de asignación de tareas</td>
    <td>Definir los elementos necesarios para seleccionar tareas y asociarlas con sus responsables.</td>
    <td>2 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T015</td>
    <td>Implementación de asignaciones</td>
    <td>Implementar la funcionalidad para asignar tareas a los integrantes responsables del proyecto.</td>
    <td>4 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US05</td>
    <td>Actualizar el estado de una tarea</td>
    <td>T016</td>
    <td>Definición de estados de tareas</td>
    <td>Definir los estados y transiciones que podrá presentar una tarea durante su ciclo de trabajo.</td>
    <td>2 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T017</td>
    <td>Actualización del estado de tareas</td>
    <td>Implementar la funcionalidad para actualizar y consultar el estado de las tareas.</td>
    <td>4 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US16</td>
    <td>Conocer la propuesta de valor de Vantage PMO</td>
    <td>T018</td>
    <td>Organización de la propuesta de valor</td>
    <td>Organizar los contenidos que comuniquen los beneficios y principales características de Vantage PMO.</td>
    <td>2 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T019</td>
    <td>Integración de contenidos en Landing Page</td>
    <td>Incorporar la propuesta de valor y sus contenidos en la estructura de la Landing Page.</td>
    <td>3 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td>US17</td>
    <td>Consultar medios de contacto del producto</td>
    <td>T020</td>
    <td>Diseño de sección de contacto</td>
    <td>Definir la estructura visual de la sección destinada a presentar los medios de contacto del producto.</td>
    <td>2 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Listo</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>T021</td>
    <td>Integración de medios de contacto</td>
    <td>Incorporar los medios de contacto disponibles en la Landing Page de Vantage PMO.</td>
    <td>3 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Listo</td>
  </tr>
</table>


**Tarjetas adicionales visibles en la captura de Trello**

Las referencias de la captura se conservan separadas de los IDs T001–T021.

| User Story ID | User Story | Task ID | Task | Description | Hours | Assigned To | Status |
|:--------------|:-----------|:--------|:-----|:------------|:-----:|:------------|:-------|
| US16 | Conocer la propuesta de valor de Vantage PMO | US16-T3 | Validar presentación de la propuesta de valor | Validar la presentación de la propuesta de valor de Vantage PMO. | 2 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T1 | Implementar formulario de fases e hitos | Implementar formulario de fases e hitos. | 4 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T2 | Guardar fases e hitos asociados al proyecto | Guardar fases e hitos asociados al proyecto. | 5 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T3 | Implementar consulta de fases e hitos | Implementar consulta de fases e hitos. | 4 | \- | To-do |
| US02 | Definir fases e hitos del proyecto | US02-T4 | Probar relación entre proyectos, fases e hitos | Probar la relación entre proyectos, fases e hitos. | 2 | \- | To-do |
| US17 | Consultar medios de contacto del producto | US17-T1 | Implementar sección de medios de contacto | Implementar la sección de medios de contacto del producto. | 2 | \- | To-do |
| US17 | Consultar medios de contacto del producto | US17-T2 | Verificar enlaces de contacto y diseño responsive | Verificar los enlaces de contacto y el diseño responsive. | 1 | \- | To-do |

<a id="4214-development-evidence-for-sprint-review"></a>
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

<a id="4215-testing-suite-evidence-for-sprint-review"></a>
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

<a id="4216-execution-evidence-for-sprint-review"></a>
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

<a id="4217-services-documentation-evidence-for-sprint-review"></a>
### 4.2.1.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 1 se documentaron con OpenAPI los Web Services del backend de Vantage PMO. La documentación se genera con Swagger (`AddSwaggerGen`, `UseSwagger` y `UseSwaggerUI` en `Program.cs`) a partir de los controladores incorporados en el commit `062e857` del repositorio [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End). La especificación publicada (`Vantage PMO API`, versión `v1`, OpenAPI 3.0.4) reúne 66 operaciones agrupadas en 33 recursos: 40 `GET`, 12 `POST`, 9 `PUT`, 3 `PATCH` y 2 `DELETE`.

**Documentación desplegada:** [https://mdeps-back-end-production-1d49.up.railway.app/swagger](https://mdeps-back-end-production-1d49.up.railway.app/swagger)

**Especificación OpenAPI (JSON):** [https://mdeps-back-end-production-1d49.up.railway.app/swagger/v1/swagger.json](https://mdeps-back-end-production-1d49.up.railway.app/swagger/v1/swagger.json)

La siguiente tabla presenta los endpoints documentados, con el verbo HTTP, la sintaxis de llamada, los parámetros y las respuestas declaradas en la especificación. Todas las rutas se invocan sobre la URL base `https://mdeps-back-end-production-1d49.up.railway.app`.

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :---: | :--- | :--- | :--- |
| AdminPolicy | Get admin policy | GET | `/api/v1/admin-policy` | — | 200 OK |
| AdminPolicy | Update admin policy | PUT | `/api/v1/admin-policy` | Body `UpdateAdminPolicyResource` | 200 OK |
| Analytics | Get all analytics dashboards | GET | `/api/v1/analytics` | — | 200 Analytics dashboards found. (`AnalyticsDashboardResource[]`) |
| Authentication | Sign in | POST | `/api/v1/authentication/sign-in` | Body `SignInResource` | 200 The user was authenticated (`AuthenticatedUserResource`); 400 Invalid username or password |
| Authentication | Sign-up | POST | `/api/v1/authentication/sign-up` | Body `SignUpResource` | 200 The user and profile were created successfully; 400 The sign-up data is invalid; 409 The username or email is already taken |
| BoardMembers | Get board members by board | GET | `/api/v1/board-members` | `boardId` (consulta) | 200 OK |
| Boards | Get all boards | GET | `/api/v1/boards` | — | 200 OK |
| Branding | Get branding settings | GET | `/api/v1/branding` | — | 200 OK |
| Branding | Update branding settings | PUT | `/api/v1/branding` | Body `UpdateBrandingResource` | 200 OK |
| ChatInsights | Get AI insights for a chat | GET | `/api/v1/chat-insights` | `chatId` (consulta) | 200 Insights found. (`ChatInsightResource[]`) |
| ChatMessages | Get all chat messages | GET | `/api/v1/chat-messages` | — | 200 Messages found. (`ChatMessageResource[]`) |
| ChatMessages | Create a chat message | POST | `/api/v1/chat-messages` | Body `CreateChatMessageResource` | 201 Message created. (`ChatMessageResource`); 400 Invalid message data. |
| ChatPinnedAssets | Get pinned assets for a chat | GET | `/api/v1/chat-pinned-assets` | `chatId` (consulta) | 200 Pinned assets found. (`ChatPinnedAssetResource[]`) |
| Chats | Get all chats | GET | `/api/v1/chats` | — | 200 Chats found. (`ChatResource[]`) |
| Chats | Create a chat | POST | `/api/v1/chats` | Body `CreateChatResource` | 201 Chat created. (`ChatResource`); 400 Invalid chat data. |
| Chats | Partially update a chat | PATCH | `/api/v1/chats/{id}` | `id` (ruta), Body `PatchChatResource` | 200 Chat updated. (`ChatResource`); 404 Chat not found. |
| ChatUsers | Get all chat users | GET | `/api/v1/chat-users` | — | 200 Chat users found. (`ChatUserResource[]`) |
| CollaborationTasks | Get dashboard or collaboration tasks | GET | `/api/v1/tasks` | `boardId` (consulta), `scope` (consulta) | 200 OK |
| CollaborationTasks | Create a collaboration task | POST | `/api/v1/tasks` | Body `CreateCollaborationTaskResource` | 200 OK |
| CollaborationTasks | Update a collaboration task | PUT | `/api/v1/tasks/{id}` | `id` (ruta), Body `UpdateCollaborationTaskResource` | 200 OK |
| CollaborationTasks | Delete a collaboration task | DELETE | `/api/v1/tasks/{id}` | `id` (ruta) | 200 OK |
| ComplianceMetrics | Get compliance metrics | GET | `/api/v1/compliance-metrics` | — | 200 Compliance metrics found. (`ComplianceMetricsResource[]`) |
| Departments | Get all departments | GET | `/api/v1/departments` | — | 200 Departments found. (`DepartmentResource[]`) |
| Endorsements | Get endorsements by user id | GET | `/api/v1/endorsements` | `userId` (consulta) | 200 Endorsements found. |
| LoginAttempts | Get recent login attempts | GET | `/api/v1/login-attempts` | — | 200 OK |
| Meetings | Get all meetings | GET | `/api/v1/meetings` | — | 200 Meetings found. (`MeetingResource[]`) |
| Meetings | Create a meeting | POST | `/api/v1/meetings` | Body `CreateMeetingResource` | 201 Meeting created. (`MeetingResource`); 400 Invalid meeting data. |
| Meetings | Get meeting by id | GET | `/api/v1/meetings/{id}` | `id` (ruta) | 200 Meeting found. (`MeetingResource`); 404 Meeting not found. |
| Meetings | Convert a meeting agreement into a collaboration task | POST | `/api/v1/meetings/{meetingId}/agreements/{agreementId}/convert-to-task` | `meetingId` (ruta), `agreementId` (ruta) | 200 Agreement converted. (`ConvertAgreementResultResource`); 404 Meeting or agreement not found. |
| Meetings | Export meeting minutes | GET | `/api/v1/meetings/{id}/minutes/export` | `id` (ruta), `format` (consulta), `attendees` (consulta), `agenda` (consulta), `minutes` (consulta), `agreements` (consulta) | 200 Minutes exported.; 404 Meeting not found. |
| Profiles | Get a profile by id | GET | `/api/v1/profiles/{id}` | `id` (ruta) | 200 The profile was found. (`ProfileResource`); 404 The profile does not exist. |
| Profiles | Update a profile | PATCH | `/api/v1/profiles/{id}` | `id` (ruta), Body `UpdateProfileResource` | 200 The profile was updated. (`ProfileResource`); 400 The profile data is invalid.; 404 The profile does not exist.; 409 The email is already registered. |
| Profiles | Get a profile by email | GET | `/api/v1/profiles` | `email` (consulta) | 200 The profile was found. (`ProfileResource`); 400 The email query parameter is missing.; 404 The profile does not exist. |
| ProfileSkills | Get profile skills by user id | GET | `/api/v1/profile-skills` | `userId` (consulta) | 200 Skills found. |
| Projects | Get all projects | GET | `/api/v1/projects` | — | 200 Projects found. (`ProjectResource[]`) |
| Projects | Create a project | POST | `/api/v1/projects` | Body `CreateProjectResource` | 201 Project created. (`ProjectResource`); 400 Invalid project data. |
| Projects | Get a project by id | GET | `/api/v1/projects/{id}` | `id` (ruta) | 200 Project found. (`ProjectResource`); 404 Project not found. |
| Projects | Update a project | PUT | `/api/v1/projects/{id}` | `id` (ruta), Body `UpdateProjectResource` | 200 Project updated. (`ProjectResource`); 400 Invalid project data.; 404 Project not found. |
| Reports | Get all executive project reports | GET | `/api/v1/reports` | — | 200 Reports found. (`ReportResource[]`) |
| ResourcePlanning | Get all resource planning dashboards | GET | `/api/v1/resource-planning` | — | 200 Resource planning dashboards found. (`ResourcePlanningDashboardResource[]`) |
| RiskMatrix | Get risk matrices | GET | `/api/v1/risk-matrix` | — | 200 Risk matrices found. (`RiskMatrixResource[]`) |
| Risks | Get all risks | GET | `/api/v1/risks` | — | 200 Risks found. (`RiskResource[]`) |
| Schedule | Get all schedule items | GET | `/api/v1/schedule` | — | 200 Schedule items found. (`ScheduleItemResource[]`) |
| Stats | Get stats by user id or list all portfolio stats | GET | `/api/v1/stats` | `userId` (consulta) | 200 Stats found. |
| Subscription | Get subscription | GET | `/api/v1/subscription` | — | 200 OK |
| Subscription | Update subscription | PUT | `/api/v1/subscription` | Body `UpdateSubscriptionResource` | 200 OK |
| Subscription | Renew subscription | GET | `/api/v1/subscription/{id}/renew` | `id` (ruta) | 200 OK |
| SupportTickets | Get all support tickets | GET | `/api/v1/support-tickets` | — | 200 Support tickets found. (`SupportTicketResource[]`) |
| SupportTickets | Create a support ticket | POST | `/api/v1/support-tickets` | Body `CreateSupportTicketResource` | 201 Support ticket created. (`SupportTicketResource`); 400 Invalid support ticket data. |
| SupportTickets | Update a support ticket | PUT | `/api/v1/support-tickets/{id}` | `id` (ruta), Body `UpdateSupportTicketResource` | 200 Support ticket updated. (`SupportTicketResource`); 400 Invalid support ticket data.; 404 Support ticket not found. |
| SystemSettings | Get system settings | GET | `/api/v1/system-settings` | — | 200 OK |
| SystemSettings | Update system settings | PUT | `/api/v1/system-settings` | Body `UpdateSystemSettingsResource` | 200 OK |
| Users | Get profile by user id | GET | `/api/v1/users/{id}` | `id` (ruta) | 200 The profile was found. (`ProfileResource`); 404 The profile does not exist. |
| Users | Update profile or password by user id | PATCH | `/api/v1/users/{id}` | `id` (ruta), Body `FrontPatchUserResource` | 200 The profile was updated. (`ProfileResource`) |
| Users | Sign-in, find by email, or list users | GET | `/api/v1/users` | `email` (consulta), `username` (consulta), `password` (consulta) | 200 Resources were found. |
| Users | Register user (front-end contract) | POST | `/api/v1/users` | Body `FrontSignUpResource` | 201 User created. (`FrontSignInUserResource`) |
| UserSchedules | Operación de UserSchedules | POST | `/api/v1/user-schedules` | Body `CreateScheduleResource` | 200 OK (`ScheduleResource`) |
| UserSchedules | Operación de UserSchedules | GET | `/api/v1/user-schedules/{id}` | `id` (ruta) | 200 OK (`ScheduleResource`) |
| UserSchedules | Operación de UserSchedules | PUT | `/api/v1/user-schedules/{id}` | `id` (ruta), Body `UpdateScheduleResource` | 200 OK |
| UserSchedules | Operación de UserSchedules | DELETE | `/api/v1/user-schedules/{id}` | `id` (ruta) | 200 OK |
| UserSchedules | Operación de UserSchedules | GET | `/api/v1/user-schedules/user/{userId}` | `userId` (ruta) | 200 OK (`ScheduleResource[]`) |
| UserSchedules | Operación de UserSchedules | GET | `/api/v1/user-schedules/user/{userId}/range` | `userId` (ruta), `startDate` (consulta), `endDate` (consulta) | 200 OK (`ScheduleResource[]`) |
| UserSettings | Get user settings | GET | `/api/v1/user-settings` | — | 200 User settings found. (`UserSettingsResource`); 404 User settings not found. |
| UserSettings | Update user settings | PUT | `/api/v1/user-settings` | Body `UpdateUserSettingsResource` | 200 User settings updated. (`UserSettingsResource`); 404 User settings not found. |
| WorkspaceSelection | Get workspace selection by user id | GET | `/api/v1/workspace-selection` | `userId` (consulta) | 200 Workspace selection found. (`WorkspaceSelectionResource`); 404 Workspace selection not found. |
| WorkspaceSelection | Save workspace selection | POST | `/api/v1/workspace-selection` | Body `CreateWorkspaceSelectionResource` | 201 Workspace selection saved. (`WorkspaceSelectionResource`); 400 Invalid workspace selection data. |

La interacción con la documentación desplegada y un ejemplo de respuesta con datos de muestra se presentan en la sección 4.2.2.7.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | main | 062e857 | feat: backend migration | — | 2026-10-03 |


**Consulta complementaria del registro de ejecución**

La captura assets/img7.png muestra GET /api/v1/admin-policy, sin parámetros, con HTTP 200 y JSON de políticas. Acredita lectura, no creación con POST ni una comprobación independiente de persistencia en MySQL.

<a id="4218-software-deployment-evidence-for-sprint-review"></a>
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

**URL desplegada:** https://mdeps-team.github.io/MDEPS-Landing-page/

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


**Publicación de la Landing Page registrada en main**

- **Landing Page:** el repositorio [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) se publicó con GitHub Pages a partir de la rama `main`, con el archivo `index.html` en la raíz. Los archivos se subieron el 2026-10-05 (commits `7e53621`, `be5861e` y `f386787`). La captura muestra el repositorio con el despliegue `github-pages` activo. URL pública: [https://mdeps-team.github.io/MDEPS-Landing-page/](https://mdeps-team.github.io/MDEPS-Landing-page/).

![Repositorio con GitHub Pages](assets/images/img.png)

<a id="4219-team-collaboration-insights-during-sprint"></a>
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


**Recuento complementario sin merges**

Esta tabla excluye merges, a diferencia del recuento anterior.

| Repositorio | Fuentes Alvarez, Angiela Stephany | Guillen Giraldo, Mike Dylan | Mendoza Machoa, Lionel Snayder | Pacheco Lavado, Rafael Agustin | Quiliano Motta, Kirk Douglas |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MDEPS-Back-End | 0 | 0 | 1 | 1 | 1 |
| MDEPS-Landing-page | 0 | 0 | 2 | 1 | 1 |
| MDEPS-Front-End | 0 | 0 | 0 | 0 | 1 |

<a id="422-sprint-2"></a>
### 4.2.2. Sprint 2 — AV2

<a id="4-2-2-sprint-2"></a>

El Sprint 2 comprende US11, US12, US13, US07 y US09 (28 puntos),
y los spikes SP01 y SP02 (6 puntos), con un total de 34 Story Points. Las evidencias de código se contrastan con la
actividad posterior a TB1 disponible en los repositorios: del 2026-10-06
al 2026-11-11 (UTC). Este intervalo es un corte documental del historial;
la fecha de planificación se presenta como programación referencial.

<a id="4221-sprint-planning-2"></a>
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
| **Sprint 2 Goal** | Permitir al Project Manager consultar indicadores, elaborar reportes y detectar riesgos y alertas para apoyar el seguimiento del portafolio, incorporando la centralización documental prevista. El cumplimiento se evaluará mediante las historias aceptadas respecto de las siete historias comprometidas, incluidos los spikes, usando sus criterios de aceptación. |
| **Sprint 2 Velocity** | 34 Story Points como capacidad de referencia del backlog actualizado. |
| **Sum of Story Points** | 34 Story Points: US07 (5), US11 (5), US12 (8), US13 (5), US09 (5), SP01 (3), SP02 (3). |

El resumen retrospectivo expresa conclusiones de la revisión documental,
no una transcripción de intervenciones en una ceremonia. SP01 y SP02 aportan 3 puntos cada uno: 28 puntos funcionales y 6 de investigación, para un total de 34.

<a id="4222-aspect-leaders-and-collaborators"></a>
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

<a id="4223-sprint-backlog-2"></a>
#### 4.2.2.3. Sprint Backlog 2

<a id="4-2-2-3-sprint-backlog-2"></a>

El alcance mantiene los identificadores, prioridades y estimaciones del
Product Backlog. El tablero de referencia es
[Trello — Aplicaciones Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles).

**Historias incluidas en el Sprint 2**

| # Orden | Story ID | Título | Prioridad | Story Points | Sprint |
|:--------:|:---------|:-------|:---------:|:------------:|:-------:|
| 13 | US07 | Registrar y realizar seguimiento de riesgos | Alta | 5 | Sprint 2 |
| 14 | US11 | Consultar indicadores de desempeño | Alta | 5 | Sprint 2 |
| 15 | US12 | Generar reportes de desempeño | Alta | 8 | Sprint 2 |
| 16 | US13 | Recibir alertas sobre eventos relevantes | Alta | 5 | Sprint 2 |
| 17 | US09 | Centralizar documentos de los proyectos | Media | 5 | Sprint 2 |
| 18 | SP01 | Investigar estrategia de persistencia y sincronización de información móvil | Alta | 3 | Sprint 2 |
| 19 | SP02 | Investigar tecnología externa para notificaciones móviles | Alta | 3 | Sprint 2 |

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

**Resultados documentados de los spikes**

| Spike | Resultado observado en la base AV2 | Evidencia requerida para cerrar |
|:------|:-----------------------------------|:--------------------------------|
| SP01 | Android incorpora Room para proyectos y tareas ([e6511f6](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/e6511f6)) y riesgos e hitos ([8a65627](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/8a65627)). [b14932e](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/b14932e) incorpora el repositorio `ApiBackedProjectRepository`, que consulta proyectos remotos y actualiza registros locales. Flutter utilizaba repositorios en memoria en [c26c691](https://github.com/MDEPS-Team/MDEPS-flutter/commit/c26c691). | Comparativo de alternativas y resultado de la prueba de concepto con pérdida de conectividad y recuperación de datos. |
| SP02 | El código Android calcula alertas visuales a partir de riesgos. El informe de AV2 vincula Firebase con el despliegue en términos generales. | Comparativo de servicios con costos, límites y requisitos. Prueba de concepto con envío, respuesta del proveedor y recepción de una notificación. |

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



**Registro de tareas de ingeniería incorporado en main**

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 02</th>
  </tr>
  <tr>
    <th colspan="2">User Story</th>
    <th colspan="2">Work-item / Task</th>
    <th colspan="4"></th>
  </tr>
  <tr>
    <th>ID</th>
    <th>Title</th>
    <th>ID</th>
    <th>Title</th>
    <th>Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>
  <tr>
    <td>US07</td>
    <td>Registrar y realizar seguimiento de riesgos</td>
    <td>T022</td>
    <td>Diseño del módulo de riesgos</td>
    <td>Definir la estructura y los campos necesarios para registrar riesgos asociados a los proyectos.</td>
    <td>4 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T023</td>
    <td>Implementación de gestión de riesgos</td>
    <td>Desarrollar las funcionalidades para registrar, consultar y actualizar los riesgos identificados en los proyectos.</td>
    <td>8 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US09</td>
    <td>Centralizar documentos de los proyectos</td>
    <td>T024</td>
    <td>Diseño del repositorio documental</td>
    <td>Definir la estructura de organización y clasificación de los documentos asociados a cada proyecto.</td>
    <td>4 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T025</td>
    <td>Implementación de gestión documental</td>
    <td>Desarrollar las operaciones necesarias para registrar, almacenar y consultar documentos de los proyectos.</td>
    <td>8 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US11</td>
    <td>Consultar indicadores de desempeño</td>
    <td>T026</td>
    <td>Diseño de indicadores de desempeño</td>
    <td>Definir los indicadores y elementos visuales necesarios para presentar información sobre el desempeño del portafolio.</td>
    <td>4 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T027</td>
    <td>Implementación de consulta de indicadores</td>
    <td>Desarrollar la consulta y presentación de indicadores de desempeño de los proyectos.</td>
    <td>8 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US12</td>
    <td>Generar reportes de desempeño</td>
    <td>T028</td>
    <td>Diseño de estructura de reportes</td>
    <td>Definir la estructura y los datos que serán incluidos en los reportes de desempeño de los proyectos.</td>
    <td>4 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T029</td>
    <td>Desarrollo de generación de reportes</td>
    <td>Implementar la generación de reportes utilizando la información disponible de los indicadores y proyectos.</td>
    <td>10 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US13</td>
    <td>Recibir alertas sobre eventos relevantes</td>
    <td>T030</td>
    <td>Diseño de alertas y notificaciones</td>
    <td>Identificar los eventos relevantes y definir los criterios para generar alertas y notificaciones a los usuarios.</td>
    <td>4 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T031</td>
    <td>Implementación de notificaciones</td>
    <td>Desarrollar la funcionalidad para generar y presentar alertas relacionadas con eventos relevantes de los proyectos.</td>
    <td>8 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>SP01</td>
    <td>Investigar estrategia de persistencia y sincronización de información móvil</td>
    <td>T032</td>
    <td>Evaluación de persistencia móvil</td>
    <td>Evaluar alternativas de persistencia local y sincronización de información para la aplicación móvil.</td>
    <td>3 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>SP02</td>
    <td>Investigar tecnología externa para notificaciones móviles</td>
    <td>T033</td>
    <td>Evaluación de notificaciones móviles</td>
    <td>Analizar alternativas tecnológicas para gestionar notificaciones asociadas a eventos relevantes del proyecto.</td>
    <td>3 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Done</td>
  </tr>
</table>

<a id="4224-development-evidence-for-sprint-review"></a>
#### 4.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2 el avance de implementación se concentró en las aplicaciones móviles y en la Landing Page:

- **Aplicación nativa Android** ([MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End)), desarrollada en Kotlin con Jetpack Compose y organizada por bounded contexts (`iam`, `pto`, `gro`, `ass`, `pm`). Se implementaron el inicio de sesión con autenticación biométrica (`androidx.biometric`), el registro multipaso y la recuperación de contraseña, la persistencia local con Room y DataStore, el acceso a la galería para el avatar del perfil, la gestión de proyectos y tareas con tablero Kanban y Roadmap, la generación y exportación nativa de reportes en PDF mediante `FileProvider`, la matriz de riesgos y la línea de tiempo de hitos, los KPIs calculados a partir de los módulos de proyectos y gobernanza, y la selección de idioma por aplicación (i18n). Al cierre del Sprint, los flujos de Sign-In y Sign-Up se conectaron con el backend desplegado en Railway mediante Retrofit y tokens JWT.
- **Aplicación multiplataforma en Flutter** ([MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter)), organizada con la misma división por bounded contexts. Se construyeron los flujos de splash, login, registro y recuperación de contraseña; el dashboard de inicio, el hub de proyectos, el detalle de proyecto, el tablero Kanban y el Roadmap; el hub de gobernanza con matriz de riesgos y línea de tiempo de hitos; el dashboard de analítica con exportación de reportes; y el perfil con preferencias, cambio de idioma (EN/ES) y cierre de sesión. En este Sprint, la aplicación Flutter trabaja con repositorios en memoria y datos de demostración; todavía no consume los Web Services.
- **Landing Page** ([MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page)): rediseño de la página con una vista 3D del portafolio, tema claro y oscuro, mejoras de accesibilidad (foco visible, *skip link*, `prefers-reduced-motion`) e imágenes optimizadas en WebP, integrado en `main` el 2026-11-09.

El backend no registró commits durante el Sprint 2; los Web Services implementados en el Sprint 1 se mantuvieron desplegados y fueron consumidos por la aplicación Android (ver 4.2.2.7).

A continuación se presentan los commits de implementación del Sprint 2 (del 2026-10-06 al 2026-11-11, sin contar merges) en cada repositorio.

**Avances vinculados a SP01 y SP02.** El backend mantuvo la revisión [ee8bf96](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9) entre TB1 y el corte AV2. Android incorporó Room, DataStore y el consumo del backend en [b14932e](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/b14932e). Flutter conservó repositorios en memoria en [c26c691](https://github.com/MDEPS-Team/MDEPS-flutter/commit/c26c691). El resultado del envío externo para SP02 continúa pendiente de evidencia histórica.

#### Aplicación Android (Kotlin)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | c3d46eb | First contribution to the Android project | Establishes the initial contribution and project setup for the Android application. | 2026-10-09 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | 6eb5773 | feat(iam): initialize DDD directory structure and core dependencies | Initializes the IAM bounded context with its DDD directory structure and the core dependencies required for implementation. | 2026-11-03 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | f3ec7d3 | feat(iam): implement domain models and DataStore local storage | Implements IAM domain models and local DataStore persistence to support application data storage. | 2026-11-03 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | cd2432f | feat(iam): build LoginScreen UI with i18n and accessibility support | Builds the login interface with internationalization and accessibility support. | 2026-11-03 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | 641e245 | feat(iam): integrate biometric authentication for autonomous learning requirement | Integrates biometric authentication capabilities into the application's access flow. | 2026-11-03 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | 2cc9ad1 | feat(iam): build ProfileScreen and implement device gallery access for avatar | Implements the profile screen and access to the device gallery for selecting a profile avatar. | 2026-11-03 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | 4ac9f8f | feat(iam): implement ViewModels, RESTful API integration logic and restore navigation | Implements ViewModels, API integration logic and navigation restoration for the IAM flows. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/pto | 00a8973 | feat(pto): initialize DDD directory structure and core dependencies for Room and CameraX | Initializes the PTO bounded context and integrates the dependencies required for Room persistence and CameraX functionality. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/pto | e6511f6 | feat(pto): implement domain models and Room local database for offline persistence | Implements PTO domain models and Room database persistence to support offline project and task data storage. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/pto | 6e1ef46 | feat(pto): build Projects and Tasks UI with strict i18n and a11y compliance | Builds the projects and tasks interface while applying internationalization and accessibility requirements. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/pto | bb976bd | feat(pto): implement native PDF generation and export via FileProvider for autonomous learning requirement | Implements native PDF report generation and file export using FileProvider. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/pto | 77bd8a6 | feat(pto): implement ViewModel, state management and navigation wiring for PTO module | Integrates the PTO ViewModel, state management and navigation to connect the projects and tasks module. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/gro | 1f3ce1d | feat(gro): initialize DDD structure and core domain models for Risks and Milestones | Initializes the GRO bounded context and its domain models for risk and milestone management. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/gro | 8a65627 | feat(gro): implement Room local database and offline-first repositories for risks and milestones | Implements local Room persistence and offline-first repositories for risks and milestones. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/gro | 296b277 | feat(gro): build interactive Risk Matrix UI with i18n, a11y and swipe-to-resolve gestures | Implements an interactive risk matrix with localization, accessibility and swipe-based risk resolution interactions. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/gro | df5a488 | feat(gro): build custom interactive Milestone Timeline UI with dynamic graphics, i18n and a11y | Implements an interactive milestone timeline with dynamic graphics, internationalization and accessibility support. | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/gro | 9d3de76 | feat(gro): implement GroViewModel, UDF state management and navigation for interactive B2B dashboards | Integrates GroViewModel, UDF state management and navigation for the governance dashboards. | 2026-11-06 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | 25e6856 | feat(integration): wire real project data to Home and centralize cross-module navigation in ProjectDetailScreen | Connects project data to the Home screen and centralizes navigation across modules through ProjectDetailScreen. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | eb3150b | feat(integration): persist profile avatar via DataStore and wire real metrics to Home dashboard | Persists the profile avatar using DataStore and connects real project metrics to the Home dashboard. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | a2595b0 | feat(ass): implement AnalyticsViewModel to calculate real cross-module KPIs from PTO and GRO data | Implements AnalyticsViewModel to calculate KPIs using data from the PTO and GRO modules. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | d0bd3cf | style(ui): inject fluid animations, material elevation and snackbar feedback for a premium B2B experience | Enhances the interface with fluid animations, Material elevation effects and Snackbar feedback. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | e483460 | style(ui): Interface improvements | Applies general interface improvements to enhance the application's visual presentation and usability. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/core-integration | 97ff52e | feat(i18n): implement dynamic per-app language selection in ProfileScreen | Implements dynamic language selection for the application through the ProfileScreen preferences. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/home-project-improvements | eda5b0b | feat(ui): improve home and project screens | Improves the Home and project screens to enhance the application's navigation and presentation. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | d5bb95a | chore: ignore Kotlin compiler cache and remove error logs from repo | Updates repository ignore rules to exclude Kotlin compiler cache files and error logs. | 2026-11-07 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | fefbb98 | feat: add motion components and success animation. | Adds motion components and success animations to improve user feedback. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 90b38e7 | feat: add roadmap screen and kanban shortcuts. | Adds the roadmap screen and shortcuts for accessing the Kanban board. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | aa1f413 | feat: revamp home dashboard and implement Kanban board UI. | Revamps the Home dashboard and implements the Kanban board interface. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 3ed7978 | feat: add registration and recovery view models. | Adds ViewModels to support user registration and password recovery flows. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 3a18f9a | feat: expand auth contract for registration and reset. | Extends the authentication contract to support registration and password reset operations. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | eeb274d | feat: add mock registration and reset auth flows. | Implements mock authentication flows for registration and password reset. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 3f0b42f | chore: set GRO snackbar duration to long. | Configures a longer Snackbar duration in the GRO module to improve feedback visibility. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 4eeebb8 | feat: add multi-step authentication flows and splash screen UI. | Implements multi-step authentication screens and the splash screen interface. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 3f64d2b | feat: add Kanban view model and milestone digest. | Adds the Kanban ViewModel and milestone summary functionality. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | fc8115c | feat: add Kanban task fields and Room database migration. | Adds task-related database fields and updates the Room database schema through a migration. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 99e9cbc | feat: add authentication flow and Kanban/Roadmap navigation routes. | Adds authentication navigation routes and navigation paths for Kanban and Roadmap features. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 931534e | chore: add IAM and portfolio resource strings. | Adds resource strings for the IAM and portfolio modules. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 2fad523 | chore: make gradlew executable. | Updates the Gradle wrapper permissions to allow executable usage. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | aed96eb | refactor: move profile code from IAM to PM package. | Refactors the profile implementation by moving its code from the IAM package to the PM package. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 27d0be0 | refactor: move profile preferences to PM domain repository. | Moves profile preferences management to the PM domain repository. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 9883f1d | chore: update app branding icons and brand mark. | Updates the application's branding icons and brand mark. | 2026-11-08 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | develop | 59a2dbb | feat: add IntelliJ Markdown preview settings. | Configure the project to use the experimental Compose Markdown preview panel in IntelliJ-based IDEs. | 2026-11-09 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/android-network-iam | 09ffd31 | feat(android): connect Sign-In and Sign-Up flows with Railway backend and fix JWT token settings | Connects the Android Sign-In and Sign-Up flows with the deployed Railway backend and adjusts JWT token configuration. | 2026-11-10 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/Connection-backend-and-frontend | b14932e | Connection-backend-and-frontend | Establishes the integration connection between the Android frontend and the backend services. | 2026-11-10 |

#### Aplicación multiplataforma (Flutter)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | main | 1c28135 | chore: initialize flutter project base | Inicialización de la estructura base del proyecto Flutter. | 2026-11-08 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-core-arch | e29cc93 | feat(core): setup DDD folder structure and main bottom navigation | Organización inicial de la aplicación mediante una estructura basada en DDD y configuración de la navegación principal inferior. | 2026-11-08 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-core-arch | 54f4bfe | feat(core): add governance tab to main navigation | Incorporación del módulo de gobernanza como una sección accesible desde la navegación principal. | 2026-11-08 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-iam-ui | c705d00 | feat(iam): build static ui for login and basic profile structure | Implementación inicial de la interfaz de inicio de sesión y estructura básica del perfil de usuario. | 2026-11-08 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-pm-ui | a81a139 | feat(pm): implement modular static UI for profile management | Implementación de la interfaz modular inicial correspondiente a la gestión del perfil. | 2026-11-08 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 0a668ce | build: add flutter_localizations and intl dependencies | Required for Spanish/English Material localizations and locale-aware date and number formatting. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 62d9e49 | feat(core): add Vantage design tokens and light/dark themes | VxPalette theme extension with the neutrals from the PMO mockups, brand accents and a Material 3 theme for the default and Dark Studio modes. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | eea62d8 | feat(core): add bilingual string catalog and lookup helpers | Generated EN/ES catalog mirroring the reference app resources, extra strings for Figma-only screens and context.tr/trPlural/trArray helpers. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 8e41329 | feat(core): add motion tokens and entrance animations | Shared easing curves and durations, press-scale feedback, staggered entrance and fade route honoring reduced-motion settings. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 538ac91 | feat(core): add shared card, pill and top bar widgets | VxCard, Pill, Avatar, Caption, VxProgress, IconBadge, Dot, ProfileButton, VxTopBar and snackbar helper used across bounded contexts. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 72e11c7 | feat(core): add buttons, choice chips and text fields | VxButton with loading state, VxChoiceChip, VxSegmented, VxTextField with password reveal and the shared input decoration. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 308efa9 | feat(core): add brand mark and animated success mark | Vector Vantage V logo and the ring-and-check celebration used on success screens. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 4883906 | feat(core): add derived controller base and UI message listener | ChangeNotifier base that recomputes state from repositories, one-shot UI messages and a snackbar listener with undo support. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 49b099d | feat(iam): add identity domain and in-memory auth repository | User, credentials, registration draft, password and email policies, plus a mock identity provider with simulated latency. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 58a6e13 | feat(iam): add session, registration and recovery controllers | Sign-in and biometric session handling, four-step registration validation and the email/code/new-password recovery flow with resend countdown. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | a219c15 | feat(iam): add shared auth flow components | Auth header, animated stepper, password strength meter, step intro, tiles and underlined links. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 5e8de3c | feat(iam): add splash and login screens | Animated brand splash and the login with corporate email, biometric prompt and SSO shortcuts. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | a955cb2 | feat(iam): add multi-step registration flow | Personal data, contact and access, professional profile, role selection and account-ready summary. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | a40934a | feat(iam): add password recovery flow | Email request, six-digit OTP input with shake on error, new password checklist and secure success log. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 58d5aca | feat(pto): add project and task domain with seeded repository | Project, task, status and priority models, initiative metadata helpers and an in-memory repository seeded with a demo portfolio. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | b74eb2a | feat(gro): add risk and milestone domain with seeded repositories | Risk severity/status, milestones, seed content keys and in-memory repositories aligned with the demo portfolio. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | bd6e353 | feat(pto): add portfolio and kanban controllers | Portfolio dashboard, milestone digest, project provisioning and task actions, plus the filtered kanban board with task creation. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | a47508d | feat(gro): add governance controllers and policy store | Project risk/milestone actions with undo and status sync, governance policies and the portfolio compliance hub with audit and optimization. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 4a6de8d | feat(ass): add analytics controller and report exporter | Period-scoped KPIs (efficiency, SPI/CPI, budget, health, capacity) aggregating PTO and GRO data, and the executive export builder. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | d04b324 | feat(pm): add profile domain, repository and controller | Operational preferences, in-memory profile store and portfolio-derived profile metrics with explicit save. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | e23699a | feat(core): add composition root, app settings and shell navigator | AppServices wires every bounded context, AppSettings holds language, theme and onboarding state, and ShellNavigator defines cross-context navigation. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 56c1506 | feat(gro): add GRO UI helpers and add-record dialogs | Severity colors and labels, localized seed titles, target date formatting and the register risk / schedule gate dialogs. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 355919e | feat(pto): add PTO UI helpers and kanban labels | Localized project, task and status labels, date formatting, kanban status/priority styling and priority badge. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | f8efafc | feat(pto): add home dashboard | Greeting, quick actions, priority risk alert, count-up KPI tiles, projects in focus and governance agenda. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 6cd3d40 | feat(pto): add projects hub | Portfolio KPIs, search, status filters, project cards with contextual actions and delete confirmation. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 736e43c | feat(pto): add project detail with evidence capture and report | Project summary, attention chips, task list with simulated evidence camera, quick actions sheet and shareable report preview. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 109586f | feat(pto): add create initiative screen | Provisioning form with identification, timeline, governance status, compliance switches and risk domain classification. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 05fb3c6 | feat(pto): add interactive kanban board | Swipeable status columns and compact view, sprint header and burndown, move with undo, create-task sheet and success dialog. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 4f98684 | feat(pto): add strategic roadmap | Quarter filter, roadmap velocity, task workload bar and expandable milestone arc with critical blockers. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 873f2da | feat(gro): add governance hub, risk matrix and milestone timeline | Compliance hero, frameworks, bandwidth, optimization, budget and policy toggles, swipe-to-resolve risks and toggleable gate timeline. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 9dd42dd | feat(ass): add advanced analytics dashboard | Period chips, efficiency trend and health donut charts, KPI cards, budget and capacity breakdowns, risk drill-down and export sheet. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 9494789 | feat(pm): rebuild profile screen with account and preference sheets | Profile hero, KPIs, account and security, PMO preferences, Dark Studio, language switch, access tier, avatar picker and logout confirmation. | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | 2b9ed44 | feat(core): wire auth gate and tabbed app shell | Splash/login/register/recovery gate, five-tab shell with nested navigation for full-screen flows and first-run onboarding. Removes the placeholder screens an... | 2026-11-10 |
| [MDEPS-Team/MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | feature/flutter-figma-ui | e89023b | test: cover auth, navigation, profile and layout overflow | Registration validation, five-tab tour, language switch, profile modals and logout, project hub to kanban, and phone-width overflow smoke tests in light and... | 2026-11-10 |


#### Landing Page

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | feat/landing-3d-redesign | a58b55f | feat: rediseño "Observatorio" de la landing con orrery 3D | - Hero con vista 3D del portafolio en canvas (sin librerías): órbitas = avance, luz = salud; arrastre, teclado, inclinación con scroll, chips y lectura. - Or... | 2026-11-05 |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | feat/landing-3d-redesign | 11cdae6 | chore: excluir artefactos locales de Playwright | — | 2026-11-05 |
| [MDEPS-Team/MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | feat/landing-3d-redesign | 1079637 | chore: limpiar archivos de herramientas y ampliar README | - Elimina .idea, .impeccable, DESIGN.md y PRODUCT.md del repositorio. - README: añade tecnologías, sistema visual y flujo de trabajo. | 2026-11-05 |


Las fechas de estas tablas corresponden a la fecha local registrada en main (hora de Lima).

<a id="4225-testing-suite-evidence-for-sprint-review"></a>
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


**Inventario de pruebas de widgets registrado en main**

| Test ID | Test Type | Related User Story | Test | Description |
| :--- | :--- | :--- | :--- | :--- |
| WT01 | Widget Test | US18 | `Muestra el splash y luego la pantalla de login` | Verifica que la aplicación muestre el splash con la versión y luego la pantalla de inicio de sesión. |
| WT02 | Widget Test | US19 | `El registro valida los campos obligatorios` | Verifica que el registro muestre los errores de campos obligatorios y de fecha de nacimiento al intentar avanzar sin datos. |
| WT03 | Widget Test | US03, US14 | `Login → onboarding → recorre las 5 pestañas` | Verifica el inicio de sesión, el onboarding y la navegación por las pestañas de inicio, proyectos, analítica, gobernanza y perfil. |
| WT04 | Widget Test | — (requisito de i18n) | `El perfil cambia el idioma de toda la app a inglés` | Verifica que al seleccionar inglés en el perfil la interfaz cambie de idioma. |
| WT05 | Widget Test | US05, US07 | `Recorre las pantallas secundarias sin desbordes (dark: false / true)` | Se parametriza en tema claro y oscuro; abre Roadmap, riesgos, hitos, creación de proyecto, Kanban y la hoja de nueva tarea, y verifica que se muestren sin desbordes. |
| WT06 | Widget Test | US20, US21 | `Perfil: foto, editar cuenta y cerrar sesión con confirmación` | Verifica la actualización del avatar, la apertura de la edición de cuenta y el cierre de sesión con confirmación. |
| WT07 | Widget Test | US03, US05 | `Abre el detalle de un proyecto y el kanban desde Proyectos` | Verifica la navegación desde el hub de proyectos hacia el detalle de proyecto y el tablero Kanban. |

El inventario muestra las pruebas incorporadas en AV2. Algunas corresponden a historias que el backlog actualizado asigna al Sprint 3. Las reproducciones locales se ejecutaron el 29/11/2026, hora de Lima, sobre revisiones históricas.

| Repositorio / revisión | Comando | Resultado de la reproducción |
|:----------------------|:--------|:-----------------------------|
| [Backend, `ee8bf96`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9) | `dotnet test vantagePMO-platform.Tests/vantagePMO-platform.Tests.csproj` | 4 pruebas aprobadas. Los datos de Analytics se prepararon en memoria. |
| [Flutter, `c26c691`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/c26c691b54023bbb9e85c04bcd7548ae78e709cd) | `flutter test --reporter expanded` | 8 de 8 pruebas de widgets aprobadas. |
| [Android, `6bcaad1`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/6bcaad11bfa85726474e2b441020ee857dee4351) | `./gradlew --no-daemon testDebugUnitTest` | RESULTADO_ANDROID_AV2 |

**Commits de pruebas disponibles en el corte AV2**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feature/4.2.1.5-testing` | [`ff70649`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ff70649b272895c60ee23708ae4367a4487f7390) | test: add sprint 1 backend test suite | — | 2026-10-05 13:00 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `feature/flutter-figma-ui` | [`e89023b`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/e89023b005f5608d29de7470ede96a5f514728b4) | test: cover auth, navigation, profile and layout overflow | Registration validation, five-tab tour, language switch, profile modals and logout, project hub to kanban, and phone-width overflow smoke tests in light and dark themes. | 2026-11-10 16:43 |

El 200 histórico de `GET /api/v1/risks` se conserva en 4.2.2.7. Las suites citadas dejan pendientes verificaciones de registro y reclasificación de riesgos, exportación con datos consolidados, generación de alertas para destinatarios y asociación y versionado de documentos.

<a id="4226-execution-evidence-for-sprint-review"></a>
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


**Landing Page publicada durante AV2**

![Landing Page desplegada](assets/images/chapter-4/sprint-2/landing-deployed.png)

La captura muestra el rediseño integrado durante AV2. La integración Android con la API se describe en el reporte de participación y los commits de 4.2.2.4.

### Planes y precios
![Planes y precios de Vantage PMO](assets/vantage-planes-precios.png)

### Asistente IA y estado del portafolio
![Asistente IA y estado del portafolio](assets/vantage-asistente-ia-estado-portafolio.png)

### Asistente IA para planificación de proyectos
![Asistente IA para planificación de proyectos](assets/vantage-asistente-ia-plan-proyecto.png)

<a id="4227-services-documentation-evidence-for-sprint-review"></a>
#### 4.2.2.7. Services Documentation Evidence for Sprint Review

El historial del backend mantiene [ee8bf96](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9) en el corte de AV2. El inventario siguiente reproduce los contratos de referencia asociados a las interfaces Retrofit. La ejecución histórica está acreditada para la consulta de riesgos mostrada al final.

**URL registrada en AV2 (servicio actualizado en TB2)** · [Swagger UI](https://mdeps-back-end-production-1d49.up.railway.app/swagger/index.html)

**Repositorio de Web Services:** [MDEPS-Team/MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End)

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :---: | :--- | :--- | :--- |
| Analytics | Get all analytics dashboards | GET | `/api/v1/analytics` | — | 200 Analytics dashboards found. (`AnalyticsDashboardResource[]`) |
| Authentication | Sign in | POST | `/api/v1/authentication/sign-in` | Body `SignInResource` | 200 The user was authenticated (`AuthenticatedUserResource`); 400 Invalid username or password |
| Authentication | Sign-up | POST | `/api/v1/authentication/sign-up` | Body `SignUpResource` | 200 The user and profile were created successfully; 400 The sign-up data is invalid; 409 The username or email is already taken |
| Boards | Get all boards | GET | `/api/v1/boards` | — | 200 OK |
| ChatMessages | Get all chat messages | GET | `/api/v1/chat-messages` | — | 200 Messages found. (`ChatMessageResource[]`) |
| ChatMessages | Create a chat message | POST | `/api/v1/chat-messages` | Body `CreateChatMessageResource` | 201 Message created. (`ChatMessageResource`); 400 Invalid message data. |
| Chats | Get all chats | GET | `/api/v1/chats` | — | 200 Chats found. (`ChatResource[]`) |
| Chats | Create a chat | POST | `/api/v1/chats` | Body `CreateChatResource` | 201 Chat created. (`ChatResource`); 400 Invalid chat data. |
| CollaborationTasks | Get dashboard or collaboration tasks | GET | `/api/v1/tasks` | `boardId` (consulta), `scope` (consulta) | 200 OK |
| CollaborationTasks | Create a collaboration task | POST | `/api/v1/tasks` | Body `CreateCollaborationTaskResource` | 200 OK |
| CollaborationTasks | Update a collaboration task | PUT | `/api/v1/tasks/{id}` | `id` (ruta), Body `UpdateCollaborationTaskResource` | 200 OK |
| CollaborationTasks | Delete a collaboration task | DELETE | `/api/v1/tasks/{id}` | `id` (ruta) | 200 OK |
| ComplianceMetrics | Get compliance metrics | GET | `/api/v1/compliance-metrics` | — | 200 Compliance metrics found. (`ComplianceMetricsResource[]`) |
| Meetings | Get all meetings | GET | `/api/v1/meetings` | — | 200 Meetings found. (`MeetingResource[]`) |
| Meetings | Create a meeting | POST | `/api/v1/meetings` | Body `CreateMeetingResource` | 201 Meeting created. (`MeetingResource`); 400 Invalid meeting data. |
| Profiles | Get a profile by id | GET | `/api/v1/profiles/{id}` | `id` (ruta) | 200 The profile was found. (`ProfileResource`); 404 The profile does not exist. |
| Profiles | Update a profile | PATCH | `/api/v1/profiles/{id}` | `id` (ruta), Body `UpdateProfileResource` | 200 The profile was updated. (`ProfileResource`); 400 The profile data is invalid.; 404 The profile does not exist.; 409 The email is already registered. |
| Profiles | Get a profile by email | GET | `/api/v1/profiles` | `email` (consulta) | 200 The profile was found. (`ProfileResource`); 400 The email query parameter is missing.; 404 The profile does not exist. |
| Projects | Get all projects | GET | `/api/v1/projects` | — | 200 Projects found. (`ProjectResource[]`) |
| Projects | Create a project | POST | `/api/v1/projects` | Body `CreateProjectResource` | 201 Project created. (`ProjectResource`); 400 Invalid project data. |
| Projects | Get a project by id | GET | `/api/v1/projects/{id}` | `id` (ruta) | 200 Project found. (`ProjectResource`); 404 Project not found. |
| Projects | Update a project | PUT | `/api/v1/projects/{id}` | `id` (ruta), Body `UpdateProjectResource` | 200 Project updated. (`ProjectResource`); 400 Invalid project data.; 404 Project not found. |
| Reports | Get all executive project reports | GET | `/api/v1/reports` | — | 200 Reports found. (`ReportResource[]`) |
| ResourcePlanning | Get all resource planning dashboards | GET | `/api/v1/resource-planning` | — | 200 Resource planning dashboards found. (`ResourcePlanningDashboardResource[]`) |
| RiskMatrix | Get risk matrices | GET | `/api/v1/risk-matrix` | — | 200 Risk matrices found. (`RiskMatrixResource[]`) |
| Risks | Get all risks | GET | `/api/v1/risks` | — | 200 Risks found. (`RiskResource[]`) |
| Stats | Get stats by user id or list all portfolio stats | GET | `/api/v1/stats` | `userId` (consulta) | 200 Stats found. |
| SupportTickets | Get all support tickets | GET | `/api/v1/support-tickets` | — | 200 Support tickets found. (`SupportTicketResource[]`) |
| SupportTickets | Create a support ticket | POST | `/api/v1/support-tickets` | Body `CreateSupportTicketResource` | 201 Support ticket created. (`SupportTicketResource`); 400 Invalid support ticket data. |
| SupportTickets | Update a support ticket | PUT | `/api/v1/support-tickets/{id}` | `id` (ruta), Body `UpdateSupportTicketResource` | 200 Support ticket updated. (`SupportTicketResource`); 400 Invalid support ticket data.; 404 Support ticket not found. |
| Users | Get profile by user id | GET | `/api/v1/users/{id}` | `id` (ruta) | 200 The profile was found. (`ProfileResource`); 404 The profile does not exist. |
| Users | Update profile or password by user id | PATCH | `/api/v1/users/{id}` | `id` (ruta), Body `FrontPatchUserResource` | 200 The profile was updated. (`ProfileResource`) |
| UserSchedules | Operación de UserSchedules | POST | `/api/v1/user-schedules` | Body `CreateScheduleResource` | 200 OK (`ScheduleResource`) |
| UserSchedules | Operación de UserSchedules | GET | `/api/v1/user-schedules/user/{userId}` | `userId` (ruta) | 200 OK (`ScheduleResource[]`) |
| UserSchedules | Operación de UserSchedules | GET | `/api/v1/user-schedules/user/{userId}/range` | `userId` (ruta), `startDate` (consulta), `endDate` (consulta) | 200 OK (`ScheduleResource[]`) |
| UserSettings | Get user settings | GET | `/api/v1/user-settings` | — | 200 User settings found. (`UserSettingsResource`); 404 User settings not found. |
| UserSettings | Update user settings | PUT | `/api/v1/user-settings` | Body `UpdateUserSettingsResource` | 200 User settings updated. (`UserSettingsResource`); 404 User settings not found. |

**Ejemplo de interacción con datos de muestra:** `GET /api/v1/risks` (US07 - Registrar y realizar seguimiento de riesgos), ejecutado desde la documentación desplegada el 2026-11-11, retorna `200 OK` con la lista de riesgos registrados. Cada elemento incluye su identificador, descripción, severidad, probabilidad, impacto, estado y segmento:

```json
{
  "id": 1,
  "riskId": "R-01",
  "description": "Cloud API Vulnerability detected in Segment B staging environments. Unauthorized access potential via deprecated OAuth endpoint.",
  "severity": "CRITICAL",
  "likelihood": "POSSIBLE",
  "impact": "HIGH",
  "status": "open",
  "daysOpen": 12,
  "hasActionPlan": true,
  "segment": "Segment B"
}
```

![Documentación Swagger desplegada en Railway](assets/images/chapter-4/sprint-2/swagger-overview.png)

*Figura. Documentación OpenAPI de Vantage PMO API desplegada en Railway.*

![Ejecución de GET /api/v1/risks desde Swagger](assets/images/chapter-4/sprint-2/swagger-get-risks.png)

*Figura. Ejecución de `GET /api/v1/risks` desde Swagger con respuesta 200 y datos de muestra.*

Los commits del Sprint 2 relacionados con el consumo de los servicios documentados son:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/iam | 4ac9f8f | feat(iam): implement ViewModels, RESTful API integration logic and restore navigation | — | 2026-11-04 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/android-network-iam | 09ffd31 | feat(android): connect Sign-In and Sign-Up flows with Railway backend and fix JWT token settings | — | 2026-11-10 |
| [MDEPS-Team/MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | feature/Connection-backend-and-frontend | b14932e | Connection-backend-and-frontend | — | 2026-11-10 |


GET /api/v1/reports consulta reportes existentes; la exportación móvil de 4.2.2.6 es una operación distinta. Los códigos de las tablas son los declarados en OpenAPI; la captura acredita específicamente GET /api/v1/risks.

**Commit de la documentación de Web Services reutilizada en AV2**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `main` | [`062e857`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/062e85788c3d756926cc1bb5a2e93f3f95262508) | feat: backend migration | — | 2026-10-03 21:28 |

<a id="4228-software-deployment-evidence-for-sprint-review"></a>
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



**Publicación registrada en las evidencias de main**

- **Landing Page.** GitHub Pages tomó la raíz de `main`. La [ejecución 42737508345](https://github.com/MDEPS-Team/MDEPS-Landing-page/actions/runs/42737508345) registra el éxito para [9c3c684](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/9c3c6849f2633fab390b8c77b1d53850fab5526a) el 10/11/2026 a las 01:42:08 UTC. La captura histórica figura en 4.2.2.6.
- **Backend.** La captura de 4.2.2.7 muestra HTTP 200 en `GET /api/v1/risks` y fecha de servidor 11/11/2026. El [registro 7670702437](https://api.github.com/repos/MDEPS-Team/MDEPS-Back-End/deployments/7670702437/statuses) muestra intentos fallidos. Queda pendiente el identificador del despliegue que atendió la solicitud de la captura.
- **Aplicaciones.** Falta identificar el servicio concreto, el artefacto, la versión, la fecha de distribución y el dispositivo de prueba de Android y Flutter.

<a id="4229-team-collaboration-insights-during-sprint"></a>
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


**Recuento complementario sin merges y participación en el informe**

La tabla de main excluye merges y utiliza las cuentas allí identificadas. Su alcance difiere del recuento previo con merges y cuentas separadas; ambos recuentos no se suman.

| Repositorio | Fuentes Alvarez, Angiela Stephany | Guillen Giraldo, Mike Dylan | Mendoza Machoa, Lionel Snayder | Pacheco Lavado, Rafael Agustin | Quiliano Motta, Kirk Douglas |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MDEPS-Front-End (Android) | 0 | 17 | 27 | 0 | 0 |
| MDEPS-flutter | 0 | 34 | 5 | 0 | 0 |
| MDEPS-Landing-page | 0 | 3 | 0 | 0 | 0 |
| MDEPS-Back-End | 0 | 0 | 0 | 0 | 0 |
| MDEPS-report | 9 | 9 | 0 | 1 | 2 |

![Contribuciones en el repositorio del informe](assets/images/insights/av2-report-contributors.png)

*Figura. Contribuciones por integrante en el repositorio del informe (GitHub Insights).*

Como referencia acumulada, la siguiente tabla resume los commits registrados por cada integrante desde el inicio del proyecto (primer commit del 2026-09-02) hasta el 2026-11-11, considerando todas las ramas y sin contar merges:

| Repositorio | Fuentes Alvarez, Angiela Stephany | Guillen Giraldo, Mike Dylan | Mendoza Machoa, Lionel Snayder | Pacheco Lavado, Rafael Agustin | Quiliano Motta, Kirk Douglas |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MDEPS-Front-End (Android) | 0 | 17 | 27 | 0 | 1 |
| MDEPS-flutter | 0 | 34 | 5 | 0 | 0 |
| MDEPS-Landing-page | 0 | 3 | 2 | 1 | 1 |
| MDEPS-Back-End | 0 | 0 | 1 | 1 | 1 |
| MDEPS-report | 28 | 99 | 29 | 3 | 10 |
| **Total** | **28** | **153** | **64** | **5** | **13** |

<a id="423-sprint-3"></a>
### 4.2.3. Sprint 3 — TB2

<a id="4-2-3-sprint-3"></a>

El tercer sprint corresponde a la preparación de la entrega final TB2.
Su alcance conserva las once historias del Product Backlog actualizado:
US08, US14, US06, US10, US19, US18, US15, US20, US21, TS02 y TS03,
con un total de **43 Story Points**.
El propósito es integrar la gestión de capacidad, el acceso móvil a
proyectos, la comunicación de bloqueos, la captura de evidencias y el
control de acceso por roles dentro de una experiencia consistente.

La documentación distingue el compromiso del sprint de los componentes
ya presentes en las versiones consultadas. El historial de las ramas
main mantiene las versiones descritas en AV2; por ello, los componentes
reutilizados se identifican como base técnica y no como nuevos avances
producidos durante el Sprint 3.

<a id="4231-sprint-planning-3"></a>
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
| **Sprint 3 Goal** | Permitir que el Project Manager consulte proyectos desde el móvil y gestione la capacidad de sus recursos, mientras los miembros comunican bloqueos y adjuntan evidencias y el administrador controla el acceso por roles. El cumplimiento se evaluará mediante las historias aceptadas respecto de las once historias comprometidas, usando los criterios de aceptación de 2.4.1. |
| **Sprint 3 Velocity** | 43 Story Points como capacidad de referencia del backlog actualizado. |
| **Sum of Story Points** | 43 Story Points: US08 (8), US14 (5), US06 (3), US10 (5), US19 (5), US18 (3), US15 (5), US20 (2), US21 (1), TS02 (3), TS03 (3). |

El plan prioriza las dependencias entre consulta de proyectos, tareas y
evidencias. La comprobación de permisos atraviesa esos recorridos;
la asignación de recursos debe evaluar tanto disponibilidad como
sobrecarga y la consulta móvil debe contrastar información local y remota.


El compromiso comprende además acceso, recuperación, registro, perfil y cierre de sesión (US18–US21), persistencia local y notificaciones externas (TS02 y TS03).

<a id="4232-aspect-leaders-and-collaborators"></a>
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

<a id="4233-sprint-backlog-3"></a>
#### 4.2.3.3. Sprint Backlog 3

<a id="4-2-3-3-sprint-backlog-3"></a>

El Sprint Backlog conserva los identificadores, prioridades y puntos de
la sección 2.4.3. El tablero del proyecto es
[Trello — Aplicaciones Móviles](https://trello.com/b/Gzag7ZlN/aplicaciones-moviles).

| # Orden | Story ID | Título | Prioridad | Story Points | Sprint |
|:--------:|:---------|:-------|:---------:|:------------:|:-------:|
| 20 | US08 | Asignar recursos considerando su capacidad | Alta | 8 | Sprint 3 |
| 21 | US14 | Consultar información de proyectos desde un dispositivo móvil | Alta | 5 | Sprint 3 |
| 22 | US06 | Comunicar bloqueos y observaciones de una tarea | Media | 3 | Sprint 3 |
| 23 | US10 | Registrar evidencia utilizando un recurso del dispositivo | Media | 5 | Sprint 3 |
| 24 | US19 | Crear una cuenta en Vantage PMO | Media | 5 | Sprint 3 |
| 25 | US18 | Acceder a la cuenta y recuperar la contraseña | Media | 3 | Sprint 3 |
| 26 | US15 | Gestionar roles y permisos | Media | 5 | Sprint 3 |
| 27 | US20 | Actualizar la información del perfil | Media | 2 | Sprint 3 |
| 28 | US21 | Cerrar la sesión de forma segura | Media | 1 | Sprint 3 |
| 29 | TS02 | Implementar almacenamiento local en la aplicación móvil | Alta | 3 | Sprint 3 |
| 30 | TS03 | Integrar un servicio externo de notificaciones móviles | Media | 3 | Sprint 3 |

**Descomposición técnica del trabajo**

| **Story** | **Actividad de ingeniería** | **Resultado a comprobar** |
|:----------|:----------------------------|:--------------------------|
| US19 | Diseñar el formulario de registro de usuarios con los campos personales, de contacto, perfil profesional y selección de rol. | Presentar un formulario que permita ingresar los datos necesarios para crear una cuenta. |
| US19 | Implementar el registro de usuarios y la validación de los campos obligatorios. | Crear la cuenta cuando los datos sean válidos y rechazar registros con información obligatoria incompleta. |
| US18 | Implementar el formulario de inicio de sesión y su integración con el servicio de autenticación. | Permitir el acceso con credenciales válidas y rechazar credenciales incorrectas. |
| US18 | Implementar el flujo de recuperación de contraseña mediante código de verificación enviado al correo electrónico. | Permitir verificar el código, actualizar la contraseña y acceder utilizando las nuevas credenciales. |
| US20 | Diseñar la interfaz de consulta y edición de la información del perfil del usuario. | Mostrar los datos personales y permitir acceder a su edición. |
| US20 | Implementar la actualización de datos personales y fotografía de perfil. | Guardar los cambios realizados y conservar la fotografía asociada a la cuenta. |
| US21 | Implementar la funcionalidad de cierre de sesión para usuarios autenticados. | Finalizar la sesión activa y restringir el acceso a las funcionalidades que requieren autenticación. |
| US21 | Gestionar la confirmación del cierre de sesión y la eliminación de las credenciales almacenadas. | Mantener la sesión activa cuando se cancela la operación y eliminar las credenciales cuando se confirma. |
| TS02 | Implementar el mecanismo de almacenamiento local para la información relevante de los proyectos. | Conservar localmente los datos obtenidos desde los servicios internos. |
| TS02 | Implementar la recuperación y actualización de información persistida entre sesiones. | Recuperar los datos almacenados al reiniciar la aplicación y mantener su consistencia. |
| TS03 | Integrar el servicio externo de notificaciones móviles con los componentes correspondientes del sistema. | Permitir que los eventos configurados soliciten el envío de notificaciones al servicio externo. |
| TS03 | Implementar el manejo de respuestas y errores del servicio de notificaciones. | Identificar el resultado de las solicitudes y controlar los errores cuando el servicio no se encuentre disponible. |

La tabla descompone los escenarios existentes de 2.4.1 en trabajo técnico;
no atribuye identificadores, horas o estados de tarjetas de Trello a
actividades que no figuran en las fuentes consultadas.

**Registro de tareas de ingeniería incorporado en main**

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 03</th>
  </tr>
  <tr>
    <th colspan="2">User Story</th>
    <th colspan="2">Work-item / Task</th>
    <th colspan="4"></th>
  </tr>
  <tr>
    <th>ID</th>
    <th>Title</th>
    <th>ID</th>
    <th>Title</th>
    <th>Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>
  <tr>
    <td>US08</td>
    <td>Asignar recursos considerando su capacidad</td>
    <td>T032</td>
    <td>Diseño del módulo de recursos</td>
    <td>Definir la estructura para registrar recursos y visualizar su disponibilidad y capacidad dentro de los proyectos.</td>
    <td>4 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T033</td>
    <td>Implementación de asignación de recursos</td>
    <td>Desarrollar las funcionalidades para asignar recursos considerando su disponibilidad y capacidad.</td>
    <td>10 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US14</td>
    <td>Consultar información de proyectos desde un dispositivo móvil</td>
    <td>T034</td>
    <td>Diseño de interfaz móvil</td>
    <td>Diseñar la interfaz que permita consultar información de los proyectos desde dispositivos móviles.</td>
    <td>4 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T035</td>
    <td>Implementación de acceso móvil</td>
    <td>Desarrollar la funcionalidad para consultar la información de los proyectos mediante dispositivos móviles.</td>
    <td>8 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US06</td>
    <td>Comunicar bloqueos y observaciones de una tarea</td>
    <td>T036</td>
    <td>Diseño de registro de bloqueos</td>
    <td>Definir los campos y componentes necesarios para registrar bloqueos y observaciones asociados a las tareas.</td>
    <td>3 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T037</td>
    <td>Implementación de comentarios y bloqueos</td>
    <td>Desarrollar las funcionalidades para registrar y consultar bloqueos y observaciones relacionadas con las tareas.</td>
    <td>6 h</td>
    <td>Fuentes Alvarez, Angiela Stephany</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US10</td>
    <td>Registrar evidencia utilizando un recurso del dispositivo</td>
    <td>T038</td>
    <td>Diseño de captura de evidencias</td>
    <td>Definir el flujo de interacción para capturar y adjuntar evidencias utilizando recursos disponibles en el dispositivo.</td>
    <td>4 h</td>
    <td>Guillen Giraldo, Mike Dylan</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T039</td>
    <td>Implementación de registro de evidencias</td>
    <td>Desarrollar la funcionalidad para registrar y asociar evidencias a las actividades de los proyectos.</td>
    <td>8 h</td>
    <td>Mendoza Machoa, Lionel Snayder</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>US15</td>
    <td>Gestionar roles y permisos</td>
    <td>T040</td>
    <td>Diseño de roles y permisos</td>
    <td>Definir los roles de usuario y los permisos correspondientes para controlar el acceso a las funcionalidades del sistema.</td>
    <td>4 h</td>
    <td>Pacheco Lavado, Rafael Agustin</td>
    <td>Done</td>
  </tr>
  <tr>
    <td></td><td></td>
    <td>T041</td>
    <td>Implementación de control de acceso</td>
    <td>Desarrollar las reglas de autorización y asignación de permisos de acuerdo con los roles definidos.</td>
    <td>10 h</td>
    <td>Quiliano Motta, Kirk Douglas</td>
    <td>Done</td>
  </tr>
</table>

<a id="4234-development-evidence-for-sprint-review"></a>
#### 4.2.3.4. Development Evidence for Sprint Review

<a id="4-2-3-4-development-evidence-for-sprint-review"></a>

El backend y Android incorporaron cambios en sus ramas `main` el 29/11/2026. Flutter integró `develop` en `main` el 30/11/2026 y la landing publicó el video About the Product ese mismo día. Las tablas por repositorio muestran el primer corte del 29/11; los cambios posteriores se listan en **Actualización del 30/11/2026**. Las fechas provienen de Git. La planificación del Sprint 3 figura como referencial en 4.2.3.1.

- **Web Services.** Se añadió el filtro por usuario para proyectos, operaciones dedicadas de tareas y riesgos, consulta de perfil por usuario, persistencia de preferencias y analítica consolidada. Los cambios llegaron a `main` con el [PR #3](https://github.com/MDEPS-Team/MDEPS-Back-End/pull/3).
- **Android.** `OfflineFirstProjectRepository` combina Retrofit y Room. Se añadieron sincronización de riesgos, perfil y preferencias, y pruebas de mapeo. La integración consta en el [PR #12](https://github.com/MDEPS-Team/MDEPS-Front-End/pull/12). CameraX y la asociación de URI a tareas ya existían en AV2.
- **Flutter.** Incorporó inicio de sesión y registro con Railway, sincronización de proyectos, tareas, riesgos, perfil y analítica, SQLite local, captura con `image_picker`, biometría, exportación PDF, consulta de feriados en Nager.Date y la pantalla de Términos y Condiciones. Los cambios están en `main`.
- **Android (30/11).** Se añadieron la pantalla de Términos y Condiciones (accesible desde el registro y el perfil) y el servicio externo Nager.Date, que avisa si la fecha de una iniciativa o un hito es feriado en el Perú.
- **Pendiente de TS03.** Falta integrar un proveedor de notificaciones; el servicio de feriados no lo reemplaza.

**Backend** · [Comparación desde AV2](https://github.com/MDEPS-Team/MDEPS-Back-End/compare/ee8bf9681f095fdd3dc1ef8bcb6ea89daf9b22d9...f96a58613b3392d104b57a6a99e9ba7eb16107a1)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`a2399a0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/a2399a05b5972b6b7a478c4e2b72b6cbc2baabe3) | feat(health): add database-aware health check endpoint | — | 2026-11-29 19:07 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`19d2e75`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/19d2e75a2dcfd432a51e72abe34470ce1c64f3ee) | feat(swagger): add JWT Bearer security definition to OpenAPI | — | 2026-11-29 19:10 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`5b6e7ce`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/5b6e7ce79860d81a49f6945341642e1cca187cc7) | feat(profiles): add userId lookup endpoint and clean date validation | — | 2026-11-29 19:14 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`0fa8863`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/0fa88631876f9ba181f6951a109ceeb16dde5be9) | feat(settings): persist user preferences per userId in MySQL | — | 2026-11-29 19:22 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`3cb7bd5`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/3cb7bd56419df2ca2a712323f7fff432e9937879) | feat(projects): support userId filter, descending order and DELETE endpoint | — | 2026-11-29 19:26 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`2fc8359`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/2fc8359e400d0aabe81eaae5d07d0042383db04d) | feat(tasks): add mobile-friendly collaboration-tasks endpoints and safe defaults | — | 2026-11-29 19:32 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`e2b0859`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/e2b08598e3ecaf9754742b012cc6487ed71f6378) | feat(risks): implement POST, PUT and DELETE endpoints for mobile governance | — | 2026-11-29 19:37 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`bd44483`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/bd4448311c6123cdfcb8394c19765b1c7d732b1f) | feat(analytics): add live-summary endpoint computed from projects, tasks and risks | — | 2026-11-29 19:41 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`1000dc8`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/1000dc84c8c26d7065c853bdf958ce932889eb60) | feat(core): standardize ProblemDetails error responses and mobile JSON options | — | 2026-11-29 19:44 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`ef3c1c0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ef3c1c06962c3734ad60af45c9a2d1de47b0b152) | feat(api): add single-item GET by id endpoints for tasks and risks | — | 2026-11-29 19:47 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `develop` | [`03ef50a`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/03ef50a78190c71e58122bd59858d4047777d7db) | Merge pull request #2 from MDEPS-Team/feat/mobile-api-enhancements | Feat/mobile api enhancements | 2026-11-29 19:49 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `main` | [`f96a586`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/f96a58613b3392d104b57a6a99e9ba7eb16107a1) | Merge pull request #3 from MDEPS-Team/develop | Develop | 2026-11-29 19:50 |

**Android** · [Comparación desde AV2](https://github.com/MDEPS-Team/MDEPS-Front-End/compare/6bcaad11bfa85726474e2b441020ee857dee4351...3bbfd4b0588ae7ed1ac38f48966d36814da5e6eb)

La comparación de Git incluye `59a2dbb`, fechado el 09/11/2026 en Lima y registrado en 4.2.2.4. Se conserva como antecedente de AV2.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`a2399a0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/a2399a05b5972b6b7a478c4e2b72b6cbc2baabe3) | feat(health): add database-aware health check endpoint | — | 2026-11-29 19:07 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`19d2e75`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/19d2e75a2dcfd432a51e72abe34470ce1c64f3ee) | feat(swagger): add JWT Bearer security definition to OpenAPI | — | 2026-11-29 19:10 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`5b6e7ce`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/5b6e7ce79860d81a49f6945341642e1cca187cc7) | feat(profiles): add userId lookup endpoint and clean date validation | — | 2026-11-29 19:14 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`0fa8863`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/0fa88631876f9ba181f6951a109ceeb16dde5be9) | feat(settings): persist user preferences per userId in MySQL | — | 2026-11-29 19:22 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`3cb7bd5`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/3cb7bd56419df2ca2a712323f7fff432e9937879) | feat(projects): support userId filter, descending order and DELETE endpoint | — | 2026-11-29 19:26 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`2fc8359`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/2fc8359e400d0aabe81eaae5d07d0042383db04d) | feat(tasks): add mobile-friendly collaboration-tasks endpoints and safe defaults | — | 2026-11-29 19:32 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`e2b0859`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/e2b08598e3ecaf9754742b012cc6487ed71f6378) | feat(risks): implement POST, PUT and DELETE endpoints for mobile governance | — | 2026-11-29 19:37 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`bd44483`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/bd4448311c6123cdfcb8394c19765b1c7d732b1f) | feat(analytics): add live-summary endpoint computed from projects, tasks and risks | — | 2026-11-29 19:41 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`1000dc8`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/1000dc84c8c26d7065c853bdf958ce932889eb60) | feat(core): standardize ProblemDetails error responses and mobile JSON options | — | 2026-11-29 19:44 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`ef3c1c0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ef3c1c06962c3734ad60af45c9a2d1de47b0b152) | feat(api): add single-item GET by id endpoints for tasks and risks | — | 2026-11-29 19:47 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `develop` | [`03ef50a`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/03ef50a78190c71e58122bd59858d4047777d7db) | Merge pull request #2 from MDEPS-Team/feat/mobile-api-enhancements | Feat/mobile api enhancements | 2026-11-29 19:49 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `main` | [`f96a586`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/f96a58613b3392d104b57a6a99e9ba7eb16107a1) | Merge pull request #3 from MDEPS-Team/develop | Develop | 2026-11-29 19:50 |

**Flutter** · [Comparación desde AV2](https://github.com/MDEPS-Team/MDEPS-flutter/compare/c26c691b54023bbb9e85c04bcd7548ae78e709cd...3bab43df5482b8909e38c31574716a4eea01ee7b)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`871f76a`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/871f76a802b675d9862533b01c55d3c45fecd2d9) | feat(iam): connect sign-in and sign-up with Railway API and persist session | — | 2026-11-29 14:07 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`92cfe64`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/92cfe64c80abe364729a1b65d3e12788d80821e7) | feat(mobile): add sqflite persistence, camera, biometrics, fl_chart and pdf export | — | 2026-11-29 16:12 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`fdee25f`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/fdee25f087f22afe9b1b9d5a48ae26f084ba9fe1) | feat(gro): integrate Nager.Date public holidays API with local cache | — | 2026-11-29 16:38 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`3bab43d`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/3bab43df5482b8909e38c31574716a4eea01ee7b) | docs: add teammate setup and execution guide | — | 2026-11-29 17:19 |

**Actualización del 30/11/2026**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`49215f8`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/49215f8de41e6f2547dc5c869c9813f2b32a0934) | fix(pto): keep Kanban tasks when syncing projects | — | 2026-11-29 22:51 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`4b26284`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/4b262841578538c4c8bbcbdc351af3089a7c1022) | fix(pm): stop language switch from signing the user out | — | 2026-11-29 23:19 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`1b937ba`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/1b937ba81d1cc0c26e06f51ba6af48cf8d341d0c) | feat(ass): export analytics as a real Excel workbook | — | 2026-11-29 23:19 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`01f635d`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/01f635dfdb715bf983c8ad0a82b448fe898e3585) | feat(iam): link the device fingerprint to the user's account | — | 2026-11-29 23:19 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`83f9d39`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/83f9d3982184805088a82c1db92a8bf090f3356b) | Merge pull request #13 from MDEPS-Team/fix/kanban-task-sync | — | 2026-11-29 23:21 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`c3054f0`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/c3054f0884aa18a568d37c9c47a30e42b48f03db) | feat: add Terms and Conditions screen and public holiday service | — | 2026-11-30 12:47 |
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `main` | [`1e93c6c`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/1e93c6c3dc9c4066ca70d8ff461c35cadbbbcad4) | ci: build the debug APK on every push to main | — | 2026-11-30 12:47 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `main` | [`cc63952`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/cc639521fb8f6265b2671e585bd129ed2b8e8ca5) | feat: finalize Railway sync, holiday validation and biometric auth | — | 2026-11-30 01:43 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `main` | [`5cc8c8a`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/5cc8c8aa396fdf58858e07518d8f8d256448a7f6) | Merge pull request #6 from MDEPS-Team/feat/backend-sync | — | 2026-11-30 01:45 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `main` | [`f0ed91c`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/f0ed91ce10bf2aee26b4018337c047a27ee7c3be) | Merge pull request #7 from MDEPS-Team/develop | — | 2026-11-30 01:46 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `main` | [`3ba5df2`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/3ba5df2e5e5706958dfa3e4ebb4948dc0d9e4821) | feat(iam): add Terms and Conditions screen | — | 2026-11-30 12:49 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `main` | [`a0cf82c`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/a0cf82c93b8828905a6a24b85f07835c74d81ed1) | ci: build the release APK and run tests on every push to main | — | 2026-11-30 12:49 |
| [MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | `main` | [`7693e4e`](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/7693e4e44ec8fca6aa4d3b283df3d193e7f8636a) | feat: agregar video "About the product" en la sección Nosotros | — | 2026-11-30 12:14 |
| [MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | `main` | [`055e4df`](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/055e4df7cee54a05b5b411041d9f9f0e5b372979) | Merge branch 'develop' into main: video About the product | — | 2026-11-30 12:14 |
| [MDEPS-Landing-page](https://github.com/MDEPS-Team/MDEPS-Landing-page) | `main` | [`076a9d6`](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/076a9d60140086ecf6967f5f8b4bb5b3da4c7fdd) | feat: portada para el video "About the product" | — | 2026-11-30 12:28 |

<a id="4235-testing-suite-evidence-for-sprint-review"></a>
#### 4.2.3.5. Testing Suite Evidence for Sprint Review

<a id="4-2-3-5-testing-suite-evidence-for-sprint-review"></a>

Las ejecuciones de esta sección son reproducciones locales del 29/11/2026, hora de Lima. Se usaron repositorios aislados y datos de prueba. La base del backend fue [f96a586](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/f96a58613b3392d104b57a6a99e9ba7eb16107a1). Flutter se probó sobre [3bab43d](https://github.com/MDEPS-Team/MDEPS-flutter/commit/3bab43df5482b8909e38c31574716a4eea01ee7b) de `develop). Se intentó ejecutar la suite Android sobre [3bbfd4b](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/3bbfd4b0588ae7ed1ac38f48966d36814da5e6eb).

| Suite | Comando | Resultado local y alcance |
|:------|:--------|:-------------------------|
| Backend · xUnit y Reqnroll | `dotnet test vantagePMO-platform.Tests/vantagePMO-platform.Tests.csproj` | 4 pruebas preexistentes aprobadas. Con dos escenarios BDD añadidos localmente, 6 de 6 aprobadas. Los unit tests `SummaryKpisTests` y `PortfolioRoiTests` comprueban la construcción de valores. La integración de Analytics usa EF Core InMemory. |
| Flutter · IAM, feriados y SQLite | `flutter test test/iam_repository_test.dart test/public_holiday_test.dart test/sqlite_repositories_test.dart` | 10 pruebas aprobadas. IAM y feriados usan HTTP simulado. SQLite FFI verifica persistencia en memoria durante la sesión. |
| Flutter · persistencia en archivo | `flutter test test/pto_disk_reopen_test.dart` | 1 prueba aprobada. Recuperó proyecto y tarea tras reabrir SQLite en archivo y comprobó que una segunda cuenta empieza sin esos registros. |
| Flutter · suite completa | `flutter test --reporter expanded` | 18 de 18 pruebas existentes aprobadas en el reintento secuencial sobre los cuatro archivos originales. El primer intento se interrumpió por límite de tiempo. |
| Android · pruebas unitarias | `./gradlew --no-daemon testDebugUnitTest` | RESULTADO_ANDROID_TB2 |

**Compilación automática (30/11/2026).** GitHub Actions compiló el APK de depuración de Android en [1e93c6c](https://github.com/MDEPS-Team/MDEPS-Front-End/actions/runs/46482687925) y el APK de publicación de Flutter en [a0cf82c](https://github.com/MDEPS-Team/MDEPS-flutter/actions/runs/46482695135), donde además aprobó la suite `flutter test`. Esta compilación no ejecuta las pruebas unitarias de Android ni sustituye las pruebas en dispositivo físico.

**Trazabilidad por historia**

| Historia | Resultado de la comprobación y criterio pendiente |
|:---------|:-------------------------------------------------|
| US08 | BDD comprobó la lectura de una sobrecarga registrada. Pendientes el alta de la asignación y el cálculo de sobrecarga a partir de una nueva asignación. |
| US14 | BDD comprobó que el servicio de consulta filtra y ordena los proyectos por usuario. Pendiente el recorrido con sesión autorizada y cambio remoto reflejado en la aplicación. |
| US06 | Se inspeccionaron los contratos de tareas y el contador de comentarios. Pendientes la prueba de persistencia del motivo de un bloqueo y la recuperación del historial de comentarios. |
| US10 | Android emplea CameraX y Flutter usa `ImageSource.camera` en la revisión probada. Pendientes captura, denegación de permiso y asociación del archivo en dispositivo físico. |
| US15 | La selección de rol en el registro y el esquema Bearer se observaron en código y OpenAPI. Pendientes asignación administrativa y verificación de autorización por rol. |
| US18 | Flutter comprobó el contrato de acceso y las reglas de sesión con HTTP simulado. Pendientes el recorrido con cuentas de prueba y la recepción de OTP por correo. |
| US19 | Flutter comprobó campos obligatorios en interfaz y DTO con HTTP simulado. Pendiente alta con cuenta de prueba en un entorno aislado con backend. |
| US20 | Se inspeccionaron la sincronización de perfil en Android y la interfaz de foto y edición en Flutter. Pendiente confirmar persistencia con una cuenta real de prueba. |
| US21 | Flutter comprobó la eliminación local de tokens. Pendientes ambos recorridos completos de confirmación y cancelación en las versiones distribuidas. |
| TS02 | SQLite recuperó un proyecto y su tarea al reabrir el archivo local en Flutter. Pendiente el ciclo completo desde el servicio REST, reinicio de la aplicación y recuperación sin conectividad. |
| TS03 | La consulta externa de feriados se probó con respuestas simuladas. Pendientes integración de un proveedor de notificaciones y comprobaciones de envío, recepción y gestión de fallos. |

**Escenarios BDD de la reproducción local**

`vantagePMO-platform.Tests/Features/mobile-portfolio.feature` y `Features/Steps/MobilePortfolioSteps.cs` se prepararon en la rama local `test/tb2-integrante-2-local`, con xUnit, Reqnroll y EF Core InMemory. El primer escenario ejecuta el controlador y los repositorios de capacidad. El segundo pasa por `ProjectQueryService` y `ProjectRepository`. La cobertura alcanza la lectura de capacidad y el filtro de la consulta. El escenario de filtro usa un identificador de prueba y queda pendiente la aceptación con permisos de usuario.

```gherkin
@US08 @US14
Feature: Read portfolio information for the mobile application

  @US08
  Scenario: Return a recorded capacity over-allocation
    Given the resource dashboard stores a 120 percent allocation for one resource
    When the capacity dashboard is queried
    Then it returns the recorded allocation and one overloaded resource

  @US14
  Scenario: Filter projects by the requested user
    Given projects are stored for two different users
    When the project query requests user 101
    Then only the two projects for user 101 are returned, newest first
```

![Resultados de xUnit y Reqnroll en la reproducción local](assets/images/chapter-4/sprint-3/pruebas-backend-local.png)

*Figura. Captura del extracto de la ejecución local con las cuatro pruebas existentes y los dos escenarios BDD adicionales.*

**Commits de pruebas preexistentes en los repositorios de producto**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Front-End](https://github.com/MDEPS-Team/MDEPS-Front-End) | `feat/backend` | [`8da28f1`](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/8da28f14aebf55aceb65a14a23d2c2f2d2b82bd8) | feat(network): sync collaboration-tasks, risks, user-settings and live analytics | — | 2026-11-29 20:17 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`871f76a`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/871f76a802b675d9862533b01c55d3c45fecd2d9) | feat(iam): connect sign-in and sign-up with Railway API and persist session | — | 2026-11-29 14:07 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`92cfe64`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/92cfe64c80abe364729a1b65d3e12788d80821e7) | feat(mobile): add sqflite persistence, camera, biometrics, fl_chart and pdf export | — | 2026-11-29 16:12 |
| [MDEPS-flutter](https://github.com/MDEPS-Team/MDEPS-flutter) | `develop` | [`fdee25f`](https://github.com/MDEPS-Team/MDEPS-flutter/commit/fdee25f087f22afe9b1b9d5a48ae26f084ba9fe1) | feat(gro): integrate Nager.Date public holidays API with local cache | — | 2026-11-29 16:38 |

El backend reutiliza la suite Analytics de 4.2.1.5. Los dos escenarios BDD y la prueba Flutter de reapertura se conservan como cambios locales para revisión.

<a id="4236-execution-evidence-for-sprint-review"></a>
#### 4.2.3.6. Execution Evidence for Sprint Review

<a id="4-2-3-6-execution-evidence-for-sprint-review"></a>

Los recorridos de validación final conectan las funcionalidades del sprint con sus
condiciones de aceptación. La tabla describe los mecanismos presentes en el código de
`main` al 30/11/2026; la ejecución en dispositivo físico se evidencia por separado.

| **Recorrido** | **Android** | **Flutter** |
|:--------------|:------------|:------------|
| Consulta móvil y sincronización (US14) | OfflineFirstProjectRepository combina Retrofit y Room. | Cliente HTTP hacia Railway y repositorios SQLite. |
| Captura de evidencia (US10) | CameraX; la URI de la foto queda registrada en la tarea. | `image_picker` con la cámara del dispositivo. |
| Acceso biométrico | BiometricPrompt con credenciales cifradas mediante Android Keystore. | `local_auth`. |
| Servicio externo | Feriados del Perú (Nager.Date) en nueva iniciativa y nuevo hito. | Feriados del Perú (Nager.Date) en iniciativas y roadmap. |
| Términos y Condiciones | Registro y Perfil. | Registro y Perfil. |
| Bloqueos y observaciones (US06) | Task incorpora estado y descripción; no registra un historial de bloqueos y comentarios. | La API de tareas expone un contador de comentarios; el contenido requiere un recorrido de aceptación. |
| Recursos y capacidad (US08) | El recorrido debe relacionar la asignación con la capacidad disponible. | El backend expone la consulta de capacidad, distinta de registrar una asignación. |
| Roles y permisos (US15) | Selección de rol en el registro. | Selección de rol en el registro. |

La foto de evidencia permanece en el dispositivo y no se carga al servidor. La
autorización por rol requiere verificación en el backend: algunos controladores
declaran `AllowAnonymous`.


#### Flutter – Evidencias de ejecución de la aplicación

A continuación, se presentan las evidencias visuales de la ejecución de Vantage PMO en la plataforma Flutter para Android. Estas capturas permiten identificar las principales interfaces de la aplicación y los componentes disponibles para la gestión y seguimiento del portafolio de proyectos.

##### 1. Dashboard principal

![Dashboard principal de Vantage PMO en Flutter](assets/01-dashboard-flutter.png)

El dashboard principal presenta una visión general del portafolio, mostrando indicadores de desempeño, proyectos activos, hitos alcanzados, salud global y capacidad del equipo. Asimismo, permite identificar iniciativas prioritarias y alertas que requieren atención.

##### 2. Gestión de proyectos

![Gestión de proyectos en Flutter](assets/02-projects-flutter.png)

Esta interfaz permite visualizar las iniciativas registradas, consultar sus estados, porcentajes de avance y tareas completadas. También incorpora herramientas de búsqueda y filtros para facilitar la localización y el seguimiento de los proyectos.

##### 3. Módulo de analítica

![Módulo de analítica en Flutter](assets/03-analytics-flutter.png)

El módulo de analítica presenta indicadores relacionados con la salud del portafolio, la distribución de riesgos y la carga por dominio técnico. Esta información facilita la identificación de áreas críticas y el seguimiento del desempeño general.

##### 4. Módulo de gobernanza

![Módulo de gobernanza en Flutter](assets/04-governance-flutter.png)

Esta sección presenta los protocolos y políticas de gobernanza, así como las iniciativas que requieren intervención. También muestra indicadores de asignación, consumo presupuestario y cumplimiento, junto con opciones para consultar matrices de riesgos y líneas de tiempo.

##### 5. Gestión de perfil y cuenta

![Gestión de perfil y cuenta en Flutter](assets/05-profile-flutter.png)

La pantalla de perfil presenta la información del usuario, su cargo y los indicadores asociados a su cuenta. Además, muestra opciones relacionadas con la seguridad, el correo corporativo, la autenticación empresarial y la actualización de credenciales.


<a id="4237-services-documentation-evidence-for-sprint-review"></a>
#### 4.2.3.7. Services Documentation Evidence for Sprint Review

<a id="4-2-3-7-services-documentation-evidence-for-sprint-review"></a>

La documentación pública de Vantage PMO API v1 respondió con HTTP 200 el 29/11/2026, hora de Lima. OpenAPI 3.0.4 define 53 rutas y 79 operaciones. El registro de Railway de 4.2.3.8 vincula el despliegue exitoso con [f96a586](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/f96a58613b3392d104b57a6a99e9ba7eb16107a1).

[Swagger UI](https://mdeps-back-end-production-1d49.up.railway.app/swagger/index.html) · [OpenAPI JSON](https://mdeps-back-end-production-1d49.up.railway.app/swagger/v1/swagger.json) · [Repositorio de Web Services](https://github.com/MDEPS-Team/MDEPS-Back-End)

| Historia / alcance | Método y ruta | Parámetros o cuerpo | Respuestas declaradas |
|:-------------------|:--------------|:--------------------|:----------------------|
| US08 · Tablero de capacidad | `GET /api/v1/resource-planning` | Sin parámetros | 200, colección de tableros con KPIs, asignaciones y brechas registradas. |
| US14 · Listar proyectos | `GET /api/v1/projects?userId=101` | `userId` entero opcional | 200, colección de proyectos. El filtro selecciona por ID de usuario. |
| US14 · Detalle de proyecto | `GET /api/v1/projects/{id}` | `id` entero de ruta | 200, proyecto. 404 si falta. |
| US06 · Consultar tareas | `GET /api/v1/collaboration-tasks`, `GET /api/v1/collaboration-tasks/{id}` | `project` y `boardId` opcionales en la lista, `id` de ruta en el detalle | 200, lista o detalle. 404 en el detalle si falta la tarea. |
| US06 · Crear o actualizar tarea | `POST /api/v1/collaboration-tasks`, `PUT /api/v1/collaboration-tasks/{id}` | `CreateCollaborationTaskResource` o `UpdateCollaborationTaskResource`. PUT requiere `id`. | 201 o 200 con la tarea. 400 por datos inválidos y 404 en PUT si falta la tarea. `Comments` es un contador. |
| US18 · Iniciar sesión | `POST /api/v1/authentication/sign-in` | Cuerpo `SignInResource` | 200 con usuario autenticado. 400 por credenciales inválidas. |
| US19 · Crear cuenta | `POST /api/v1/authentication/sign-up` | Cuerpo `SignUpResource` | 200 con cuenta creada. 400 por datos inválidos y 409 por conflicto. |
| US20 · Consultar o editar perfil | `GET /api/v1/profiles/user/{userId}`, `PATCH /api/v1/profiles/{id}` | `userId` o `id` de ruta. `UpdateProfileResource` en PATCH. | 200 con perfil, 404 si falta. PATCH también declara 400 y 409. |
| Preferencias por usuario | `GET /api/v1/user-settings`, `PUT /api/v1/user-settings` | `userId` de consulta en GET. PUT con `UpdateUserSettingsResource`. | 200 con preferencias y 400 en PUT por datos inválidos. |
| Salud de API y base de datos | `GET /api/v1/health` | Sin parámetros | 200 si declara conexión, 503 si la comprobación falla. |

Para la interacción se abrió Swagger, se expandió `GET /api/v1/health` y se seleccionaron **Try it out** y **Execute**. El servidor devolvió HTTP 200 con `status: healthy`, `database: connected` y timestamp UTC. Los códigos de las demás filas describen contratos. Los criterios de permisos, historial de comentarios y envío de notificaciones requieren verificaciones específicas.

![Swagger UI consultado el 29/11/2026](assets/images/chapter-4/sprint-3/swagger-verificacion.png)

*Figura. Interfaz Swagger de Vantage PMO API v1 consultada el 29/11/2026, hora de Lima.*

![Respuesta de la ruta de salud ejecutada en Swagger](assets/images/chapter-4/sprint-3/swagger-health.png)

*Figura. La ruta de salud informó conexión a la base de datos el 30/11/2026 a las 02:32:45 UTC.*

**Commits de documentación y contratos**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date, Lima) |
|:-----------|:-------|:----------|:---------------|:--------------------|:--------------------------|
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`a2399a0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/a2399a05b5972b6b7a478c4e2b72b6cbc2baabe3) | feat(health): add database-aware health check endpoint | — | 2026-11-29 19:07 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`19d2e75`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/19d2e75a2dcfd432a51e72abe34470ce1c64f3ee) | feat(swagger): add JWT Bearer security definition to OpenAPI | — | 2026-11-29 19:10 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`5b6e7ce`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/5b6e7ce79860d81a49f6945341642e1cca187cc7) | feat(profiles): add userId lookup endpoint and clean date validation | — | 2026-11-29 19:14 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`0fa8863`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/0fa88631876f9ba181f6951a109ceeb16dde5be9) | feat(settings): persist user preferences per userId in MySQL | — | 2026-11-29 19:22 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`3cb7bd5`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/3cb7bd56419df2ca2a712323f7fff432e9937879) | feat(projects): support userId filter, descending order and DELETE endpoint | — | 2026-11-29 19:26 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`2fc8359`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/2fc8359e400d0aabe81eaae5d07d0042383db04d) | feat(tasks): add mobile-friendly collaboration-tasks endpoints and safe defaults | — | 2026-11-29 19:32 |
| [MDEPS-Back-End](https://github.com/MDEPS-Team/MDEPS-Back-End) | `feat/mobile-api-enhancements` | [`ef3c1c0`](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/ef3c1c06962c3734ad60af45c9a2d1de47b0b152) | feat(api): add single-item GET by id endpoints for tasks and risks | — | 2026-11-29 19:47 |

<a id="4238-software-deployment-evidence-for-sprint-review"></a>
#### 4.2.3.8. Software Deployment Evidence for Sprint Review

<a id="4-2-3-8-software-deployment-evidence-for-sprint-review"></a>

Se comprobaron las publicaciones de la landing y el backend mediante registros de despliegue y consultas de solo lectura el 29/11/2026, hora de Lima.

| Componente | Configuración y publicación | Evidencia y estado |
|:-----------|:----------------------------|:-------------------|
| Landing Page | GitHub Pages publica desde la raíz de `main`. Versión [076a9d6](https://github.com/MDEPS-Team/MDEPS-Landing-page/commit/076a9d6) con el video About the Product. | [Despliegue 8173272097](https://api.github.com/repos/MDEPS-Team/MDEPS-Landing-page/deployments/8173272097/statuses) registrado el 30/11/2026. [Landing pública](https://mdeps-team.github.io/MDEPS-Landing-page/). |
| Backend | ASP.NET Core y [Dockerfile](https://github.com/MDEPS-Team/MDEPS-Back-End/blob/f96a58613b3392d104b57a6a99e9ba7eb16107a1/vantagePMO-platform/Dockerfile) para .NET 10. Railway registró la publicación de [f96a586](https://github.com/MDEPS-Team/MDEPS-Back-End/commit/f96a58613b3392d104b57a6a99e9ba7eb16107a1). | [Despliegue 8154167421](https://api.github.com/repos/MDEPS-Team/MDEPS-Back-End/deployments/8154167421/statuses) exitoso el 30/11/2026 a las 00:50:57 UTC. Swagger y salud con HTTP 200 (4.2.3.7). **VERIFICADO** para despliegue y disponibilidad. |
| Base de datos | MySQL según la configuración del backend. | La ruta de salud informó `database: connected` (4.2.3.7). **VERIFICADO** para conectividad. Persistencia de flujos de negocio pendiente de aceptación. |
| Android | `main` en [1e93c6c](https://github.com/MDEPS-Team/MDEPS-Front-End/commit/1e93c6c). APK de depuración generado por GitHub Actions. | [Compilación exitosa](https://github.com/MDEPS-Team/MDEPS-Front-End/actions/runs/46482687925). **COMPILADO**. Pendientes la distribución con Firebase App Distribution y la instalación en dispositivo físico. |
| Flutter | `main` en [a0cf82c](https://github.com/MDEPS-Team/MDEPS-flutter/commit/a0cf82c). APK de publicación (firmado con la clave de depuración) generado por GitHub Actions. | [Compilación y pruebas exitosas](https://github.com/MDEPS-Team/MDEPS-flutter/actions/runs/46482695135). **COMPILADO**. Pendientes la distribución con Firebase App Distribution y la instalación en dispositivo físico. |

![Landing pública consultada el 29/11/2026](assets/images/chapter-4/sprint-3/landing-verificacion.png)

*Figura. Verificación del renderizado de la landing en GitHub Pages el 29/11/2026. La escena principal muestra un portafolio de ejemplo.*

<a id="4239-team-collaboration-insights-during-sprint"></a>
#### 4.2.3.9. Team Collaboration Insights during Sprint

La ejecución del Sprint 3 estuvo orientada a dar continuidad al desarrollo e integración de los componentes de MDEPS, mediante la coordinación de las actividades técnicas del equipo, la gestión de versiones y el seguimiento de las contribuciones registradas en los repositorios del proyecto.

El trabajo colaborativo del equipo se apoyó en los siguientes aspectos:

- **Integración de componentes:** Se coordinaron las actividades de desarrollo e integración de los componentes del sistema para mantener la continuidad del trabajo técnico.
- **Desarrollo colaborativo:** Los integrantes contribuyeron en las actividades asignadas de acuerdo con la planificación de la iteración y las necesidades identificadas en el proyecto.
- **Gestión de versiones:** Se utilizaron repositorios GitHub para registrar los cambios realizados y mantener un historial de las contribuciones técnicas.
- **Integración de cambios:** Los procesos de integración y los Pull Requests permitieron organizar y consolidar los cambios registrados en los repositorios.
- **Documentación técnica:** Se mantuvo el registro documental relacionado con las actividades de desarrollo y los avances de la iteración.
- **Seguimiento de contribuciones:** Los registros de GitHub permitieron identificar la actividad desarrollada por los integrantes y disponer de información para el seguimiento de la colaboración durante el Sprint 3.

### Analíticos de GitHub — Sprint 3

Los analíticos de GitHub constituyen un respaldo complementario para el seguimiento de la actividad técnica del Sprint 3, permitiendo visualizar los commits registrados, la participación de los integrantes, las contribuciones individuales y los procesos de integración realizados en los repositorios del proyecto.

Estas métricas permiten complementar la documentación de las actividades planificadas y contrastar los registros de contribución con el trabajo documentado durante la iteración.

<a id="4-2-3-9-team-collaboration-insights-during-sprint"></a>

La comparación toma como referencia el último commit de `main` de la entrega AV2 y
cuenta los commits incorporados hasta el 30/11/2026 (incluye los de integración).

| **Repository** | **Referencia de comparación** | **Commits posteriores en main identificados** |
|:---------------|:-----------------------------|:--------------------------------------------:|
| MDEPS-Back-End | ee8bf96 | 15 |
| MDEPS-Front-End | 6bcaad1 | 12 |
| MDEPS-flutter | c26c691 | 13 |
| MDEPS-Landing-page | 9c3c684 | 6 |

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

Una interfaz de diseño o una simulación se identificará como tal. El alcance de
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

El registro de validación de Vantage PMO está pendiente de evidencia audiovisual de las sesiones. El protocolo de 4.3.1 contempla interacción con la landing y las aplicaciones para líderes y jefes de gestión de proyectos y para profesionales que representan a empresas medianas y grandes con múltiples portafolios. Las entrevistas de 2.2 corresponden a la investigación de necesidades.

Para cada segmento, el enunciado solicita de tres a cinco entrevistas. Cada ficha incluirá nombre y apellidos, edad, distrito, segmento, fecha, versión, dispositivo, captura del video, enlace en el OneDrive del docente, inicio y duración. El resumen describirá las acciones, dificultades y apreciaciones de cada participante con referencias a los momentos correspondientes de la grabación autorizada.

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
