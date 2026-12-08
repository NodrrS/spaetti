# Konzepte: Konten, Kiosk-Handy, Einkaufsliste, Umgebungen

Stand: 8.12.2026. Planung, noch kein Code. Pfade wie `scripts/…`, `supabase/…` oder
`lib/…` in diesen Dateien beziehen sich auf das Repo
[NodrrS/spaetistock](https://github.com/NodrrS/spaetistock), nicht auf dieses hier.

| Datei                                                                  | Inhalt                                                                                        |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [ACCOUNT_CONCEPT.md](ACCOUNT_CONCEPT.md)                               | Basis 10 € / Premium 20 €, Inhaber + Kiosk-Handy, Rechte, geteilte Einkaufsliste, Umzug Brudi |
| [LOVABLE_BRIEF.md](LOVABLE_BRIEF.md)                                   | Projektwissen und Prompts 1–8, um die UI in Lovable neu zu bauen                              |
| [ENVIRONMENTS.md](ENVIRONMENTS.md)                                     | Lokal → Test (Lovable, Test-Supabase) → Produktion, Release-Ablauf                            |
| [bpmn/user-journeys.html](bpmn/user-journeys.html)                     | beide BPMN-Diagramme im Browser ansehen (lädt bpmn-js von unpkg)                              |
| [bpmn/journey-1-onboarding.bpmn](bpmn/journey-1-onboarding.bpmn)       | Inhaber-Anmeldung, Premium-Prüfung, Kiosk-Handy einrichten                                    |
| [bpmn/journey-2-einkaufsliste.bpmn](bpmn/journey-2-einkaufsliste.bpmn) | Kiosk-Handy trägt ein, Inhaber kauft und hakt ab                                              |

Die `.bpmn`-Dateien lassen sich auch in [demo.bpmn.io](https://demo.bpmn.io) oder Camunda
Modeler öffnen.
