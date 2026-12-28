<details open>
<summary><b>EN English</b></summary>

<p align="center">
  <img src="readme-images/icon.png" width="128" height="128" alt="Dual Camera Recorder icon">
</p>

<h1 align="center">Dual Camera Recorder</h1>

<p align="center">
  An offline, single-device Android application that records video from the <b>front and rear cameras simultaneously</b> into two separate MP4 files, with a synchronized audio track captured from the device microphone.
</p>

The app is built around the **Camera2 API** and **`MediaCodec` + `MediaMuxer`** (two H.264 encoders and one shared stereo AAC encoder). While recording it runs a foreground service, so the recording is not interrupted when the activity is in the background or the screen is off.

---

## Screenshots

<div align="center">

<table align="center">
<tr>
<td align="center"><a href="readme-images/main.png"><img src="readme-images/main.png" width="320" alt="Main screen"></a></td>
<td align="center"><a href="readme-images/preview-and-controls.png"><img src="readme-images/preview-and-controls.png" width="320" alt="Preview and manual controls"></a></td>
</tr>
<tr>
<td align="center">Main screen: camera selection and live preview of both cameras</td>
<td align="center">Zoom, Record, audio meter and manual controls for front and rear cameras</td>
</tr>
<tr>
<td align="center"><a href="readme-images/video-audio-quality.png"><img src="readme-images/video-audio-quality.png" width="320" alt="Video and audio quality"></a></td>
<td align="center"><a href="readme-images/fullscreen-preview.png"><img src="readme-images/fullscreen-preview.png" width="320" alt="Fullscreen preview"></a></td>
</tr>
<tr>
<td align="center">Rear camera resolution, FPS, bitrate and audio settings</td>
<td align="center">Fullscreen preview with front and rear cameras</td>
</tr>
</table>

---

</div>

## Key features

### Simultaneous dual-camera recording
- Live preview of both cameras side-by-side (portrait) or stacked (landscape).
- Pressing **Record** gives the already open cameras a new session with their H.264 encoder: the two MP4 files in `Movies/DualCameraRecording/<timestamp>/` start at the same instant and end together.
- Many phones cannot run every front + rear combination at the same time (conflicts declared by the hardware, or configurations refused by the HAL). A pair that does not work is detected, remembered and marked in the spinners as "not usable with the other camera"; the front camera keeps previewing alone and a compatible pair is proposed at start-up.
- On Android 11+ the app reads the camera pairs the phone declares it can run together and selects one of them at start-up. Each camera uses at most two streams (the normal and fullscreen previews share one stream, capped at 720p, plus the encoder while recording) — the combination Android guarantees for two cameras at once. On a declared pair whose chosen resolutions cannot run together, the recording resolution is lowered automatically (up to 1920x1440) and a message says so. Only real pair conflicts are remembered (not a camera busy in another app or a missing permission); **Restore Cameras** also retries a pair marked as not working.
- Touch the previews as in the camera app: a tap focuses at that point (converted to sensor coordinates: rotation, front mirroring, zoom, 4:3/16:9 framing), a two-finger pinch zooms in or out (the zoom sliders follow). A pinch never triggers a focus cycle.

### Per-camera video settings
Each camera can be configured independently:
- **Resolution** — 4:3 presets from 640x480 to 4032x3024, or 16:9 presets from 640x360 to 3840x2160 (4K) when the camera's **16:9 framing** checkbox is ticked. Each camera has its own checkbox, so one can record 4:3 and the other 16:9; the preview of each camera switches to the same framing. The checkbox reads 16:9 / 4:3 in landscape and 9:16 / 3:4 in portrait. Each shape remembers its own resolution per camera. Dimensions are swapped in portrait. Only the ones supported by the selected camera and the encoder are listed.
- **Frame rate (FPS)** — the list is read from the selected camera: only the frame rates it can hold constant at the chosen resolution are listed; the value is enforced on the sensor and the file has a constant frame rate. Some cameras run slightly faster than the selected rate (e.g. 30.2 fps): the app makes them skip a frame now and then, so the video stays in sync with the audio (with the app in the background the extra frames are kept instead, slightly off the constant grid but still in sync).
- **Bitrate** — the encoder runs in CBR and the stream is topped up with H.264 filler data when the scene is too simple, so the file bitrate matches the selected one. "Auto" is computed from resolution and FPS and shown in its label. Presets go up to 500 Mbps, but only the values up to the encoder's maximum are listed (100 Mbps on the tested phone). At very high resolutions the encoder may not keep up with the highest bitrates in real time and the frame rate drops (tested phone: 2592x1944 at 30 fps holds 60 Mbps, not 80–100).

