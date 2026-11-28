# sp-forsikring-statistikk

Intern nettside der Nav-ansatte kan se hvor mye som er utbetalt i sykepenger per forsikringstype i et valgt tidsrom.

## Hva appen gjør

Brukeren velger et tidsrom og får en tabell med utbetalte summer per forsikringstype. Tabellen kan lastes ned som CSV.

Alle i Nav kan logge inn med Azure AD. Adressen er [sp-forsikring-statistikk.intern.nav.no](https://sp-forsikring-statistikk.intern.nav.no) (dev: [sp-forsikring-statistikk.intern.dev.nav.no](https://sp-forsikring-statistikk.intern.dev.nav.no)).

## Integrasjoner

- **Henter** summene fra [sp-forsikring](https://github.com/navikt/helse-sp-forsikring), på vegne av den innloggede brukeren.

## Kjør lokalt

```bash
pnpm install
```

```bash
pnpm run dev
```

## Test

```bash
pnpm run test
```

## Henvendelser

Internt: Slack [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).

## Kode generert av GitHub Copilot

Dette repoet bruker GitHub Copilot til å generere kode.
