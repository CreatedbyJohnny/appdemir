# Architektur

Technischer Aufbau der App für die Praxis Dr. Demir. Fachliche Grundlage ist `SPEC.md`, die Feature-Liste steht in `docs/backlog.md`.

## Stack

| Baustein | Wahl | Version |
|---|---|---|
| Framework | Next.js (App Router, Turbopack) | 16.5.3 |
| Sprache | TypeScript | 6.0.3 |
| UI | React | 19.3.1 |
| Styling | Tailwind CSS (v4, PostCSS-Plugin) | 4.3.5 |
| Datenbank | SQLite (lokale Datei) | – |
| ORM | Prisma | 7.10.1 |
| Treiber | `@prisma/adapter-better-sqlite3` | 7.10.1 |
| Lint | ESLint mit `eslint-config-next` (Flat Config) | 9.39.5 |
| Laufzeit | Node.js | 24 |

## Verzeichnisstruktur

```
app/                 Next.js App Router (Seiten, Layout, globals.css)
lib/prisma.ts        Prisma-Client als Singleton
prisma/
  schema.prisma      Datenmodell (Datasource + Generator)
  migrations/        Prisma-Migrationen (entstehen mit dem ersten Feature)
prisma.config.ts     Prisma-Konfiguration (Schema-Pfad, Migrations, Datasource-URL)
generated/prisma/    generierter Prisma-Client (nicht eingecheckt)
docs/                SPEC-Ableitungen: backlog.md, architecture.md, decisions.md
```

## Datenbank

- SQLite als lokale Datei. Pfad über `DATABASE_URL` in `.env` (Vorlage: `.env.example`), Standard `file:./dev.db`.
- Prisma 7 liest die Verbindungs-URL **nicht** mehr aus `schema.prisma`, sondern aus `prisma.config.ts`. Das Schema enthält nur `provider = "sqlite"`.
- Prisma 7 verbindet sich über einen Treiber-Adapter. `lib/prisma.ts` baut den Client mit `PrismaBetterSqlite3` und hält ihn als Singleton (Hot-Reload in der Entwicklung).
- Der generierte Client liegt unter `generated/prisma` und wird **nicht** eingecheckt.
- Datenmodell-Änderungen laufen immer über `npx prisma migrate dev --name <name>`. Die Modelle entstehen mit dem ersten Feature (F-001).

## Umgebungsvariablen

- `DATABASE_URL` – Pfad zur SQLite-Datei. Lokal `file:./dev.db`.
- `.env` ist in `.gitignore`, `.env.example` dient als Vorlage. Keine Schlüssel oder echten Personendaten ins Repo.

## Skripte

- `npm run dev` – Entwicklungsserver unter http://localhost:3000
- `npm run build` – Produktions-Build
- `npm run start` – Build starten
- `npm run lint` – ESLint

## Konventionen

- Kein `create-next-app`-Ballast; das Gerüst ist bewusst schlank gehalten.
- Business Rules aus `SPEC.md` bekommen je mindestens einen Test (siehe AGENTS.md).
- Die Design-Richtung (Farben, Schriften, Komponenten) wird beim ersten Feature in `docs/decisions.md` festgelegt und dann durchgehalten.

## Hinweis zu Next.js 16

`next.config.ts` setzt `agentRules: false` und `experimental.agentUpgrade: false`. Damit hängt Next beim Start keine eigenen Abschnitte an `AGENTS.md` an.
