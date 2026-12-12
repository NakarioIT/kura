# Kura – Koordinering av helseomsorg

Kura er en webapplikasjon for koordinering av helseomsorg, rettet mot to primærgrupper:

- **Voksne barn** som koordinerer omsorg for aldrende eller syke foreldre
- **Pasienter** med komplekse eller kroniske tilstander som trenger oversikt

Applikasjonen samler kalender, medisinske logger, oppgaver, dokumenter og sykdomshistorikk på ett sted – tilgjengelig for hele omsorgsgruppen.

---

## Funksjoner

### Omsorgsgrupper
- Opprett en gruppe rundt en pasient
- Inviter pårørende, koordinatorer og pasienten selv
- Roller: `Pårørende`, `Pasient`, `Koordinator`

### Delt kalender
- Avtaler med kategorier: lege, hjemmesykepleie, fysioterapi, apotek, sykehus
- Påminnelser og oversikt for hele gruppen

### Medisinsk logg
- Registrer medisiner, symptomer og vitalia (blodtrykk, puls, temperatur, vekt, oksygen)
- Loggføring med tidsstempler og alvorlighetsgrad

### Oppgaver
- Tildel oppgaver til gruppemedlemmer
- Prioritet (lav/medium/høy) og status (venter/pågår/ferdig)

### Dokumentlagring
- Last opp resepter, fullmakter, journaler, prøvesvar og henvisninger
- Kategorisert og tilgjengelig for hele gruppen

### Sykdomshistorikk (tidslinje)
- Visuell tidslinje over diagnose, behandling, operasjoner og innleggelser
- Støtter ICD-koder og nøkkelhendelser
- Nyttig som sammendrag til lege eller ny behandler

### Varsler
- Notifikasjoner om nye avtaler, oppgaver, dokumenter og invitasjoner

---

## Teknisk stack

| Lag | Teknologi |
|-----|-----------|
| Frontend | React 19, Vite, Tailwind CSS 4, shadcn/ui |
| Backend | Express 4, tRPC 11 |
| Database | MySQL/TiDB med Drizzle ORM |
| Auth | Manus OAuth |
| Lagring | S3-kompatibel fillagring |
| Testing | Vitest |

---

## Mappestruktur

```
client/
  src/
    pages/        ← Sider (Dashboard, Calendar, MedicalLog, Tasks osv.)
    components/   ← Gjenbrukbare UI-komponenter (shadcn/ui)
    hooks/        ← Custom React hooks
    lib/trpc.ts   ← tRPC-klient
    App.tsx       ← Ruter og layout
drizzle/
  schema.ts       ← Databasetabeller og typer
server/
  db.ts           ← Databasespørringer
  routers.ts      ← tRPC-prosedyrer (API)
  storage.ts      ← Fillagring
shared/           ← Felles typer og konstanter
```

---

## Utvikling

```bash
pnpm install
pnpm dev          # Start utviklingsserver
pnpm db:push      # Kjør databasemigrasjoner
pnpm test         # Kjør tester
pnpm build        # Bygg for produksjon
```

---

## Deployment

Kura er bygget og deployet via **Manus-plattformen**. Miljøvariabler som database, auth og lagring settes automatisk av plattformen. Se Manus-dashbordet for den aktive webadressen.