### Manual camera controls (independent per camera)
- **Manual focus** (only on cameras that can focus; on fixed-focus lenses the checkbox is dimmed and says why) with a focus-distance seekbar (covering the whole lens range, from infinity to the closest focus distance) and ± buttons; tap-to-focus re-applies the current distance when manual focus is enabled. It is disabled on fixed-focus cameras.
- **Manual ISO** and **exposure time** spinners (separate for front and rear).
- **Flash / torch** control on the rear camera, usable together with tap-to-focus (the torch state is part of every capture request, the autofocus ones included), with proper handling of logical multi-cameras (the torch is routed to the physical sub-camera that owns the flash unit).

### Audio capture and metering
- Audio is captured **once, in stereo** (the same capture that drives the meters) and encoded as **stereo AAC-LC**; the same track is written into both MP4 files.
- Configurable AAC bitrate and sample rate: only the bitrates AAC can really produce at the selected sample rate are listed.
- A live audio meter is always on (when microphone permission is granted), with two visual styles:
  - **Digital (DAW)**
  - **Analog (tape style)**
- The meter drives both the main activity and the fullscreen overlay, with one channel per camera.

### User experience
- **Fullscreen preview** mode with both cameras side-by-side, a toggle to hide the controls, and a back button to return to the main view.
- **Portrait / Landscape** orientation toggle.
- **Light / Dark** theme.
- **English / Italian** language.
- A **device-compatibility alert** is shown on first launch and can be dismissed permanently with a "Don't show again" checkbox.
- Resolution, FPS, bitrate, audio settings, theme, language and meter style are persisted (SharedPreferences) and restored across app restarts; the camera selection is not persisted.
- Back-button and exit confirmations prevent accidental interruption; while a recording is in progress, the back button is blocked, the orientation controls are locked and theme / language cannot be changed.

### Reliability features
- While recording, a foreground service (type `camera | microphone`) keeps camera and microphone access when the activity is not visible, and the screen stays on. When not recording, camera and microphone are released in the background and re-opened on return.
- Re-entrancy guards around camera start/stop prevent the surface-texture and global-layout listeners from racing each other and triggering `ERROR_CAMERA_IN_USE`.
- Pending camera changes are queued and applied after the in-flight start completes.
- The recording starts when both cameras deliver frames: the two files begin at the same instant (same timeline, same audio track). If one camera does not start, the other one still records and the user is told; if none starts, the UI returns to idle with an error message.

---

## Output

Each recording creates a folder inside the device's `Movies/DualCameraRecording/` directory:

```
Movies/DualCameraRecording/
  2025_09_01_14_22_08/
    front.mp4
    rear.mp4
```

Both files contain the same stereo AAC audio track, encoded once from the same microphone capture.

---

## Requirements

- **Android 8.0 (API 26)** or later
- A device with **at least two physical cameras** (front and rear)
- A microphone (built-in is sufficient)
- Permissions requested at runtime:
  - `CAMERA`
  - `RECORD_AUDIO`
  - `POST_NOTIFICATIONS` (Android 13+)
  - `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` (legacy)

---

## Tech stack

