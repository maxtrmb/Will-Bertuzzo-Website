# Kontaktformular einrichten (EmailJS)

Das Formular auf der Website verschickt Anfragen über [EmailJS](https://www.emailjs.com) — kostenlos bis 200 E-Mails/Monat, ohne eigenen Server. Die Einrichtung dauert ca. 5 Minuten.

## Schritt 1: Konto anlegen

1. Gehe auf https://dashboard.emailjs.com/sign-up
2. Registriere dich (z. B. mit maximilian.von.truembach@web.de) und bestätige die E-Mail.

## Schritt 2: E-Mail-Service verbinden

1. Im Dashboard: **Email Services** → **Add New Service**.
2. Wähle einen Anbieter. Am einfachsten: **EmailJS** (Standard-Service, kein eigenes Postfach nötig). Alternativ kannst du dein web.de-Postfach per SMTP verbinden.
3. Nach dem Anlegen siehst du die **Service ID** (z. B. `service_abc1234`) → notieren.

## Schritt 3: E-Mail-Template anlegen

1. Im Dashboard: **Email Templates** → **Create New Template**.
2. Reiter **Settings**:
   - **To Email:** `maximilian.von.truembach@web.de`
   - **From Name:** `Will&Bertuzzo Website`
   - **Reply To:** `{{email}}` (damit du auf Antworten direkt dem Anfragenden schreibst)
   - **Subject:** `🌱 Neue Anfrage von {{name}} — {{thema}}`
3. Reiter **Design** (Content): Klicke auf **"</>"** (Code-Editor / "Edit Content" → Code) und füge den **kompletten Inhalt der Datei `email-template.html`** ein. Damit sieht die eingehende E-Mail aus wie die Website (grünes Design, Logo, Antwort-Button).
4. Speichern. Die **Template ID** (z. B. `template_xyz5678`) → notieren.

## Schritt 4: Public Key holen

1. Im Dashboard: **Account** → **General** → **Public Key** (z. B. `Ab3dEfGh_12345`) → notieren.

## Schritt 5: Werte in die Website eintragen

Öffne `index.html` und suche ganz unten im `<script>`-Block nach:

```js
const EMAILJS_PUBLIC_KEY='HIER_PUBLIC_KEY_EINFUEGEN';
const EMAILJS_SERVICE_ID='HIER_SERVICE_ID_EINFUEGEN';
const EMAILJS_TEMPLATE_ID='HIER_TEMPLATE_ID_EINFUEGEN';
```

Trage dort deine drei Werte ein. Fertig.

## Schritt 6: Testen

1. Öffne `index.html` im Browser.
2. Fülle das Formular aus, Häkchen bei Datenschutz setzen, absenden.
3. Es erscheint „Danke, …! Deine Anfrage ist unterwegs …" und kurz darauf landet die gestaltete E-Mail in deinem web.de-Postfach (ggf. Spam-Ordner prüfen und Absender als „kein Spam" markieren).

## Formular-Variablen (Referenz)

Das Formular sendet folgende Variablen an das Template:

| Variable      | Inhalt                                      |
| ------------- | ------------------------------------------- |
| `{{name}}`    | Name aus dem Formular                       |
| `{{email}}`   | E-Mail-Adresse des Anfragenden              |
| `{{thema}}`   | Gewählte Projektart (oder „Nicht angegeben") |
| `{{message}}` | Die Nachricht                               |
| `{{datum}}`   | Datum/Uhrzeit der Anfrage (deutsch formatiert) |

## Hinweise

- **Sicherheit:** Der Public Key darf sichtbar im Code stehen — das ist bei EmailJS so vorgesehen. Optional kannst du im EmailJS-Dashboard unter **Account → Security** deine Domain whitelisten, damit niemand den Key auf fremden Seiten missbraucht.
- **Platzhalter:** In `impressum.html` und `datenschutz.html` sind Adresse, USt-ID etc. als `[Platzhalter]` markiert — vor Veröffentlichung durch echte Daten ersetzen.
