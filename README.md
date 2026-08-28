# Horas por tipo

Clasifica turnos de trabajo en horas ordinarias, nocturnas, dominicales, festivas y extras según la legislación laboral colombiana, a partir de la hora de entrada y de salida de cada persona.

Cuenta horas, no dinero. Si necesita liquidar valores, use estas cantidades como insumo para su software de nómina.

**[Ver la herramienta](https://USUARIO.github.io/REPOSITORIO/)** ← reemplace por su URL después de publicar

## Qué hace

- Parte cada turno minuto a minuto y clasifica cada tramo en una de ocho categorías.
- Maneja turnos que cruzan la medianoche: las horas después de las 12:00 a.m. se clasifican con el día calendario que les corresponde, así que un turno que empieza domingo y termina lunes deja de contar como dominical a la medianoche.
- Reconoce domingos y festivos de Colombia de forma automática.
- Acumula varios turnos de una misma persona y muestra el total.
- Avisa cuando se superan los topes del artículo 167-A del CST: 2 horas extras al día y 12 a la semana.
- Exporta el resultado a CSV.

## Las ocho categorías

| Categoría | Cuándo aplica |
|---|---|
| Ordinaria diurna | 6:00 a.m. a 7:00 p.m., día hábil, dentro de la jornada |
| Ordinaria nocturna | 7:00 p.m. a 6:00 a.m., día hábil, dentro de la jornada |
| Dominical o festiva diurna | día de descanso obligatorio, de día, dentro de la jornada |
| Dominical o festiva nocturna | día de descanso obligatorio, de noche, dentro de la jornada |
| Extra diurna | excede la jornada, de día, día hábil |
| Extra nocturna | excede la jornada, de noche, día hábil |
| Extra diurna dominical o festiva | excede la jornada, de día, en descanso obligatorio |
| Extra nocturna dominical o festiva | excede la jornada, de noche, en descanso obligatorio |

## Cómo cargar los datos

Arrastre un CSV sobre la zona de carga, elija un archivo o pegue las líneas directamente.

**El orden de las columnas no importa.** Cada campo se reconoce por su forma:

- La **fecha** es el campo con dos separadores y un año: `2026-08-30`, `30/08/2026` o `08/30/2026`. Si el archivo es ambiguo, se detecta el orden buscando algún valor mayor a 12; también puede forzarlo en Ajustes.
- Las **horas** tienen formato `18:00`, `6:00 p. m.` o `18.00`. Las dos primeras que aparezcan son la entrada y la salida.
- Una columna de **duración** tipo `02:00:00` se descarta.
- Un **número suelto** se toma como minutos de descanso.
- Lo que queda es el **nombre**.

Sirven punto y coma, coma o tabulación como separador. Una fila de encabezado se omite sola.

```
08/03/2026;Julio Perez;18:00;20:00;02:00:00
08/04/2026;Angela Gomez;18:00;20:00;02:00:00
```

Los turnos se agrupan por nombre, así que escriba el nombre igual en todas las filas de una misma persona. "Ana Ríos" y "Ana Rios" quedan como personas distintas.

## Ajustes

| Ajuste | Para qué |
|---|---|
| Empieza la noche | 7:00 p.m. desde el 25 de diciembre de 2025; 9:00 p.m. para liquidar periodos anteriores |
| Jornada por turno | umbral a partir del cual una hora es extra. 8 h por defecto |
| Jornada semanal | solo para avisar cuando se excede. 42 h desde el 15 de julio de 2026 |
| Cuenta como | **Turno completo** separa ordinarias de extras. **Solo horas extras** trata todo el registro como suplementario, útil cuando el archivo ya es un reporte de horas extra. Se puede cambiar registro por registro |
| Festivos de otros años | el listado de 2026 viene incluido; agregue fechas si liquida otro año |

## Reglas implementadas

- **Franja nocturna de 7:00 p.m. a 6:00 a.m.**, según el artículo 10 de la Ley 2466 de 2025, vigente desde el 25 de diciembre de 2025.
- **Trabajo suplementario**: el que excede la jornada ordinaria del turno (CST, art. 159).
- **Jornada máxima de 42 horas semanales** desde el 15 de julio de 2026 (Ley 2101 de 2021).
- **Topes**: 2 horas extras diarias y 12 semanales (CST, art. 167-A).
- **Festivos**: Ley 51 de 1983, con los traslados al lunes que ella dispone.
- El descanso se descuenta en el punto medio del turno.
- Las horas se asignan a la semana en que inicia el turno, para no partir un turno nocturno entre dos semanas.

## Publicar en GitHub Pages

```bash
git init
git add .
git commit -m "Contador de horas por tipo"
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
```

En GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**. En un par de minutos queda publicado en `https://USUARIO.github.io/REPOSITORIO/`.

## Estructura

```
index.html    la herramienta completa: HTML, CSS y JavaScript en un solo archivo
ejemplo.csv   archivo de prueba
README.md
LICENSE
```

Sin dependencias, sin compilación, sin servidor. Todo el cálculo ocurre en el navegador y ningún dato sale del equipo. También funciona abriendo `index.html` con doble clic.

## Mantenimiento

Dos cosas que cambian con el tiempo y conviene revisar:

1. **Los festivos de cada año**, en la constante `FESTIVOS` dentro de `index.html`.
2. **La franja nocturna**, si una reforma futura vuelve a moverla. Está en el selector de Ajustes y en la función `liquidar`.

El recargo dominical y festivo sube al 100 % el 1 de julio de 2027 (Ley 2466 de 2025), pero eso afecta el valor a pagar, no el conteo de horas, así que no exige cambios aquí.

## Aviso

Herramienta de apoyo al control de jornada. No sustituye la asesoría de un contador o abogado laboralista, ni la revisión del reglamento interno y de los pactos de jornada de cada empresa. Verifique los resultados antes de usarlos para liquidar nómina.

## Licencia

MIT. Ver [LICENSE](LICENSE).
