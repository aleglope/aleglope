# Velvet · Dos estudios de tatuajes y una agenda compartida

[Perfil](../README.es.md) · [English](velvet.md) · [Velvet Tattoo Studio](https://velvetatto.com/) · [El Camino Tattoo](https://elcaminotattoo.es/) · [Velvet Academy](https://velvettattooacademy.es/)

**Proyecto para cliente · Diseño de producto, desarrollo full-stack y despliegue · Diciembre de 2026**

Tres amigos terminan el Camino de Santiago y quieren tatuarse juntos. Cada uno elige un diseño distinto. El estudio tiene dos puestos disponibles. ¿Les da tiempo a los tres? ¿Qué ocurre si otra persona reserva uno de los huecos mientras el grupo decide?

Esa pregunta marcó el desarrollo de El Camino. El mismo equipo gestiona Velvet, donde un trabajo personalizado suele requerir una valoración y un presupuesto antes de poder ofrecer una cita.

## Qué desarrollé

Trabajé con el propietario y el equipo de recepción para trasladar su forma de atender consultas, presupuestar y organizar citas a dos webs y un panel compartido. Diseñé los recorridos, preparé prototipos de galerías y formularios y programé las interfaces, las operaciones de servidor y las reglas de la base de datos. El equipo aportó el contenido y los criterios del estudio.

| Recorrido | Decisión de producto |
| --- | --- |
| [Velvet](https://velvetatto.com/) · Trabajos personalizados | Distinguir solicitud, presupuesto, aceptación y cita confirmada para que recepción sepa qué ha aceptado el cliente. |
| [El Camino](https://elcaminotattoo.es/) · Visitas individuales y en grupo | Recoger la elección de cada persona, planificar juntas las piezas que lo permiten y trasladar las excepciones al equipo. |
| [Academia](https://velvettattooacademy.es/) · Formación | Permitir que el visitante consulte el programa y envíe una solicitud desde una web independiente. |

![Esquemas de la galería, las elecciones por persona y la cola de trabajo de recepción](assets/velvet-wireframes.es.svg)

Redibujé estos esquemas para explicar el diseño. En las webs prioricé la exploración de obras, el detalle en pantallas táctiles y el paso de una pieza a una solicitud. En el panel, recepción necesita saber qué requiere atención y cuál es el siguiente paso.

## Qué pasa cuando dos reservas compiten por un hueco

Modelé la duración de cada pieza, la disponibilidad de los artistas y los puestos físicos. Si hay dos puestos, la tercera persona puede empezar cuando queda libre el primero, aunque la segunda siga tatuándose. El grupo revisa el horario antes de confirmar.

La disponibilidad que muestra el navegador puede quedar desactualizada. Al confirmar, el servidor valida las elecciones y PostgreSQL bloquea los recursos durante la transacción, recalcula el itinerario y lo compara con el que vio el grupo.

| Incidencia | Comportamiento que probé |
| --- | --- |
| Otra reserva ocupa un hueco necesario | Se revierte la operación completa y se ofrece otra hora. El grupo evita quedarse con una reserva parcial. |
| El navegador pierde la respuesta después de guardar | Se recupera el resultado original. Repetir la misma petición conserva las citas y sus horas. |
| El equipo cambia la disponibilidad | El sistema comprueba los compromisos existentes y rechaza una revisión desactualizada del horario. |

## Cómo separé los datos de los estudios

Utilicé **Next.js, React y TypeScript** en un monorepo con pnpm y Turborepo. Las dos webs de los estudios y el panel comparten reglas de negocio y una capa de acceso a datos exclusiva del servidor con **Drizzle y PostgreSQL**. La academia tiene su propio despliegue y recorrido de consultas.

El servidor comprueba los permisos del personal. Las políticas de seguridad por fila de PostgreSQL limitan el acceso por estudio y las claves foráneas compuestas impiden asociar registros de locales distintos. Una prueba consulta las citas sin filtrar por estudio, con el rol de la aplicación. Solo debe ver las citas propias y, fuera de la transacción que identifica al estudio, ninguna.

También llevé al panel la información de procedencia permitida de las solicitudes web. Si se descarta esa información, el cliente debe poder enviar su solicitud igualmente.

## De la idea del recuerdo a la entrega del PDF

Propuse entregar a los peregrinos un pergamino personalizado después de la visita. Cada participante puede recibir el suyo. El recuerdo utiliza una selección de datos independiente de los documentos privados de consentimiento.

Distinguí **envío aceptado por el proveedor** y **entrega confirmada**. Una tarea en segundo plano prepara el archivo en almacenamiento privado y envía un enlace temporal. Los avisos firmados del proveedor actualizan el panel cuando se entrega el correo o se produce un rebote. El sistema reconoce avisos duplicados. Si el aviso llega antes de guardar la referencia del envío, pide al proveedor que lo reintente.

Antes de abrir la cola general, hice una prueba controlada con una única cita y comprobé el buzón, el PDF y el estado en el panel. El aviso de entrega por sí solo no permite saber si el destinatario leyó el documento.

## Asistente

**En desarrollo.** Implementé una capa conversacional con AI SDK y Zod. El modelo propone una respuesta estructurada con intención, idioma, referencias, datos de la cita y texto para el cliente. El código contrasta precios y horas con las reglas del estudio y el mensaje recibido.

Por ejemplo, una respuesta puede cumplir el esquema e incluir un precio sin respaldo. En ese caso la aplicación descarta el texto y utiliza una respuesta aprobada o deriva la conversación a una persona. El equipo valora los tatuajes personalizados. Pruebo estas decisiones sin conexión con respuestas simuladas y evalúo el modelo real por separado.

## Verificación

El 14 de diciembre de 2026 pasaron 92 pruebas locales seleccionadas de base de datos e integración en siete archivos. Cubren reservas de grupo, aislamiento, agenda, procedencia y avisos de entrega. En otra ejecución pasaron 289 pruebas del núcleo del asistente, incluidos escenarios deterministas y respuestas simuladas.

Las tres webs públicas estaban accesibles. Hay registros del despliegue del panel y de la puesta en marcha de la entrega de pergaminos. Las pruebas cubren comportamientos concretos. Quedan fuera la precisión del modelo en conversaciones reales, los resultados comerciales y la aceptación de todos los recorridos. El código de la aplicación y los datos de clientes permanecen privados.