- **Kotlin 2.1.0** with **Coroutines**
- **Android Gradle Plugin 8.7.3**, `compileSdk = 34`, `minSdk = 26`, `targetSdk = 34`
- **Java 17** / **JVM target 17**
- **Camera2 API** for camera control
- **`MediaCodec` + `MediaMuxer`** for encoding (H.264 CBR, stereo AAC-LC)
- **ViewBinding**, Material Components, ConstraintLayout
- **SharedPreferences** for persisting settings
- **Foreground service** with type `camera | microphone`, running while recording

---

## Build

```bash
./gradlew assembleDebug
```

The `release` build is unsigned by default; configure your own signing config in `app/build.gradle.kts` before publishing.

---

## Project structure

```
app/src/main/
├── java/com/dualcamerarecording/
│   ├── MainActivity.kt                  # UI, camera UI orchestration, settings UI
│   ├── MainViewModel.kt
│   ├── DualCameraRecorderApp.kt         # Application class, owns the MicStateStore
│   ├── audio/                           # Microphone capture, gain math, state store
│   ├── camera/                          # Camera2: dual recorder, per-camera controllers, capabilities
│   ├── data/                            # Preferences repository (SharedPreferences)
│   ├── locale/                          # Locale manager
│   ├── model/                           # Configuration models
│   ├── recording/                       # H.264/AAC encoders, MP4 muxer, recording session
│   ├── service/                         # Foreground service while recording
│   ├── settings/                        # Reactive camera settings store
│   ├── theme/                           # Light/Dark theme manager
│   └── ui/                              # Settings bottom sheet, dialogs, focus reticle
└── res/
    ├── layout/                          # Main activity + bottom sheet + dialogs
    ├── values/                          # English strings, colors, themes
    ├── values-it/                       # Italian strings
    ├── values-night/                    # Dark-theme colors
    └── drawable/                        # Vector icons
```

---

## Notes on device compatibility

Because the app drives two cameras at the same time and uses the hardware encoder directly, behavior varies from device to device. Supported resolutions, frame rates and audio settings depend on the device's hardware. On some phones the dual-camera combination may not work, the preview may freeze, the recording may fail, or the audio may be missing. There are also hardware limits (number of cameras that can run concurrently, max resolution per camera, max audio sample rate) that the app cannot bypass. If something does not work as expected, try changing the front/rear camera, the resolution or the FPS — the device-compatibility alert that appears on first launch explains this in more detail.


---

## License

Copyright (C) 2026 Luigi De Paola

Dual Camera Recorder is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License v3.0 (GPL-3.0).

</details>

<details>
<summary><b>IT Italiano</b></summary>

<p align="center">
  <img src="readme-images/icon.png" width="128" height="128" alt="Icona Dual Camera Recorder">
</p>

<h1 align="center">Dual Camera Recorder</h1>

<p align="center">
  Un'applicazione Android offline e standalone che registra video dalla <b>fotocamera anteriore e posteriore contemporaneamente</b> in due file MP4 separati, con una traccia audio sincronizzata catturata dal microfono del dispositivo.
</p>

L'app è costruita attorno all'**API Camera2** e a **`MediaCodec` + `MediaMuxer`** (due encoder H.264 e un encoder AAC stereo condiviso). Durante la registrazione gira un servizio in foreground, così la registrazione non viene interrotta quando l'activity passa in background o lo schermo si spegne.

---

## Schermate

<div align="center">

<table align="center">
<tr>
<td align="center"><a href="readme-images/main.png"><img src="readme-images/main.png" width="320" alt="Schermata principale"></a></td>
<td align="center"><a href="readme-images/preview-and-controls.png"><img src="readme-images/preview-and-controls.png" width="320" alt="Anteprima e controlli manuali"></a></td>
</tr>
<tr>
<td align="center">Schermata principale: scelta fotocamere e anteprima live di entrambe</td>
<td align="center">Zoom, Registra, misuratore audio e controlli manuali per anteriore e posteriore</td>
</tr>
<tr>
<td align="center"><a href="readme-images/video-audio-quality.png"><img src="readme-images/video-audio-quality.png" width="320" alt="Qualità video e audio"></a></td>
<td align="center"><a href="readme-images/fullscreen-preview.png"><img src="readme-images/fullscreen-preview.png" width="320" alt="Anteprima a schermo intero"></a></td>
</tr>
<tr>
<td align="center">Risoluzione fotocamera posteriore, FPS, bitrate e impostazioni audio</td>
<td align="center">Anteprima a schermo intero con fotocamere anteriore e posteriore</td>
</tr>
</table>

