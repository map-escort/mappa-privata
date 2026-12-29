# Mappa Privata

Uno strumento in italiano per oscurare dati privati nelle schermate delle mappe. Funziona anche offline: apri `index.html` in un browser moderno. Non servono installazione, account, librerie esterne o chiavi API.

## Provalo

1. Sulla mappa illustrativa, traccia un rettangolo intorno all’etichetta «Casa» e al punto blu. La mappa è un esempio inventato, non un itinerario.
2. Per usare una schermata tua, premi **Apri immagine** oppure trascina o incolla un PNG, un JPG o un WebP. Aprire un nuovo file sostituisce la sessione precedente.
3. Copri ogni dettaglio sensibile con il dito o il mouse. In alternativa apri **Inserisci un’area da tastiera**: i valori sono in pixel, con origine in alto a sinistra. Per l’esempio prova `x=150`, `y=65`, `larghezza=265`, `altezza=275`.
4. Puoi annullare e ripetere le modifiche con i pulsanti o con Ctrl+Z e Ctrl+Maiusc+Z (⌘ su Mac). Esc interrompe una selezione in corso.
5. Seleziona **Scarica PNG** e controlla `mappa-oscurata.png` prima di condividerla. **Chiudi immagine** riporta alla mappa dimostrativa.

## Limiti e riservatezza

- Immagini fino a 20 MB, 16 milioni di pixel e 8192 pixel per lato, nei limiti della memoria disponibile. Usa immagini statiche. La trasparenza viene composta su bianco.
- L’editor lavora in memoria nel browser. Nessun caricamento del file, telemetria o salvataggio nel browser da parte dell’app. L’apertura della pagina online comporta una normale richiesta al servizio di hosting. Il collegamento esterno si apre solo su scelta del lettore.
- I rettangoli sono opachi. Il browser crea un nuovo PNG dai pixel visibili senza allegare i livelli, il file sorgente o i suoi metadati EXIF. L’originale sul dispositivo non viene modificato.
- Lo strumento non riconosce automaticamente dati personali. Vie, fermate, punti di riferimento e percorsi possono rivelare un luogo anche se il nome è coperto. In caso di dubbio, condividi solo il nome di un punto di incontro pubblico.

## Verifica riproducibile

Con un’immagine di prova a tinta unita di 300 × 190 pixel, imposta un’area con origine (10, 40), larga 40 e alta 55. Riapri la copia in un editor e controlla i pixel: (10, 40) e (49, 94) devono essere `#12333b`, (50, 95) deve avere il colore dell’originale. Per verificare l’elaborazione locale, ripeti la prova a rete disattivata.

## Pubblicazione

Il progetto è statico. Per GitHub Pages seleziona la cartella principale del ramo di pubblicazione in **Settings → Pages**. Non includere screenshot personali nel repository.

Mappa Privata è uno strumento di MAP Escort Italia, catalogo per adulti (18+). Lo strumento non richiede di accedere al catalogo.
