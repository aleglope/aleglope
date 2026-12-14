# Alejandro González López

**Desarrollador full-stack · TypeScript, PostgreSQL, IA aplicada y sistemas en tiempo real**

Galicia, España · Disponible para trabajo remoto en Europa y proyectos freelance

[English](README.md) · [Portfolio](https://www.aglwences.dev/) · [LinkedIn](https://www.linkedin.com/in/alejandrogonzlopez/) · [Correo](mailto:agonzlopez.11@gmail.com) · [Servicios](https://alewences.es/)

Desarrollo software para quienes llevan el día a día de un negocio. Hablo con el equipo, diseño el recorrido del cliente y programo desde la interfaz en React hasta la API y la base de datos. Me interesa especialmente qué ocurre cuando dos personas quieren la última cita, se reintenta un pago o un asistente de IA interpreta mal una petición.

## Proyecto destacado · Velvet

**[Dos estudios de tatuajes y una agenda compartida](case-studies/velvet.es.md)** · Next.js, TypeScript, Drizzle y PostgreSQL

En Velvet, un diseño personalizado empieza con una conversación y un presupuesto. En El Camino, un grupo de peregrinos puede elegir varios diseños para una misma visita. Desarrollé las dos webs y un panel común para que recepción gestione ambos recorridos.

El reto fue mantener unido al grupo. Al confirmar, la base de datos vuelve a comprobar la disponibilidad. Si alguien ha ocupado el último hueco, se revierte la reserva completa. Si la reserva se guardó y el navegador perdió la respuesta, el cliente puede recuperar las citas originales.

[Decisiones técnicas](case-studies/velvet.es.md) · [Velvet Tattoo Studio](https://velvetatto.com/) · [El Camino Tattoo](https://elcaminotattoo.es/) · [Velvet Academy](https://velvettattooacademy.es/)

## IA en mis productos

| Proyecto | Qué desarrollé | Cómo se comprueba el resultado |
| --- | --- | --- |
| [Asistente de los estudios](case-studies/velvet.es.md#asistente) · en desarrollo | Respuestas estructuradas con AI SDK y Zod | El sistema contrasta precios y horas con las reglas del estudio y deriva los presupuestos personalizados al equipo. |
| [Agenda de peluquería](case-studies/scheduling.es.md) · piloto local | Un asistente que convierte una petición transcrita en un borrador de cita | Se contrastan el servicio y la hora con la petición y se comprueban los recursos de cada fase. |
| [Rastro](case-studies/rastro.es.md) · prototipo local | Extracción de ofertas con un proceso en Node.js y registro de fuentes en SQLite | Compara pedidos completos y se detiene si una llamada de pago pudo ejecutarse sin dejar respuesta registrada. |
| [AudioNow](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/audionow.es.md) · sesiones en directo | Traducción de audio con NestJS, LiveKit, WebRTC y Palabra | Se mantiene un cliente de traducción por sala e idioma y se intenta reconectar si el audio se interrumpe. |

## Código que puedes consultar

- **[La Parrilla de Champi](https://laparrilladechampi.es/)** · Web bilingüe de un restaurante. Puedes ver las [pruebas de reservas](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/__tests__/actions/reservas.test.ts), la [colocación de modelos 3D](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/lib/experience3d/meat-scan-placement.ts) y [cómo se mantiene el visor si falla la realidad aumentada](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/__tests__/experience3d/meat-scan-dialog.test.tsx).
- **[Rural Hacker Museum](https://rural-hacker-museum.vercel.app/)** · Galería en React Three Fiber con escaneos LiDAR y personajes generados con IA. Consulta el [registro de modelos](https://github.com/aleglope/RuralHackerMuseum/blob/master/src/core/models/ModelRegistry.ts) y el [encuadre de cámara en pantallas pequeñas](https://github.com/aleglope/RuralHackerMuseum/blob/master/src/components/museum/CameraManager.tsx).

## Backend e integraciones

Para congresos desarrollé [inscripciones y pagos](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/online-registration.es.md). Conservé la identidad del intento de pago entre reintentos de Redsys y preparé una cola de escritura para FileMaker. En [PrintFlow](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/printflow.es.md) conecté un quiosco web con un cliente de impresión en Electron que permite trabajar sin conexión con las acreditaciones preparadas previamente.

En [ocho casos profesionales](https://github.com/aleglope/production-systems-case-studies/blob/main/README.es.md) explico mi contribución y hasta dónde llegó cada sistema, incluidos los prototipos y la mentoría técnica. Conservo en privado el código de los clientes que lo requieren.

## Cómo uso la IA para programar

Uso Codex y Claude Code para estudiar el código, comparar soluciones y abordar cambios pequeños en paralelo. Doy a cada agente el código relevante, las restricciones y los criterios de aceptación. Reviso los cambios y pruebo los casos de error. En AudioNow separé la revisión de sesiones que quedaban abiertas de la revisión de migraciones de base de datos.

En una prueba de regresión de Velvet consulto las citas **sin filtrar por estudio** para verificar que PostgreSQL sigue aislando los datos de cada local.

[Método de trabajo](https://github.com/aleglope/production-systems-case-studies/blob/main/METHODOLOGY.es.md) · [Pruebas y validación](https://github.com/aleglope/production-systems-case-studies/blob/main/TESTING.es.md)

<details>
<summary>Más proyectos y experimentos</summary>

- [combivideo](case-studies/combivideo.es.md) · Un mismo manifiesto y una misma semilla reproducen el montaje elegido en el reproductor y la exportación.
- [Beirocor](https://beirocor.es/) · Web bilingüe de una empresa de reformas, con galerías de trabajos y SEO local.
- [Groove In Club](https://github.com/aleglope/grooveInclub) · Web en Next.js para eventos musicales en Galicia.
- [VirusInvaders](https://github.com/aleglope/VirusInvaders) · Unity, C#, ScriptableObjects y shaders en HLSL.
- **Facturación** · Suscripciones y conciliación de pagos en desarrollo con un adaptador para Mollie y recuperación tras perder la respuesta del proveedor.
- **Music IA y Wentwit** · Experimentos con tareas de generación reanudables y revisión humana antes de publicar en redes.

</details>

<details>
<summary>Tecnologías y herramientas por área</summary>

Mi stack habitual es TypeScript, React, Next.js, Node.js y PostgreSQL. También he utilizado estas herramientas en proyectos, prototipos y formación.

Empecé escribiendo scripts en Python y más adelante me formé en AWS DevOps en el CNTG de Galicia.

**Lenguajes**

<img src="https://skillicons.dev/icons?i=ts,js,python,java,cs,cpp" height="48" alt="TypeScript, JavaScript, Python, Java, C sharp and C plus plus" />

**Frontend y 3D**

<img src="https://skillicons.dev/icons?i=react,nextjs,angular,threejs,tailwind,html,css" height="48" alt="React, Next.js, Angular, Three.js, Tailwind, HTML and CSS" />

**Backend y datos**

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,postgres,supabase,prisma,redis,mysql,graphql" height="48" alt="Node.js, NestJS, PostgreSQL, Supabase, Prisma, Redis, MySQL and GraphQL" />

**Infraestructura y pruebas**

<img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,terraform,vercel,githubactions,git,jest,vitest,electron" height="48" alt="AWS, Docker, Kubernetes, Terraform, Vercel, GitHub Actions, Git, Jest, Vitest and Electron" />

**Videojuegos y diseño**

<img src="https://skillicons.dev/icons?i=unity,unreal,blender,figma" height="48" alt="Unity, Unreal Engine, Blender and Figma" />

</details>

<img src="https://raw.githubusercontent.com/aleglope/aleglope/output/snake.svg" alt="Animated GitHub contribution snake" />
