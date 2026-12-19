# Observatorio Deportivo de Antioquia (2021–2025)

Tablero para explorar la participación en los Juegos Deportivos Institucionales Departamentales de Antioquia entre 2021 y 2025. Lo armé como una página estática: todo el HTML, CSS y JavaScript está en `index.html`, sin backend ni compilación.

**Ver en línea:** <https://estebanrn5.github.io/observatorio-deportivo-antioquia/>

## Qué se puede hacer

- Filtrar por año, etapa (Subregional o Final) y género. Los filtros quedan en la URL, así que puedes compartir una vista específica.
- Ver los indicadores generales: participaciones, deportistas únicos, municipios, disciplinas, participación femenina y etapa final.
- Revisar la evolución por año, la distribución por género, las 12 disciplinas con más participaciones, las subregiones, los rangos de edad y las poblaciones priorizadas.
- Consultar el top 10 de municipios y descargar los datos filtrados en CSV.

## Para correrlo localmente

No necesita nada más que un servidor estático:

```bash
python3 -m http.server 8000
```

Luego abre `http://localhost:8000`. Eso sí, necesita internet para consultar la API y cargar Chart.js y las fuentes desde CDN.

## Datos

La información viene del conjunto [Histórico de participaciones en Juegos Deportivos Institucionales Departamentales](https://www.datos.gov.co/d/jk65-uiuu), publicado por el Instituto Departamental de Deportes de Antioquia (Indeportes) en datos.gov.co. El tablero consulta la API de Socrata en vivo (`https://www.datos.gov.co/resource/jk65-uiuu.json`) y hace las agregaciones con SoQL, así que no descarga los 89 mil registros completos.

Algunas cosas a tener en cuenta:

- Cada fila es una participación, no un deportista. Los deportistas únicos se calculan con `count(distinct id_deportista)`.
- Los rangos de edad son agrupaciones de 4 años del conjunto original.
- En poblaciones priorizadas solo cuento los registros marcados como «Sí». «No registra» queda fuera del conteo.

## Cómo está hecho

HTML y CSS a mano, JavaScript sin frameworks y Chart.js para las gráficas. Las consultas usan `$select`, `$group`, `$where`, `$order` y `$limit`. El diseño se adapta a celular, tableta y escritorio.

## Créditos

Hecho por Esteban Rodriguez.

- LinkedIn: <https://www.linkedin.com/in/erodriguezicg/>
- Correo: <erodriguez.icg@gmail.com>

Los datos son de Indeportes Antioquia y se usan según los términos del portal de datos abiertos de Colombia.
