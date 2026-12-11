# Il mio calendario

App calendario personale (agenda scura e minimal) collegata a Google Calendar.
Si installa sul telefono Android come un'app vera, con la sua icona.

## 1. Metti l'app online (GitHub Pages)

1. Crea un account su https://github.com
2. Crea un nuovo repository **pubblico** chiamato `calendario`.
3. Clicca **Add file → Upload files** e carica TUTTI i file di questa cartella
   (index.html, manifest.webmanifest, sw.js, README.md e le icone .png).
   Poi **Commit changes**.
4. Vai su **Settings → Pages**. In "Branch" scegli `main` e la cartella `/ (root)`, poi **Save**.
5. Dopo 1–2 minuti l'app sarà su: `https://TUONOME.github.io/calendario/`

## 2. Crea l'ID client Google (una volta sola)

1. Vai su https://console.cloud.google.com e crea un progetto nuovo (es. "Calendario").
2. Menu → **API e servizi → Libreria**: cerca **Google Calendar API** e clicca **Abilita**.
3. **API e servizi → Schermata consenso OAuth** (o "Google Auth Platform"):
   - tipo **Esterno**, nome app "Il mio calendario", la tua email;
   - in **Utenti di test / Pubblico** aggiungi la tua email Gmail.
4. **API e servizi → Credenziali → Crea credenziali → ID client OAuth**:
   - tipo **Applicazione web**;
   - in **Origini JavaScript autorizzate** aggiungi `https://TUONOME.github.io`
     (senza /calendario e senza / finale);
   - clicca **Crea** e copia l'**ID client**.

## 3. Installa sul telefono

1. Apri `https://TUONOME.github.io/calendario/` con **Chrome** su Android.
2. Incolla l'ID client e tocca **Continua**, poi **Accedi con Google**.
   Se compare "Google non ha verificato questa app": **Avanzate → Vai a Il mio calendario**.
3. Menu di Chrome (⋮) → **Installa app** (o "Aggiungi a schermata Home").

## Note

- L'accesso a Google dura circa un'ora: quando scade, l'app ti chiede di toccare
  "Accedi di nuovo" (un tocco, senza ridigitare la password).
- I tuoi dati passano solo tra il telefono e Google.
- Per aggiornare l'app basta ricaricare i file nuovi sul repository.
