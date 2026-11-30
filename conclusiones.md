<div style="page-break-before: always;"></div>

<div style="text-align: left; max-width: 900px; margin: 0 auto;">

<a id="conclusiones"></a>
# Conclusiones

- El desarrollo de Vantage PMO concretó una propuesta de gestión de portafolios que reúne proyectos, tareas, riesgos e indicadores en una estructura común. Los artefactos de análisis y diseño vinculan estas capacidades con las necesidades de los segmentos objetivo; su impacto en la reducción de la fragmentación de información debe evaluarse mediante el uso de la solución por dichos usuarios.

- El diseño por dominios permitió organizar las aplicaciones Android y Flutter en los bounded contexts `iam`, `pto`, `gro`, `ass` y `pm`, en correspondencia con el modelo del Capítulo II. Esta organización ofrece una base para separar responsabilidades y mantener la trazabilidad entre las capacidades del negocio, las interfaces y los componentes de software.

- Android y Flutter se conectan con el backend desplegado en Railway, conservan datos en el dispositivo (Room y SQLite), usan la cámara y la biometría, consultan el servicio externo de feriados Nager.Date y muestran los Términos y Condiciones. La similitud de las interfaces permite comparar los recorridos, pero la sincronización y la persistencia deben comprobarse por separado en dispositivo físico.

- El Product Backlog actualizado organiza 30 historias en tres sprints, con 119 Story Points planificados. La documentación de tareas, commits, pruebas y despliegues permite relacionar el trabajo con las entregas TB1, AV2 y TB2. Estas estimaciones expresan el alcance previsto y no equivalen a una velocidad alcanzada ni a la aceptación de todas las historias.

- La revisión del alcance final permitió precisar las condiciones de aceptación de la sincronización móvil, la captura de evidencias, la gestión de capacidad y el control de acceso. El protocolo de entrevistas de la sección 4.3 establece cómo evaluar los recorridos con usuarios; las conclusiones sobre usabilidad y satisfacción requieren los resultados de esas sesiones.

<a id="recomendaciones"></a>

# Recomendaciones

- Mantener contratos de comunicación definidos entre el backend y las aplicaciones, con modelos de datos, validaciones y respuestas de error consistentes. Contrastar la documentación OpenAPI con los servicios consumidos permite detectar diferencias antes de incorporar nuevas funcionalidades.

- Verificar en ambas aplicaciones la conservación de datos entre sesiones, la recuperación ante fallos de conexión y la consistencia de la información entre dispositivos, e incorporar reintentos para las operaciones que no lleguen a la API.

- Validar las operaciones protegidas con distintos roles y sesiones válidas e inválidas. La autorización debe comprobarse en el backend, además de reflejarse en la interfaz, para que las restricciones se mantengan al invocar directamente los endpoints.

- Comprobar la captura de imágenes desde el dispositivo y definir su conservación y asociación con las tareas. Diferenciar las referencias locales de los archivos almacenados en el servidor permite evaluar si las evidencias siguen disponibles después de cerrar la aplicación o acceder desde otro equipo.

- Aplicar el protocolo de entrevistas y la evaluación heurística para priorizar mejoras a partir de problemas observados. Relacionar cada hallazgo con su evidencia, severidad y recomendación, y conservar la fecha y versión de las pruebas, videos y despliegues para distinguir los resultados de cada entrega.

<a id="video-about-the-product"></a>
# Video About-the-Product

El Video About-the-Product está dirigido a los visitantes de la Landing Page que desean conocer el modelo de negocio de Vantage PMO y las características principales de sus productos de software, y a los usuarios de las aplicaciones que gestionan sus proyectos y portafolios con la solución. La versión vigente (v3, 60 segundos) está publicada en la sección Nosotros de la Landing Page.

**URL del video (Landing Page):** [Video About-the-Product - TB2](https://mdeps-team.github.io/MDEPS-Landing-page/public/assets/video/about-the-product.mp4)

**Versión anterior (OneDrive):** [Video About-the-Product - AV2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202211881_upc_edu_pe/IQC6gXdp6H44RKGEPSkoTG5ZAaEPJfvBpJWTNjWvSKxS5aU?e=8mmth6)

<a id="video-about-the-team"></a>
# Video About-the-Team

El Video About-the-Team resume el proceso de trabajo del equipo MDEPS en el desarrollo de Vantage PMO e incluye el testimonio de cada integrante sobre las actividades realizadas y las competencias desarrolladas. Esta es la primera versión del video, elaborada para la entrega AV2.

**URL del video (OneDrive):** [Video About-the-Team - AV2](https://1drv.ms/v/c/191e2f4b07143ce2/IQDfwQzV-rMmQKk-hSvGbiupAU9wqEwuYVd7DgHNxvHs_zo?e=ToMggG)
</div>

