# Entscheidungen

Chronologisch, neueste zuerst. Format: Datum, was, warum.

## 2026-12-18 – Projekt-Setup

- **Next.js (App Router) + TypeScript**: erfüllt die Stack-Vorgabe aus AGENTS.md und deckt UI und Serverlogik in einem Projekt ab.
- **Tailwind CSS v4** über `@tailwindcss/postcss`: aktuelle Version, keine separate `tailwind.config` mehr nötig. Vom Auftraggeber bestätigt.
- **Prisma 7 mit SQLite und `@prisma/adapter-better-sqlite3`**: SQLite als lokale Datei laut Vorgabe; Prisma 7 verlangt einen Treiber-Adapter und die Verbindungs-URL in `prisma.config.ts` statt im Schema.
- **Manuelles Gerüst statt `create-next-app`**: der Ordner enthielt bereits Dateien (`AGENTS.md`, `README.md`, `SPEC.md`), die nicht überschrieben werden durften.
- **Grundschrift über `next/font` (Inter + Fraunces)**: erfüllt „Schrift mit Charakter“ aus AGENTS.md. Endgültige Design-Richtung folgt beim ersten Feature.
- **`agentRules: false` und `experimental.agentUpgrade: false`**: Next.js 16 hängt sonst eigene Blöcke an `AGENTS.md` an, was unerwünscht ist.

## 2026-12-18 – Backlog aus SPEC.md geschnitten

- **11 Features in 4 Phasen**: Ableitung aus `SPEC.md` nach den Backlog-Regeln (durchspielbare Abläufe, max. 5 in Phase 1). Ergebnis in `docs/backlog.md`.
