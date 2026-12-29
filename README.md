# MovieBox Fast — Nuvio Plugin (Español latino)

Version **1.4.0** — Complemento local de Nuvio, sin servidor y de una sola sección for **Nuvio** (`NuvioMobile`, `NuvioTV`, `NuvioTVSmart` webOS 5+/Tizen 5.5+, and `NuvioDesktop`).
Runs directly on your device using your own residential IP — no terminal, no PC server, no cloud hosting limits, **$0 forever**.

> **⚠️ Beta Notice**
>
> This project is currently in **Beta** and still lacks customization options such as **audio selection**, **quality selection**, and other preferences. These and many more features are planned for upcoming updates.
>
> - **Slowness / Heavy Traffic:** Streams or lookups can occasionally be slow under heavy use. If you want maximum speed and control, you can **self-host** your own instance using the guide in [Boss17536/moviebox-stremio-addon](https://github.com/Boss17536/moviebox-stremio-addon).
> - **First-Time Plugin Install:** After installing the plugin for the first time, if it feels slow, **wait 2–3 minutes** and then try again.
> - **More Coming Soon:** Stay tuned for upcoming updates — faster performance and new features are on the way.

## Plugin Install Link (for Nuvio)

1. Open **Nuvio** → **Settings** → **Plugins** (or **Local Scrapers**)
2. Paste one of the links below and tap **Add** / **Refresh**:
   - **Direct manifest link:**
     ```text
     https://raw.githubusercontent.com/Boss17536/moviebox-nuvio-plugin/main/manifest.json
     ```
   - **Repo base link (if your Nuvio version asks for the repo root):**
     ```text
     https://raw.githubusercontent.com/Boss17536/moviebox-nuvio-plugin/refs/heads/main
     ```
3. You get **one single section (`MovieBox Fast`)** that resolves **3–4 quality streams** (`1080p`, `720p`, `Lyra 720p` backup, `360p`) in **2 HTTP calls** on typical hits and keeps `#1` strictly at the top.

## What Changed in v1.4.0

- **Multi-quality extraction in 0 extra HTTP calls:** Parses every distinct resolution tier (`1080p` / `720p` / `480p` / `360p`) straight from `VidRock Astra`'s `<1 KB` master playlist and slots `VidRock Lyra` as a separate CDN backup — **3–4 playable streams in 2 total HTTP calls**.
- **5.6× faster AES-256-CTR:** Precomputed S-box and key schedule constants + loop-free `MixColumns` (zero runtime key expansion on cold QuickJS / TV CPUs).
- **Universal ES5 + Promise chains:** Compatible with `NuvioMobile` QuickJS, `NuvioTV` timerless QuickJS, `NuvioTVSmart` (LG webOS 5+/6+, Samsung Tizen 5.5 Node 4.4.3 / 6+), and `NuvioDesktop`.
- **Búsqueda paralela por primera fuente válida:**
  1. VidRock se consulta junto con los otros proveedores y solo se acepta si informa explícitamente audio latino.
  2. Vidora se acepta únicamente si la pista indica español latino.
  3. MovySX se acepta únicamente si la pista indica español latino.
- **NuvioMobile UTF-16 sort fix:** Labels start with ascending ASCII rank (`"1. ⚡ MovieBox Fast • 1080p"`, `"2. MovieBox Fast • 720p"`) so `#1` always renders at the **top** under `StreamFetchSupport.kt`'s UTF-16 sort.

## Intentionally Skipped

- `VidRock Nova` (`planetaryodyssey.xyz`): `HTTP 403` without `Referer` + 64-byte PNG/WebP-wrapped segments.
- `VidGold`: verified 3-hop `d.whysosigmabro.cfd` → `HTTP 403`.
- `AnimeYubi`: `tmdbId` requires a 3-hop chain (`3.8–4.3s` total) + fragile multi-arc matching, whereas `VidRock Astra`/`Lyra` already hit `3/3` anime tests in `~400ms`.

## Local Test

```bash
node test.js
```

Measures exact HTTP `fetch()` call count + serial-sum latency per title, asserts `NuvioMobile` UTF-16 sort order (`#1` stays at index 0), verifies zero `Nova` URLs and real `0x47` MPEG-TS `206` on emitted `VidRock` streams, tests timerless `NuvioTV` QuickJS mode, and unit-tests Steps 2 & 3 fallback paths.

## Disclaimer

For educational and personal use only. Users are responsible for how they configure and use third-party sources in their jurisdiction.


## Filtro de idioma y selección

El complemento descarta pistas sin identificación explícita de español latino. Acepta etiquetas como `Latino`, `Latam`, `es-419` y códigos regionales latinoamericanos. No acepta etiquetas genéricas `Spanish` ni `es-ES`, porque no permiten confirmar que el audio sea latino. VidRock, Vidora y MovySX se consultan en paralelo. Se devuelve el primer proveedor que entregue una fuente válida. Dentro de Vidora y MovySX se conserva el orden original de las pistas, sin priorizar calidad ni servidor.
