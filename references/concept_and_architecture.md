# Kura – Konsept og arkitektur

## Produktnavn
**Kura**

- **Uttale:** /ˈkʉːrɑ/ (koo-rah)
- **Betyr:** Oppfunnet navn, lett å uttale, ikke et ordbokmord.

---

## Målgruppe

1. **Voksne barn med aldrende eller syke foreldre** – trenger ett sted å koordinere omsorg på tvers av søsken, hjemmesykepleie og leger.
2. **Pasienter med komplekse eller kroniske tilstander** – trenger oversikt over sin egen sykehistorie og løpende behandling.

---

## Kjernekonsept

Kura organiserer omsorg rundt en **omsorgsgruppe** – en pasient med sitt nettverk av pårørende og koordinatorer. Alle i gruppen ser den samme informasjonen og kan bidra etter sin rolle.

### Roller
| Rolle | Norsk | Beskrivelse |
|-------|-------|-------------|
| `family_member` | Pårørende | Kan lese og redigere, kan ikke invitere |
| `patient` | Pasient | Pasienten selv |
| `care_coordinator` | Koordinator | Kan invitere nye medlemmer |

---

## Moduler

### 1. Omsorgsgruppe
- Én gruppe per pasient
- Invitasjonssystem via e-post med token
- Tilgangstyring per rolle (`canEdit`, `canInvite`)

### 2. Delt kalender
- Avtaler med kategorier: `doctor`, `home_care`, `physiotherapy`, `pharmacy`, `hospital`, `other`
- Tidsstempler lagres som UTC Unix-ms i databasen, vises i brukerens tidssone i frontend

### 3. Medisinsk logg
Støtter følgende oppføringer:
- `medication` – medisin med navn, dose og om den ble gitt
- `symptom` – med alvorlighetsgrad
- `vital` – blodtrykk (systolisk/diastolisk), puls, temperatur, vekt, oksygenmetning
- `wellbeing` – generell velvære
- `note` – fritekst

### 4. Oppgaver
- Tildeles til gruppemedlemmer
- Prioritet: `low` / `medium` / `high`
- Status: `pending` → `in_progress` → `done`

### 5. Dokumentlagring
Kategorier: `prescription`, `power_of_attorney`, `medical_report`, `lab_result`, `referral`, `other`
Filer lagres i S3-kompatibel lagring; kun filnøkkel og metadata lagres i databasen.

### 6. Sykdomshistorikk (tidslinje)
Hendelsestyper: `diagnosis`, `treatment`, `surgery`, `hospitalization`, `medication_start`, `medication_stop`, `test_result`, `milestone`, `note`
Støtter ICD-koder og markering av nøkkelhendelser.

### 7. Varsler
Typer: `appointment`, `task_assigned`, `medical_log`, `document`, `invitation`, `general`

---

## Teknisk arkitektur

```
Browser (React 19 + tRPC-klient)
    ↕ HTTPS /api/trpc
Express 4 server (tRPC-ruter)
    ↕
Drizzle ORM → MySQL/TiDB
    ↕
S3-lagring (via server/storage.ts)
```

Autentisering via Manus OAuth (`/api/oauth/callback`). Alle beskyttede API-kall bruker `protectedProcedure` som injiserer `ctx.user`.

---

## Databasetabeller

| Tabell | Formål |
|--------|--------|
| `users` | Brukere (Manus OAuth) |
| `care_groups` | Omsorgsgrupper med pasientinfo |
| `care_group_members` | Gruppemedlemmer med roller |
| `invitations` | Invitasjoner med e-post og token |
| `appointments` | Kalenderavtaler |
| `medical_logs` | Medisinske loggføringer |
| `tasks` | Oppgaver med prioritet og tildeling |
| `documents` | Opplastede dokumenter |
| `timeline_events` | Sykdomshistorikk |
| `notifications` | Varslinger per bruker |
