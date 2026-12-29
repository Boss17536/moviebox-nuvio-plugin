# MovieBox Fast para Nuvio

Versión 1.5.0. Complemento local de una sola sección para Nuvio.

## Instalación

En Nuvio, abre Ajustes y luego Plugins o Local Scrapers. Añade el manifiesto de tu fork usando esta dirección.

```text
https://raw.githubusercontent.com/Opsrodriguez/ESmoviebox-nuvio-plugin/spanish-latino-first-valid/manifest.json
```

Cuando los cambios estén integrados en `main`, puedes sustituir `spanish-latino-first-valid` por `main`.

## Filtro de idioma

El complemento solo acepta pistas identificadas explícitamente como español latino. Reconoce etiquetas como `Latino`, `Latam`, `es-419` y códigos regionales latinoamericanos.

No acepta etiquetas genéricas como `Spanish` ni etiquetas de España como `es-ES`, porque no permiten confirmar que el audio sea latino.

## Selección de fuentes

VidRock, Vidora y MovySX se consultan en paralelo. Astra y Lyra, así como los shards de MovySX, también se verifican en paralelo. Se devuelven los resultados del primer proveedor que entregue una fuente válida.

No se prioriza un proveedor ni se ordenan los resultados por calidad. Dentro de cada respuesta se conserva el orden de origen cuando es posible.

## Pruebas

El proyecto incluye `test.js`. Ejecuta `node test.js` en un entorno con Node.js y acceso a Internet para realizar las pruebas disponibles. Las pruebas en vivo dependen de que los proveedores externos estén funcionando.
