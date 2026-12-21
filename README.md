# PANOPTES · inteligencia de fuentes abiertas

Investiga empresas, dominios y lugares con fuentes abiertas. Escribe un nombre («Inditex»), un dominio («telefonica.com») o un lugar («Pozuelo de Alarcón»). De una organización, la página sitúa en un globo terráqueo en 3D su sede, sus filiales y sus servidores. De un lugar, reúne sus datos y lo que pasa allí ahora. Cada dato enlaza con su fuente.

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
| Open-Meteo | Tiempo actual y previsión de un lugar (CC BY 4.0) |
| Copernicus CAMS, vía Open-Meteo | Índice europeo de calidad del aire y contaminantes |
| OpenStreetMap (Nominatim) | Ubicación de la sede cuando no hay coordenadas · © colaboradores de OpenStreetMap, ODbL |

Cada consulta sale directamente de tu navegador hacia la fuente, sin servidor intermedio. Algunas fuentes limitan el número de consultas: si una falla, la página lo indica y puedes reintentarlo en unos minutos.

## Lugares

Si escribes el nombre de un municipio, una ciudad o un barrio, PANOPTES lo busca en Wikidata. Si el nombre corresponde a un lugar, la página lo investiga como tal. El globo vuela hasta allí con la vista inclinada y dibuja una zona circular, con un radio calculado a partir de la superficie del municipio. La ficha del lugar muestra:

| Apartado | Qué muestra | De dónde sale |
|---|---|---|
| Hora local | Hora y día en el lugar, con su zona horaria | Open-Meteo |
| Tiempo | Estado del cielo, temperatura, humedad y viento; las próximas 6 horas; hoy y mañana | Open-Meteo, renovado cada 15 minutos |
| Aire | Índice europeo de calidad del aire, PM2,5, PM10, NO₂ y ozono | Modelo CAMS de Copernicus, vía Open-Meteo, renovado cada hora |
| Sol | Altura del Sol ahora, salida y puesta | Calculado en el navegador y Open-Meteo |
| Satélites | Cuántos están sobre el horizonte ahora y cuáles se pueden ver a simple vista | CelesTrak, calculado en el navegador |
| Estaciones | Próximo paso de la ISS y de Tiangong, su altura máxima y si se verá | CelesTrak, calculado en el navegador |
| Cámaras | Cámaras públicas de tráfico en la zona y alrededor; al pulsar una se abre su imagen | Redes oficiales de tráfico |
| Sismos | Terremotos de magnitud 2,5 o más a menos de 300 km | USGS |
| Aviones y tráfico | Enlaces al tráfico aéreo en directo sobre la zona, al mapa de la DGT y a Google Maps con tráfico | airplanes.live, DGT, Google |
| Datos del lugar | Población, superficie, densidad, altitud, códigos postales, gentilicio, alcaldía y web | Wikidata |

Además, analiza la web oficial del lugar (DNS, servidores, certificados) y busca su nombre en la prensa, igual que con una organización. La hora, el Sol, los satélites y las estaciones se actualizan solos cada dos segundos mientras la página está abierta.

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

- Solo organizaciones, dominios y lugares: rechaza búsquedas de personas.
- Los lugares se buscan por su nombre en Wikidata. No se buscan direcciones postales.
- El tiempo y la calidad del aire salen de modelos para el punto central del lugar, no de una estación de medida.
- Del registro del dominio muestra el registrador, las fechas y el estado, nunca datos de contacto.
- La ubicación de las IP es aproximada. En redes anycast, como Cloudflare, no se muestra.
- Algunos operadores no permiten mostrar sus imágenes fuera de su web. Entonces la ficha lo indica y ofrece abrir la imagen o la fuente oficial.
- Los elementos orbitales se guardan dos horas en el navegador, como pide CelesTrak, para no repetir descargas.

## Instantánea

La página incluye respuestas reales grabadas para tres consultas: Inditex y telefonica.com, el 18 de diciembre de 2026, y Pozuelo de Alarcón, el 21 de diciembre. También lleva las posiciones de cámaras, satélites y sismos del 19 de diciembre. Se usan en visores que bloquean las conexiones externas, como el de Claude. Allí el callejero, la vista satélite y las imágenes de las cámaras no están disponibles. El tiempo y la calidad del aire de Pozuelo son los grabados, con su fecha; la hora, el Sol y los satélites se calculan al momento.

## Licencias

- Tipografía Martian Mono: © The Martian Mono Project Authors, SIL Open Font License 1.1 (`licencias/MartianMono-OFL.txt`).
- satellite.js 5.0.0: © 2013 Shashwat Kandadai y UCSC, licencia MIT (`licencias/satellite.js-MIT.txt`).
- Mapa vectorial: Natural Earth, dominio público.
- Callejero: Esri, HERE, Garmin, © colaboradores de OpenStreetMap y la comunidad GIS. Imagen satélite: Esri, Maxar, Earthstar Geographics. Ambos son servicios de Esri sujetos a sus condiciones de uso.
- Cámaras: DGT; Ayuntamiento de Madrid; Powered by TfL Open Data; Fintraffic / digitraffic.fi, CC BY 4.0; Transport Department de Hong Kong (DATA.GOV.HK); NYC DOT; Caltrans; Land Transport Authority, Singapore Open Data Licence.
- Satélites: elementos orbitales de CelesTrak. Sismos: USGS, dominio público.
- Tiempo: Open-Meteo.com, CC BY 4.0. Calidad del aire: generado con información del Copernicus Atmosphere Monitoring Service (CAMS), servida por Open-Meteo.
- Los datos pertenecen a sus fuentes, enlazadas desde la página.
