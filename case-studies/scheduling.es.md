# ¿Cabe otro corte de pelo?

[Perfil](../README.es.md) · [English](scheduling.md)

**Agenda de peluquería · Piloto local · TypeScript, Next.js y PostgreSQL**

Mientras actúa un tinte, la peluquera puede tener tiempo para hacer otro corte. La primera clienta puede seguir ocupando un sillón y la profesional debe volver a tiempo para el siguiente paso. Bloquear toda la cita oculta huecos útiles. Dar por libre toda la espera puede provocar solapes.

## Los cinco minutos que se le escapan a una agenda

Desarrollé una agenda para tablet y un motor que divide cada servicio en fases. Cada fase tiene una duración, unos recursos y reglas que indican cuándo puede ausentarse la profesional. Este ejemplo ficticio procede de las pruebas.

| Hora | Cita de color | Segunda persona |
| --- | --- | --- |
| 09:00–09:25 | Aplicación del tinte | Espera |
| 09:25–09:55 | El tinte actúa y el primer sillón sigue ocupado | Corte en un segundo sillón |
| 09:55–10:00 | El tinte sigue actuando | Limpieza |
| 10:00 | La peluquera vuelve con la primera clienta | Servicio terminado |

**A las 09:25 cabe. A las 09:30 ya es tarde.** Una cuadrícula de quince minutos pierde la única hora de inicio válida. Calculo posibles comienzos a partir de cuándo queda libre cada recurso y en qué momento lo necesita el nuevo servicio. Si el lavado empieza veinte minutos después del inicio, hay que descontar esos veinte minutos al calcular el hueco.

Para algunos días de prueba también hago una búsqueda más lenta que recorre cada minuto. Utiliza las mismas reglas de agenda y genera las horas candidatas por separado. Compruebo que todas las propuestas sean viables y que aparezcan el primer y el último inicio válido de cada intervalo. Así detecto huecos que se escaparían probando solo unas horas elegidas a mano.

## Qué hace el modelo de lenguaje

Una petición dictada como *«Cámbiame el corte de mañana a las diez»* puede dejar dudas sobre la cita o la hora. El modelo prepara un borrador. La aplicación comprueba que el servicio y la profesional existan, que los datos estén respaldados por la petición y que la hora tenga sentido en el calendario local. Si quedan varias interpretaciones, pide una aclaración.

El modelo carece de permisos para cambiar duraciones, suprimir controles obligatorios o sustituir a la persona seleccionada. El equipo revisa el borrador y el motor de agenda decide si la cita cabe.

## Qué comprobé

El 14 de diciembre de 2026 pasaron 74 pruebas locales seleccionadas sobre disponibilidad, interpretación, escenarios de agenda y evaluación. Incluyen jornadas partidas, recursos ocupados, horas ambiguas por el cambio horario y datos inventados por el modelo. Los ejemplos son ficticios. Quedan pendientes el ajuste con la peluquería y la aceptación en la tablet de destino.
