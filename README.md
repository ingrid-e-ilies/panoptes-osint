# PANOPTES · inteligencia de fuentes abiertas

Investiga empresas y dominios con fuentes abiertas. Escribe un nombre («Inditex») o un dominio («telefonica.com»): la página identifica la organización, sitúa en un mapamundi su sede, sus filiales y sus servidores, y enlaza cada dato con su fuente.

**Ábrela aquí:** https://ingrid-e-ilies.github.io/panoptes-osint/

También puedes descargar `index.html` y abrirlo con doble clic. Es un solo archivo y solo necesita internet para hacer las consultas.

## Fuentes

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

## Límites

- Solo organizaciones y dominios: rechaza búsquedas de personas.
- Del registro del dominio muestra el registrador, las fechas y el estado, nunca datos de contacto.
- La ubicación de las IP es aproximada. En redes anycast, como Cloudflare, no se muestra.

## Instantánea

La página incluye respuestas reales grabadas el 18 de diciembre de 2026 para Inditex y telefonica.com. Se usan en visores que bloquean las conexiones externas, y puedes verlas con el botón «Instantánea».

## Licencias

- Tipografía Martian Mono: © The Martian Mono Project Authors, SIL Open Font License 1.1 (`licencias/MartianMono-OFL.txt`).
- Mapa: Natural Earth, dominio público.
- Los datos pertenecen a sus fuentes, enlazadas desde la página.
