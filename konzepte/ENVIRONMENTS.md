# Umgebungen: Test mit Lovable, dann Produktion

Ziel: Die UI entsteht in Lovable auf einer Test-Umgebung mit eigener Datenbank. Erst wenn
dort alles stimmt, geht derselbe Stand mit einem Merge auf Produktion. Kein Kunde sieht
halbfertige Arbeit, und Lovable kommt nie an echte Kundendaten.

## Stand heute (8.12.2026)

| Was         | Heute                                                           | Problem                                                                      |
| ----------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Supabase    | ein Projekt `spaetistock` (`msphtufpfucgcyclbnnn`), Free-Plan   | **pausiert** (Free pausiert nach Inaktivität), für zahlende Kunden untragbar |
| Playground  | spaetistock.pages.dev, Build aus `dist-playground/`             | spricht mit **derselben** Datenbank wie die Kunden                           |
| Kunden-App  | app.spaeti.help (Pages `spaetihelp`), `npm run deploy` von main | Direkt-Upload mit wrangler, kein Git-Deploy                                  |
| Brudi Späti | Pages `brudispaeti`, Branch `brudi-kostenlos`, ohne Konten      | bleibt so bis zur Umstellung vor Ort                                         |
| Code        | Expo/React Native Web (dieses Repo)                             | Lovable baut Vite + React + shadcn, nicht Expo                               |

## Zielbild: drei Stufen

```
 Lokal                      Test                                  Produktion
 ─────                      ────                                  ──────────
 supabase start             Lovable  ⇄  GitHub: main              GitHub: production
 (Mailpit, Turnstile-       Cloudflare Pages Vorschau "main"      Cloudflare Pages Produktion
  Testschlüssel)            → test.spaeti.help                    → app.spaeti.help
                            Supabase gjkfzyfplbqctgiivvts          Supabase "spaetistock" (prod)
                            Testladen „Späti Murat“ + Kiosk-Handy echte Läden
```

| Stufe      | Frontend                              | Datenbank                 | Wer schreibt                          |
| ---------- | ------------------------------------- | ------------------------- | ------------------------------------- |
| Lokal      | `npm run dev`, localhost:8081         | `supabase start` (Docker) | du, Claude                            |
| Test       | test.spaeti.help (Branch `main`)      | Test-Supabase             | Lovable, du, Claude                   |
| Produktion | app.spaeti.help (Branch `production`) | `spaetistock` (prod)      | niemand direkt, nur der Release-Merge |

## Bausteine

### 1. GitHub: ein Repo für die neue UI

- Lovable legt das Repo selbst an (GitHub-Verbindung im Lovable-Projekt), z. B.
  `NodrrS/spaetihelp-app`. Lovable synchronisiert in beide Richtungen mit **`main`**.
- `main` = Test. Alles, was Lovable macht, landet sofort dort.
- `production` = Produktion. Geschützter Branch: nur per Pull Request von `main`, kein
  direkter Push, auch nicht von Lovable.
- Der Ordner `supabase/` (Migrationen, `config.toml`, Mail-Vorlagen) zieht aus diesem Repo
  in das neue um, damit Datenbank und UI im selben Release gehen.

### 2. Cloudflare Pages: ein Git-Projekt für beide Stufen

- Neues Pages-Projekt `spaetihelp-web`, mit dem GitHub-Repo verbunden (das alte `spaetihelp`
  ist Direkt-Upload und lässt sich nicht auf Git umstellen).
- Produktions-Branch: `production`. Vorschau-Branch: `main`, mit eigener Domain
  `test.spaeti.help`.