---

</div>

## Funzionalità principali

### Registrazione simultanea da due fotocamere
- Anteprima live di entrambe le fotocamere affiancate (verticale) o sovrapposte (orizzontale).
- Premendo **Registra** le fotocamere già aperte ricevono una nuova sessione con l'encoder H.264 di ciascuna: i due file MP4 in `Movies/DualCameraRecording/<timestamp>/` partono dallo stesso istante e finiscono insieme.
- Molti telefoni non possono usare tutte le coppie anteriore + posteriore insieme (conflitti dichiarati dall'hardware o configurazioni rifiutate dall'HAL). Una coppia che non funziona viene riconosciuta, memorizzata e segnata nelle tendine come "non utilizzabile con l'altra fotocamera"; la fotocamera anteriore resta attiva da sola e, all'avvio, viene proposta una coppia compatibile.
- Da Android 11 l'app legge le coppie di fotocamere che il telefono dichiara di poter usare insieme e all'avvio ne sceglie una. Ogni fotocamera usa al massimo due stream (l'anteprima normale e quella a tutto schermo condividono un solo stream, al massimo 720p, più l'encoder durante la registrazione): è la combinazione che Android garantisce per due fotocamere insieme. Su una coppia dichiarata le cui risoluzioni scelte non possono funzionare insieme, la risoluzione di registrazione viene abbassata automaticamente (fino a 1920x1440) e un messaggio lo segnala. Vengono memorizzati solo i veri conflitti tra fotocamere (non una fotocamera occupata da un'altra app o un permesso mancante); **Ripristina fotocamere** ritenta anche una coppia segnata come non funzionante.
- Le anteprime si usano come nell'app fotocamera: un tocco mette a fuoco in quel punto (convertito in coordinate del sensore: rotazione, specchio della frontale, zoom, inquadratura 4:3/16:9), il pizzico con due dita ingrandisce o rimpicciolisce (gli slider dello zoom si aggiornano). Il pizzico non avvia mai la messa a fuoco.

### Impostazioni video per singola fotocamera
Ogni fotocamera può essere configurata in modo indipendente:
- **Risoluzione** — preset 4:3 da 640x480 a 4032x3024, oppure preset 16:9 da 640x360 a 3840x2160 (4K) con la spunta **Inquadratura 16:9** della fotocamera. Ogni fotocamera ha la sua spunta, quindi una può registrare in 4:3 e l'altra in 16:9; l'anteprima di ciascuna passa alla stessa inquadratura. La spunta indica 16:9 / 4:3 in orizzontale e 9:16 / 3:4 in verticale. Ogni formato ricorda la propria risoluzione per ciascuna fotocamera. In verticale le dimensioni sono invertite. Sono elencati solo quelli supportati dalla fotocamera selezionata e dall'encoder.
- **Frame rate (FPS)** — l'elenco viene letto dalla fotocamera selezionata: sono elencati solo i frame rate che può mantenere costanti alla risoluzione scelta; il valore viene imposto al sensore e il file è a frame rate costante. Alcune fotocamere sono un po' più veloci del valore scelto (ad esempio 30,2 fps): l'app fa loro saltare un fotogramma ogni tanto, così il video resta sincronizzato con l'audio (con l'app in background i fotogrammi in più vengono invece tenuti, leggermente fuori dalla griglia costante ma sempre sincronizzati).
- **Bitrate** — l'encoder lavora in CBR e il flusso viene completato con filler data H.264 quando la scena è troppo semplice, quindi il bitrate del file corrisponde a quello scelto. "Auto" è calcolato da risoluzione e FPS ed è mostrato nell'etichetta. I preset arrivano a 500 Mbps, ma sono elencati solo i valori fino al massimo dell'encoder (100 Mbps sul telefono di prova). Alle risoluzioni più alte l'encoder può non reggere in tempo reale i bitrate più alti e il frame rate scende (telefono di prova: 2592x1944 a 30 fps regge 60 Mbps, non 80–100).

### Controlli manuali delle fotocamere (indipendenti per fotocamera)
- **Messa a fuoco manuale** (solo sulle fotocamere che possono mettere a fuoco; sugli obiettivi a fuoco fisso la spunta è attenuata e lo indica) con seekbar per la distanza di fuoco (copre l'intero intervallo della lente, da infinito alla distanza minima) e pulsanti ±; il tap-to-focus riapplica la distanza corrente quando la messa a fuoco manuale è attiva. È disabilitata sulle fotocamere a fuoco fisso.
- **ISO manuale** e **tempo di esposizione** tramite spinner (separati per anteriore e posteriore).
- Controllo del **flash / torcia** sulla fotocamera posteriore, utilizzabile insieme al tap-to-focus (lo stato della torcia è in ogni richiesta alla fotocamera, comprese quelle di messa a fuoco), con gestione corretta delle fotocamere logiche multi-camera (la torcia viene instradata sulla sotto-fotocamera fisica che possiede il flash).

### Acquisizione e misurazione audio
- L'audio viene catturato **una sola volta in stereo** (la stessa cattura dei misuratori) e codificato in **AAC-LC stereo**; la stessa traccia viene scritta in entrambi i file MP4.
- Bitrate AAC e frequenza di campionamento configurabili: sono elencati solo i bitrate che l'AAC può davvero produrre alla frequenza scelta.
- Un misuratore audio live è sempre attivo (quando il permesso del microfono è concesso), con due stili visivi:
  - **Digitale (DAW)**
  - **Analogico (stile tape)**
- Il misuratore è presente sia nell'activity principale sia nell'overlay fullscreen, con un canale per fotocamera.

### Esperienza utente
- Modalità **anteprima a tutto schermo** con le due fotocamere affiancate, un interruttore per nascondere i controlli e un pulsante Indietro per tornare alla vista principale.
- Interruttore di orientamento **Verticale / Orizzontale**.
- Tema **Chiaro / Scuro**.
- Lingua **Italiano / Inglese**.
- Un **avviso di compatibilità del dispositivo** viene mostrato al primo avvio e può essere chiuso definitivamente tramite una checkbox "Non mostrare più".
- Risoluzione, FPS, bitrate, impostazioni audio, tema, lingua e stile del misuratore sono salvati (SharedPreferences) e ripristinati tra un avvio e l'altro; la scelta delle fotocamere non viene salvata.
- Il pulsante Indietro e le conferme di uscita evitano interruzioni accidentali; durante una registrazione il pulsante Indietro è bloccato, i controlli di orientamento sono disabilitati e tema e lingua non si possono cambiare.

### Affidabilità
- Durante la registrazione un servizio in foreground (tipo `camera | microphone`) mantiene attive fotocamere e microfono quando l'activity non è visibile, e lo schermo resta acceso. Senza registrazione, fotocamere e microfono vengono rilasciati in background e riaperti al ritorno.
- Protezioni di rientranza attorno all'avvio/arresto delle fotocamere evitano che i listener di `SurfaceTexture` e di global-layout entrino in gara e provochino `ERROR_CAMERA_IN_USE`.
- I cambi fotocamera pendenti vengono accodati e applicati al termine dell'avvio in corso.
- La registrazione parte quando entrambe le fotocamere forniscono fotogrammi: i due file iniziano dallo stesso istante (stessa linea temporale e stessa traccia audio). Se una fotocamera non parte, l'altra registra comunque e l'utente viene avvisato; se non parte nessuna, l'interfaccia torna allo stato normale con un messaggio d'errore.

---

## Output

Ogni registrazione crea una cartella nella directory `Movies/DualCameraRecording/` del dispositivo:

```
Movies/DualCameraRecording/
  2025_09_01_14_22_08/
    front.mp4
    rear.mp4
```

I due file contengono la stessa traccia audio AAC stereo, codificata una sola volta dalla stessa cattura del microfono.

---

## Requisiti

- **Android 8.0 (API 26)** o successivo
- Un dispositivo con **almeno due fotocamere fisiche** (anteriore e posteriore)
- Un microfono (quello integrato è sufficiente)
- Permessi richiesti a runtime:
  - `CAMERA`
  - `RECORD_AUDIO`
  - `POST_NOTIFICATIONS` (Android 13+)
  - `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` (legacy)

---

## Stack tecnologico

- **Kotlin 2.1.0** con **Coroutines**
- **Android Gradle Plugin 8.7.3**, `compileSdk = 34`, `minSdk = 26`, `targetSdk = 34`
- **Java 17** / **JVM target 17**
- **Camera2 API** per il controllo delle fotocamere
- **`MediaCodec` + `MediaMuxer`** per la codifica (H.264 CBR, AAC-LC stereo)
- **ViewBinding**, Material Components, ConstraintLayout
- **SharedPreferences** per la persistenza delle impostazioni
- **Servizio in foreground** di tipo `camera | microphone`, attivo durante la registrazione

---

## Build

```bash
./gradlew assembleDebug
```

Il build `release` non è firmato di default; configura la tua signing config in `app/build.gradle.kts` prima della pubblicazione.

---

## Struttura del progetto

```
app/src/main/
├── java/com/dualcamerarecording/
│   ├── MainActivity.kt                  # UI, orchestrazione fotocamere, impostazioni
│   ├── MainViewModel.kt
│   ├── DualCameraRecorderApp.kt         # Application: possiede il MicStateStore
│   ├── audio/                           # Acquisizione microfono, gain math, state store
│   ├── camera/                          # Camera2: recorder doppio, controller per fotocamera, capacità
│   ├── data/                            # Repository preferenze (SharedPreferences)
│   ├── locale/                          # Gestore della lingua
│   ├── model/                           # Modelli di configurazione
│   ├── recording/                       # Encoder H.264/AAC, muxer MP4, sessione di registrazione
│   ├── service/                         # Servizio foreground durante la registrazione
│   ├── settings/                        # Store reattivo delle impostazioni fotocamera
│   ├── theme/                           # Gestore del tema Chiaro/Scuro
│   └── ui/                              # Bottom sheet impostazioni, dialog, reticolo di fuoco
└── res/
    ├── layout/                          # Activity principale + bottom sheet + dialog
    ├── values/                          # Stringhe EN, colori, temi
    ├── values-it/                       # Stringhe IT
    ├── values-night/                    # Colori tema scuro
    └── drawable/                        # Icone vettoriali
```

---

## Note sulla compatibilità dei dispositivi

Poiché l'app gestisce due fotocamere contemporaneamente e utilizza direttamente l'encoder hardware, il comportamento varia da dispositivo a dispositivo. Risoluzioni, frame rate e impostazioni audio supportate dipendono dall'hardware del telefono. Su alcuni dispositivi la combinazione dual-camera potrebbe non funzionare, l'anteprima potrebbe bloccarsi, la registrazione potrebbe fallire o l'audio potrebbe mancare. Esistono inoltre limiti hardware (numero di fotocamere eseguibili in contemporanea, risoluzione massima per fotocamera, frequenza di campionamento audio massima) che l'app non può aggirare. Se qualcosa non funziona come previsto, prova a cambiare la fotocamera anteriore/posteriore, la risoluzione o gli FPS — l'avviso di compatibilità del dispositivo che appare al primo avvio lo spiega più nel dettaglio.


---

## Licenza

Copyright (C) 2026 Luigi De Paola

Dual Camera Recorder è software libero: puoi redistribuirlo e/o modificarlo secondo i termini della GNU General Public License v3.0 (GPL-3.0).

</details>
