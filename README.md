# RimbUP 🔔🎙️

**RimbUP** is the voice reminder that asks **you** what **you** want to remember.
"Hai chiuso il gas?" — "Did you take out the trash?" — "Have you picked up the kids?"
You record your own question in your own voice, and RimbUP rings at your chosen
times until you confirm you've done it.

Fully offline. No ads. No tracking. No data ever leaves your device.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Android-8.0%2B-green.svg)](#)

---

## 🇬🇧 English

### What is it?
A dead-simple daily reminder — with a twist: **you record the message yourself**.
Set one or more times of day, record your question ("Did you lock the door?",
"Did you water the plants?", anything you tend to forget), and RimbUP will ring
with *your voice* asking it. It keeps repeating until you tap "Done".
No message recorded? A system voice asks the default question.

### Features
- ⏰ **Reminders with your schedule** — add as many times as you need;
  3 quick taps on a time to remove it
- 🗓️ **Days of the week per time** — M T W T F S S next to each reminder:
  green = rings that day, red = off. Tap a letter to toggle it.
- 🎙️ **Your own voice per time** — tap 🎙️ to record the message for that time,
  tap again to stop
- 🔊 **Replay instantly** — tap 🔊 to listen back a time's own message,
  ▶ for the global one
- 🔁 **Persistent** — repeats every 30 seconds until you confirm, then stops for the day
- 🔒 **Full-screen alarm** — rings even with the screen off / phone locked
- 🔄 **Survives reboots** — reminders are automatically rescheduled after restart
- 🛡️ **Privacy-first** — no internet permission, no analytics, no ads,
  no external dependencies

### Ideas for your reminder
- "Hai chiuso il gas?" *(Did you turn off the gas?)*
- "Hai buttato l'immondizia?" *(Did you take out the trash?)*
- "Vai a prendere il pupo all'asilo!" *(Time to pick up the kid!)*
- Anything you keep forgetting — you decide!

### Important notes
- ⚠️ **RimbUP is a reminder, not a safety device.** It may not ring on some
  phones with very aggressive battery management (some Xiaomi, Huawei, Infinix…).
  Set RimbUP to "Not optimized" in battery settings when asked. Do not rely on
  it for medication, gas, security or anything truly critical.
- 🎤 The optional voice answer ("Yes" / "No") is handled by the device's
  speech recognition service (typically Google's). RimbUP itself transmits
  nothing; consult your device provider for how that service handles audio.
- 🔋 On first launch, RimbUP asks for a battery-optimization exemption so
  alarms fire with the screen off.

### Privacy
RimbUP collects, sends and shares no data whatsoever. Everything you create
stays on your device, and the app does not even have the `INTERNET`
permission — you can verify it yourself in
[`AndroidManifest.xml`](app/src/main/AndroidManifest.xml).
See the [Privacy Policy](PRIVACY.md).

### Download
Grab the latest APK from [Releases](../../releases).

> The `.aab` file in each release is the Play Store bundle; Android users should
> download and install the `.apk` instead.

### Build from source
Requirements: JDK 17, Android SDK (API 36), Gradle 8.11+.

```bash
git clone https://github.com/[USERNAME]/RimbUP.git
cd RimbUP
./gradlew assembleDebug
```

---

## 🇮🇹 Italiano

### Cos'è?
Un promemoria quotidiano semplicissimo — con una differenza: **il messaggio lo
registri tu**. Imposti uno o più orari, registri la tua domanda ("Ho chiuso
il gas?", "Ho innaffiato le piante?", qualunque cosa tendi a dimenticare) e
RimbUP suona con *la tua voce* che la ripete, finché non confermi di avercela
fatta. Nessun messaggio registrato? Una voce di sistema fa la domanda predefinita.

### Funzionalità
- ⏰ **Promemoria a programma** — aggiungi quanti orari vuoi;
  3 tocchi rapidi su un orario per eliminarlo
- 🗓️ **Giorni della settimana per orario** — M T W T F S S accanto a ogni
  promemoria: verde = suona quel giorno, rosso = no. Tocca una lettera per
  attivarla o disattivarla.
- 🎙️ **La tua voce per ogni orario** — tocca 🎙️ per registrare il messaggio
  di quell'orario, tocca di nuovo per fermare
- 🔊 **Riascolto immediato** — tocca 🔊 per riascoltare il messaggio di un
  orario, ▶ per quello globale
- 🔁 **Persistente** — ripete ogni 30 secondi finché non confermi, poi tace
  fino al giorno dopo
- 🔒 **Allarme a schermo intero** — suona anche a schermo spento / telefono bloccato
- 🔄 **Sopravvive ai riavvii** — i promemoria vengono ripristinati dopo il restart
- 🛡️ **Privacy al primo posto** — niente permesso Internet, niente analytics,
  niente pubblicità, nessuna dipendenza esterna

### Note importanti
- ⚠️ **RimbUP è un promemoria, non un dispositivo di sicurezza.** Su alcuni
  telefoni con gestione batteria molto aggressiva (alcuni Xiaomi, Huawei,
  Infinix…) l'allarme potrebbe non suonare. Imposta RimbUP su "Non ottimizzare"
  nelle impostazioni batteria quando richiesto. Non affidargli farmaci, gas,
  sicurezza o altro di veramente critico.
- 🎤 La risposta vocale opzionale ("Sì" / "No") è gestita dal servizio di
  riconoscimento vocale del dispositivo (tipicamente Google). RimbUP non
  trasmette nulla; per il trattamento dell'audio vale l'informativa del
  fornitore del servizio del tuo dispositivo.
- 🔋 Al primo avvio RimbUP chiede l'esenzione dall'ottimizzazione batteria
  perché le sveglie suonino a schermo spento.

### Privacy
RimbUP non raccoglie, non invia e non condivide alcun dato. Tutto ciò che
crei resta sul tuo dispositivo, e l'app non possiede nemmeno il permesso
`INTERNET` — puoi verificarlo tu stesso in
[`AndroidManifest.xml`](app/src/main/AndroidManifest.xml).
Vedi l'[Informativa sulla privacy](PRIVACY.md).

### Download
Scarica l'APK più recente dalle [Releases](../../releases).

> Il file `.aab` in ogni release è il bundle per Play Store; gli utenti Android
> devono scaricare e installare l'`.apk`.

### Compilare dai sorgenti
Requisiti: JDK 17, Android SDK (API 36), Gradle 8.11+.

```bash
git clone https://github.com/[USERNAME]/RimbUP.git
cd RimbUP
./gradlew assembleDebug
```

---

## License / Licenza

Apache License 2.0 — see [LICENSE](LICENSE).