- Umgebungsvariablen getrennt je Umgebung:

  | Variable                  | Vorschau (`main`)                       | Produktion (`production`) |
  | ------------------------- | --------------------------------------- | ------------------------- |
  | `VITE_SUPABASE_URL`       | URL von Test-Supabase                   | URL von `spaetistock`     |
  | `VITE_SUPABASE_KEY`       | Publishable Key test                    | Publishable Key prod      |
  | `VITE_TURNSTILE_SITE_KEY` | Test-Widget                             | Prod-Widget               |
  | `VITE_ENV_LABEL`          | `TEST` (Banner + App-Name „Späti TEST“) | leer                      |

- Umzug der Domain: app.spaeti.help bleibt auf `spaetihelp`, bis die neue UI dort einmal
  komplett abgenommen ist. Dann Domain im Dashboard auf `spaetihelp-web` umhängen; das alte
  Projekt bleibt als Rückfall stehen.

### 3. Supabase: eigenes Test-Projekt (steht, seit 8.12.2026)

| Feld            | Wert                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------- |
| Projekt         | „spätistock“, Ref `gjkfzyfplbqctgiivvts`, eu-west-1, eigene Supabase-Org                     |
| URL             | `https://gjkfzyfplbqctgiivvts.supabase.co`                                                   |
| Publishable Key | `sb_publishable_mDU7hgBwJB_bXcKtkpSHjg_gF94CKBc` (öffentlich, gehört in den Client)          |
| Stand           | alle 7 Migrationen aus `supabase/migrations/` (Stand Branch `testversion`, inkl. Trial)      |
| Einspielen      | `npm run db:test` (Migrationen + Auth), `npm run db:test -- db`, `npm run db:test -- config` |

`scripts/supabase-test.sh` arbeitet in `.supabase-test/` mit einer Kopie von `supabase/`.
Die Verknüpfung des Repos zeigt weiter auf Prod, `npm run db:push-config` geht also nie
versehentlich an Test, und `npm run db:test` nie an Prod (das Skript bricht bei der
Prod-Ref ab).

Unterschiede zu Prod (setzt das Skript selbst):

- `site_url = https://spaetistock.pages.dev`; Redirects: `*.lovable.app`,
  `*.lovableproject.com`, spaetistock.pages.dev mit Vorschauen, localhost 8080/8081/8090.
  Kommt `test.spaeti.help` dazu, im Skript ergänzen.
- Turnstile mit dem offiziellen **Test-Secret**: Jedes Token gilt. Die App muss trotzdem
  eins schicken; im Lovable-Frontend dafür den Test-Site-Key `1x00000000000000000000AA`
  nehmen, weil Lovable-Vorschauadressen in keinem echten Widget stehen.
- Mails über Resend wie Prod, Absender „SpätiHelp TEST“, Betreff beginnt mit „[TEST]“.
- Geprüft am 8.12.: anonyme Anmeldung nur mit Captcha-Token, `check_invite` antwortet,
  ein Fremder sieht keine Läden, direktes Schreiben in Tabellen wird abgelehnt.

Regeln:

- Lovable bekommt **nur** dieses Projekt. Prod-Schlüssel stehen nirgends in Lovable.
- Schema-Änderungen nur als Migration in `supabase/migrations/`, dann `npm run db:test`.
  Nie im Dashboard von Hand, sonst fehlen sie beim Release auf Prod.
- **Nie** Kundendaten aus Prod kopieren. Testladen über die App anlegen (Inhaber mit
  eigener Mail, Kiosk-Handy per Einladungscode).

Prod (`msphtufpfucgcyclbnnn`) ist davon unberührt und weiter **pausiert**. Entscheidung:
Pro-Plan für die Prod-Org (25 $/Monat), damit Prod nie mehr pausiert. Das Upgrade machst
du im Supabase-Dashboard (Organization → Billing); danach das Projekt wieder starten.

## Ablauf: von Lovable bis Produktion

1. **Bauen in Lovable.** Jede Änderung geht nach `main` → Cloudflare baut
   test.spaeti.help in 1–2 Minuten neu. Erst mit dem Mock-`ShopApi` aus
   `LOVABLE_BRIEF.md`, später gegen Test-Supabase.
