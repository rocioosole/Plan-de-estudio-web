# Plan de Estudios Interactivo & Agenda Académica

Aplicación web estática diseñada para gestionar el avance de cualquier carrera universitaria, personalizar colores y materias en vivo, exportar a Excel (`.xlsx`) y probar un simulador interactivo del bot de Slack de entregas académicas.

## Funcionalidades

- **Plan de Estudios personalizable**:
  - Edición en línea de carrera, universidad, título intermedio, nombres de materias, cuatrimestres y notas.
  - Selector de color principal y colores por estado (`Aprobado`, `Cursando`, `A examen`, `Por cursar`) con contraste automático.
  - Gráfico circular dinámico con **Chart.js** y barra de progreso hacia el título intermedio.
  - Exportación real a **Excel (`.xlsx`)** con **ExcelJS**, incluyendo listas desplegables, fórmulas `COUNTIF` y los colores elegidos.
- **Agenda de Entregas (Simulador Slack Bot)**:
  - Simulador interactivo de los comandos `/recordatorio <materia> <YYYY-MM-DD> <descripción>` y `/entregas`.
  - Validación de formato y alertas visuales para entregas del día siguiente (inspirado en el bot real en Python: [Slack-agenda-bot](https://github.com/rocioosole/Slack-agenda-bot)).

## Tecnologías

- HTML5, JavaScript (ES6+), LocalStorage
- Tailwind CSS
- Chart.js & ExcelJS

