# SoloLatino para Nuvio

Proveedor experimental de SoloLatino.net para Nuvio.

## Instalación

Añade este manifiesto en Nuvio.

`https://raw.githubusercontent.com/Opsrodriguez/ESmoviebox-nuvio-plugin/spanish-latino-first-valid/manifest.json`

## Alcance

- SoloLatino es el único proveedor de catálogo.
- Se intentan servidores compatibles con extracción directa HLS.
- Se excluye VOE y cualquier enlace que no pueda verificarse como playlist HLS.
- No se abre el navegador ni una página externa para reproducir.

## Estado

Implementación experimental. La compatibilidad del flujo de cookies, Anubis, los hosters y el formato de stream debe validarse en Nuvio Desktop. Si no se obtiene un HLS directo verificable, el proveedor devuelve cero streams.
