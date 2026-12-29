# MovieBox Fast para Nuvio

Versión 1.5.0. Complemento local de una sola sección para Nuvio.

## Instalación

Añade este manifiesto en la sección de plugins o scrapers locales de Nuvio.

```text
https://raw.githubusercontent.com/Opsrodriguez/ESmoviebox-nuvio-plugin/spanish-latino-first-valid/manifest.json
```

## Filtro de idioma

Acepta pistas identificadas como español latinoamericano y pistas identificadas genéricamente como Spanish o Español. Rechaza las que indiquen expresamente español de España, como `es-ES`, Spain o Castilian. Si el proveedor no informa el idioma, la pista se descarta para evitar devolver audio de otro idioma.

## Selección de fuentes

VidRock, Vidora y MovySX se consultan en paralelo. Astra y Lyra, así como los servidores de MovySX, también se verifican en paralelo. Se devuelve el primer proveedor que entregue una fuente válida.

No se prioriza un proveedor ni se ordenan los resultados por calidad.

## Pruebas

El proyecto incluye `test.js`. Ejecuta `node test.js` en un entorno con Node.js y acceso a Internet. Las pruebas en vivo dependen de los proveedores externos.
