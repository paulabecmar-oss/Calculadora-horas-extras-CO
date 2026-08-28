# Contexto del proyecto

Herramienta web que clasifica turnos de trabajo en horas ordinarias, nocturnas, dominicales, festivas y extras según la legislación laboral colombiana. Cuenta horas, no calcula dinero.

La usa personal de nómina, no desarrolladores. Escribe siempre en español, en la interfaz y en los mensajes de commit.

## Restricciones

- **Todo vive en `index.html`.** HTML, CSS y JavaScript en un solo archivo. No agregues frameworks, dependencias, build, npm ni archivos adicionales de código.
- **JavaScript sin transpilar**, en el estilo del archivo (funciones, `var`, sin módulos). Debe funcionar abriendo el archivo con doble clic, sin servidor.
- **Sin llamadas de red.** Nada de fuentes externas, CDNs ni analítica: todo el cálculo ocurre en el navegador y ningún dato del usuario sale del equipo.
- **Se publica en GitHub Pages**, así que `index.html` tiene que quedar siempre en la raíz.
- Debe seguir funcionando bien en celular.

## Reglas de negocio que no se deben romper

- Franja diurna de 6:00 a.m. a 7:00 p.m. y nocturna de 7:00 p.m. a 6:00 a.m. (Ley 2466 de 2025). El selector de Ajustes permite volver a las 9:00 p.m. para liquidar periodos anteriores.
- Es hora extra la que excede la jornada del turno; es dominical o festiva la trabajada en día de descanso obligatorio. Las tres condiciones se combinan y dan las ocho categorías.
- En turnos que cruzan la medianoche, cada minuto se clasifica con el día calendario que le corresponde. Esto es esencial: un turno que empieza domingo deja de ser dominical a las 12:00 a.m.
- Topes de aviso: 2 horas extras al día y 12 a la semana (CST, art. 167-A).
- Las horas se asignan a la semana en que inicia el turno.
- Modo "Solo horas extras": el registro completo cuenta como suplementario, sin descontar jornada ordinaria.

## Dónde está cada cosa en index.html

- `var FESTIVOS` — lista de festivos, al inicio del `<script>`. Se actualiza cada año.
- `var CATS` — las ocho categorías y su etiqueta visible.
- `liquidar()` — el motor: recorre el turno minuto a minuto y clasifica cada uno.
- `importar()` — lector de archivos. No exige orden de columnas: reconoce cada campo por su forma (fecha, hora, duración `HH:MM:SS` que se descarta, número suelto como descanso, y lo demás como nombre).
- `:root` en el CSS — colores. `--acento` marca las horas extras.

## Al hacer cambios

- Prueba mentalmente con estos casos antes de dar por buena una modificación al motor: turno diurno de 9 h con descanso, turno que cruza la medianoche desde un domingo, turno nocturno completo, y un festivo trasladado a lunes.
- Si tocas `importar()`, verifica contra `ejemplo.csv`, que viene en formato `fecha;nombre;entrada;salida;duración` con fecha en mes/día/año.
- Prefiere quitar antes que agregar. La interfaz ya se rediseñó una vez por ser demasiado densa de leer.
