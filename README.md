# ES MovieBox + SoloLatino para Nuvio

Repositorio de proveedores de streams para Nuvio. Los dos scrapers entregan únicamente enlaces de reproducción y no generan metadatos.

## Instalación

En Nuvio, abre **Ajustes → Content & Discovery → Plugins** y agrega este manifiesto:

`https://raw.githubusercontent.com/Opsrodriguez/ESmoviebox-nuvio-plugin/integration-sololatino/manifest.json`

Después actualiza el repositorio y habilita los proveedores.

## Proveedores

- **MovieBox Fast**. Usa VidRock, Vidora y MovySX como fuentes internas. Devuelve el primer conjunto de streams válidos.
- **SoloLatino**. Busca en SoloLatino.net, selecciona los reproductores en español latino y devuelve únicamente enlaces HLS que puede verificar.

## Limitaciones conocidas

- SoloLatino actualmente solo puede resolver los hostings para los que existe un extractor HLS compatible. No todos los servidores publicados por la web están soportados.
- La validación de un enlace HLS no garantiza que el servidor permanezca disponible durante la reproducción.
- MovieBox acepta algunas etiquetas genéricas de idioma español, por lo que su filtro no distingue de forma infalible el español latino del español de España.

## Pruebas

Ejecuta `node test.js` para las pruebas del proveedor MovieBox y el smoke test de carga de SoloLatino. Las pruebas en vivo dependen de la disponibilidad de los servicios externos.