2. **Datenbank-Änderungen nur als Migration.** Neue Tabelle oder RPC (z. B.
   `shopping_items`) = neue Datei in `supabase/migrations/`, eingecheckt in `main`.
   Lovable darf Migrationen vorschlagen; sie laufen auf Test, wenn sie gemergt sind.
   Nie im Dashboard von Hand ändern, sonst fehlt die Änderung beim Release.
3. **Testen auf test.spaeti.help.** Mit zwei Geräten: dein Handy als Inhaber, ein zweites
   als Kiosk-Handy. Checkliste:
   - Kiosk-Handy sieht keine EK-Preise, keine Auswertung, kein Team.
   - Eintrag vom Kiosk-Handy erscheint in Sekunden auf dem Inhaber-Handy.
   - Offline eintragen, wieder online → kommt an, nichts doppelt.
   - Basis-Laden: „Kiosk-Handy einrichten“ zeigt den Premium-Hinweis, Server lehnt Einladung ab.
4. **Release.** Pull Request `main` → `production`. Eine GitHub Action läuft beim Merge:
   1. `supabase db push` gegen Prod (Zugang als GitHub-Secret `SUPABASE_ACCESS_TOKEN` +
      `SUPABASE_DB_PASSWORD`). Migrationen zuerst, und immer rückwärtskompatibel: die
      alte App muss mit der neuen Datenbank noch laufen.
   2. Danach baut Cloudflare `production` und stellt auf app.spaeti.help um.
   3. Prüfung wie heute in `deploy.mjs`: liefert app.spaeti.help das neue Bundle?
5. **Zurück, wenn etwas schiefgeht.** Frontend: in Cloudflare Pages die vorige
   Produktions-Version mit einem Klick zurückholen. Datenbank: nie zurückrollen, sondern
   mit einer neuen Migration korrigieren (deshalb Schritt 4.1 rückwärtskompatibel).

## Sperren gegen die typischen Fehler

- `production` ist geschützt: kein direkter Push, Merge nur über Pull Request.
- Prod-Schlüssel gibt es nur in Cloudflare (Produktions-Umgebung) und als GitHub-Secret.
- Test sieht anders aus: Banner „TEST“, App-Name „Späti TEST“, andere Akzentfarbe. Wer
  das auf dem Kiosk-Handy sieht, ist auf dem falschen Server.
- Brudi Späti wird von all dem nicht berührt, bis zur Umstellung vor Ort (siehe
  `ACCOUNT_CONCEPT.md`).

## Offene Entscheidungen

| Frage                                                           | Empfehlung                                                                                         |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Ersetzt die Lovable-App (Vite/React) die heutige Expo-App ganz? | Ja, als Web-App/PWA. Offline-Outbox, Service Worker und Sync aus `lib/cloud/` müssen mit umziehen. |
| Supabase Pro jetzt oder mit dem ersten Kunden?                  | Entschieden: Pro für Prod, jetzt (Prod ist bereits pausiert).                                      |
| Domain für Test                                                 | `test.spaeti.help`                                                                                 |
| Wohin mit dem alten Playground spaetistock.pages.dev?           | abschalten, sobald test.spaeti.help läuft                                                          |

## Was als Nächstes konkret passiert (jeweils mit deinem OK, weil es Kosten oder Außenwirkung hat)

1. ~~Test-Supabase anlegen und Migrationen einspielen~~ erledigt (8.12.).
2. Prod-Org auf Pro umstellen (du, im Dashboard), Prod-Projekt wieder starten.
3. Lovable-Projekt anlegen, mit GitHub verbinden (neues Repo), Brief aus `LOVABLE_BRIEF.md`.
4. Cloudflare-Pages-Projekt `spaetihelp-web` mit Git verbinden, `test.spaeti.help` auf `main`.
5. GitHub: Branch `production` schützen, Release-Action mit `supabase db push`.
