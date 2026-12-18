# Backlog

Ableitung aus `SPEC.md`. Ein Feature ist ein Ablauf, den eine Person in der App von Anfang bis Ende durchspielen kann. Datenmodell, Oberfläche, Regeln und Tests gehören jeweils in das Feature.

Phasen nach den Prioritäten aus `SPEC.md`:

- **Phase 1** – v1, erster Tag: Online-Buchung, Identifikation, Sprechzeiten und Abwesenheiten, PVS-Sync, DSGVO
- **Phase 2** – v1, 2–3 Wochen später: Rezept-Workflow
- **Phase 3** – v2: No-Show-Sperre, Erinnerungen mit Einwilligung, Akutslot-Steuerung für die MFA
- **Phase 4** – später: Online-Anamnese

| ID | Name | Phase | Status | BR/Entitäten |
|---|---|---|---|---|
| F-001 | Termin online buchen | 1 | offen | BR1; Patient, Terminart, Termin, Zeitfenster, Mitarbeiter |
| F-002 | Termin in der App absagen | 1 | offen | Termin (Systemlogik: Absagen, kein Verschieben) |
| F-003 | Neupatient anlegen und einladen | 1 | offen | BR1; Patient, Mitarbeiter |
| F-004 | Sprechzeiten und Abwesenheiten pflegen | 1 | offen | Zeitfenster, Mitarbeiter, Terminart (Slot-Logik, Schließtag) |
| F-005 | Termine mit dem PVS synchronisieren | 1 | offen | Termin (Echtzeit-Sync in beide Richtungen) |
| F-006 | Wiederholungsrezept anfragen und Status verfolgen | 2 | offen | BR2; Patient, Wiederholungsrezept, Rezeptanfrage |
| F-007 | Rezeptanfrage freigeben und Abholung verbuchen | 2 | offen | BR2; Rezeptanfrage, Wiederholungsrezept, Mitarbeiter |
| F-008 | No-Show-Verwaltung und Online-Sperre | 3 | offen | BR4; Termin, Patient |
| F-009 | Erinnerungen und Benachrichtigungen nach Einwilligung | 3 | offen | BR3, BR4; Patient, Termin |
| F-010 | Akutsprechstunde für die MFA steuern | 3 | offen | BR5; Terminart, Termin, Mitarbeiter |
| F-011 | Online-Anamnese-Fragebogen | 4 | offen | Terminart.fragebogen, Termin.fragebogen_status, Termin.fragebogen_antworten |
