# PANOPTES · inteligencia de fuentes abiertas

Investiga empresas y dominios con fuentes abiertas. Escribe un nombre («Inditex») o un dominio («telefonica.com»): la página identifica la organización, sitúa en un globo terráqueo en 3D su sede, sus filiales y sus servidores, y enlaza cada dato con su fuente.

El mapa tiene además capas en vivo: callejero y vista satélite, 9.408 cámaras públicas de tráfico con su imagen en directo, 387 satélites a su altura real y los sismos del último día.

**Ábrela aquí:** https://ingrid-e-ilies.github.io/panoptes-osint/

También puedes descargar `index.html` y abrirlo con doble clic. Es un solo archivo y solo necesita internet para hacer las consultas.

## Fuentes de la investigación

| Fuente | Para qué |
|---|---|
| Wikidata | Identificación, sede, sector, directivos y filiales |
| Wikipedia | Resumen breve, enlazado (CC BY-SA 4.0) |
| GLEIF | Código LEI, nombre y domicilio legal, empresa matriz |
| DNS público (Google y Cloudflare) | Servidores web, correo, DNS y servicios declarados en TXT |
| RDAP | Registrador, fechas y estado del dominio |
| RIPEstat | Red (AS) y ubicación aproximada de cada IP |
| crt.sh y Cert Spotter | Certificados TLS y subdominios |
| Internet Archive | Primera captura de la web |
| GDELT | Titulares de prensa de los últimos tres meses |
| OpenStreetMap (Nominatim) | Ubicación de la sede cuando no hay coordenadas · © colaboradores de OpenStreetMap, ODbL |

Cada consulta sale directamente de tu navegador hacia la fuente, sin servidor intermedio. Algunas fuentes limitan el número de consultas: si una falla, la página lo indica y puedes reintentarlo en unos minutos.

## Globo 3D

El mapa se abre como un globo que puedes girar, acercar e inclinar, dibujado con WebGL en tu navegador. Los satélites aparecen a su altura real, y los arcos de la investigación salen de la sede y se curvan sobre la superficie. El botón **3D** cambia al mapamundi plano, y la página recuerda tu elección.

| Para | Ratón | Pantalla táctil | Teclado, con el mapa seleccionado |
|---|---|---|---|
| Girar la Tierra | Arrastrar | Arrastrar con un dedo | Flechas |
| Acercar o alejar | Rueda o doble clic | Pellizcar | + y − |
| Inclinar la vista | Arrastrar con el botón derecho, o con Ctrl o Mayús pulsada | Deslizar dos dedos en vertical | Mayús + ↑ y ↓ |
| Cambiar el rumbo | Igual que inclinar, en horizontal | Girar dos dedos | Mayús + ← y → |
| Ver la Tierra entera | Botón del globo | Botón del globo | 0 |

La brújula vuelve a poner el norte arriba y la vista desde arriba; si ya lo están, inclina la vista. Solo se puede inclinar al acercarse: desde lejos se ve la Tierra entera.

Si el navegador no puede usar WebGL, la página muestra el mapa plano y el botón 3D queda desactivado.

## Capas del mapa

Arriba a la izquierda eliges el mapa base y el globo o el mapa plano; abajo enciendes o apagas cada capa. Pulsa una cámara, un satélite o un sismo para abrir su ficha.

| Capa | Fuente | Qué muestra |
|---|---|---|
| Táctico | Natural Earth | Contornos vectoriales; al acercarte aparece el callejero |
| Calles | Esri World Street Map | Callejero con nombres de calles, en negativo y teñido de verde |
| Satélite | Esri World Imagery | Imagen aérea y de satélite |
| Cámaras | Redes oficiales de tráfico (tabla siguiente) | Posición de cada cámara y, al pulsarla, su última imagen |
| Satélites | CelesTrak | Estaciones espaciales, navegación, meteorológicos y visibles a simple vista; la posición se calcula en tu navegador con el modelo SGP4 |
| Sismos | USGS | Terremotos de magnitud 2,5 o más de las últimas 24 horas, actualizados cada 5 minutos |
| Aviones | airplanes.live | Enlace a su mapa en directo, abierto en la zona que estás viendo |

### Cámaras públicas de tráfico

| Red | Operador | Cámaras |
|---|---|---|
| Carreteras de España | Dirección General de Tráfico (DGT) | 1.983 |
| Madrid | Ayuntamiento de Madrid | 357 |
| Londres | Transport for London | 805 |
| Finlandia | Fintraffic (Digitraffic) | 810 |
| Hong Kong | Transport Department | 1.015 |
| Nueva York | NYC Department of Transportation | 973 |
| California | Caltrans | 3.457 |
| Singapur | Land Transport Authority | lista en directo |

Solo son cámaras que cada operador publica como datos abiertos. La imagen se pide al servidor del operador al abrir la ficha; PANOPTES no la guarda ni la analiza.

### Por qué los aviones son un enlace

Las API públicas de posiciones ADS-B piden una clave o no permiten que otra web lea sus datos, así que una página sin servidor no puede dibujarlos. El botón «Aviones» abre el mapa en directo de airplanes.live centrado en la misma zona.

## Límites

- Solo organizaciones y dominios: rechaza búsquedas de personas.
- Del registro del dominio muestra el registrador, las fechas y el estado, nunca datos de contacto.
- La ubicación de las IP es aproximada. En redes anycast, como Cloudflare, no se muestra.
- Algunos operadores no permiten mostrar sus imágenes fuera de su web. Entonces la ficha lo indica y ofrece abrir la imagen o la fuente oficial.
- Los elementos orbitales se guardan dos horas en el navegador, como pide CelesTrak, para no repetir descargas.

## Instantánea

La página incluye respuestas reales grabadas el 18 de diciembre de 2026 para Inditex y telefonica.com, y las posiciones de cámaras, satélites y sismos del 19 de diciembre. Se usan en visores que bloquean las conexiones externas, como el de Claude; allí el callejero, la vista satélite y las imágenes de las cámaras no están disponibles.

## Licencias

- Tipografía Martian Mono: © The Martian Mono Project Authors, SIL Open Font License 1.1 (`licencias/MartianMono-OFL.txt`).
- satellite.js 5.0.0: © 2013 Shashwat Kandadai y UCSC, licencia MIT (`licencias/satellite.js-MIT.txt`).
- Mapa vectorial: Natural Earth, dominio público.
- Callejero: Esri, HERE, Garmin, © colaboradores de OpenStreetMap y la comunidad GIS. Imagen satélite: Esri, Maxar, Earthstar Geographics. Ambos son servicios de Esri sujetos a sus condiciones de uso.
- Cámaras: DGT; Ayuntamiento de Madrid; Powered by TfL Open Data; Fintraffic / digitraffic.fi, CC BY 4.0; Transport Department de Hong Kong (DATA.GOV.HK); NYC DOT; Caltrans; Land Transport Authority, Singapore Open Data Licence.
- Satélites: elementos orbitales de CelesTrak. Sismos: USGS, dominio público.
- Los datos pertenecen a sus fuentes, enlazadas desde la página.
