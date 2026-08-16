# Kom i gang

Du har ikke prøvet det her før, så her er hele vejen fra ingenting til en
kørende agent. Regn med en time første gang.

## Hvad de fire filer gør

| Fil | Rolle |
|---|---|
| `CLAUDE.md` | Reglerne. Claude Code læser den automatisk hver eneste gang. |
| `kilder.csv` | Listen over butikker. Din at redigere. |
| `prompts/maanedlig-indsamling.md` | Selve opgaven, du skemalægger. |
| `data/` | Hvor priserne havner. Tom indtil første kørsel. |

`CLAUDE.md` er den vigtige. Filnavnet er ikke tilfældigt — Claude Code leder
efter netop det navn i projektmappen og læser det som fast kontekst. Det er
derfor agenten kan klassificere ens hver gang uden at du gentager dig selv.

## Trin 1 — læg mappen et fast sted

Fx `~/Dokumenter/koedagent`. Flyt den ikke bagefter.

## Trin 2 — gør mappen til et git-repo

Åbn en terminal i mappen:

    git init
    git add .
    git commit -m "Projektopsætning"

Det er hele databasen. Hver kørsel bliver et commit, og `git log` er din
prishistorik. Du behøver ikke lære git — bed Claude Code om at køre
kommandoerne.

Vil du have det på GitHub som backup, så lav repoet **privat**.

## Trin 3 — start Claude Code i mappen

    cd ~/Dokumenter/koedagent
    claude

Bed den om at læse `CLAUDE.md` og `kilder.csv` og fortælle dig, hvad den har
forstået. Det tager to minutter og afslører misforståelser, før de bliver til
data.

## Trin 4 — kør den første batch manuelt

Brug afsnittet "Førstegangskørsel" nederst i
`prompts/maanedlig-indsamling.md`.

**Spring ikke det her over.** Kig de første ti rækker igennem selv. Du leder
efter to fejltyper:

- `100_graes` sat uden citat i `belaeg` — for løs klassificering
- Vægt, der er gættet ud fra ingenting — det ødelægger kiloprisen

Retter du reglerne nu, gælder rettelsen alle fremtidige kørsler. Retter du dem
om et halvt år, står du med seks måneders skæve data.

## Trin 5 — sæt den på skema

Når batchen ser rigtig ud, så sig til Claude Code Desktop i almindeligt sprog:

> Opret en skemalagt opgave, der kører den første mandag i måneden kl. 8, med
> prompten fra prompts/maanedlig-indsamling.md

Vælg Desktop-opgaver frem for cloud, da agenten skal skrive til filer på din
egen maskine. Desktop tjekker skemaet, mens appen er åben — så vælg et
tidspunkt, hvor computeren plejer at være tændt.

## Trin 6 — bagefter

Lad den køre to-tre måneder, før du bygger mere. Så ved du, hvor tit priserne
faktisk rykker sig, og om månedligt er for tit eller for sjældent.

---

## Ting der kommer til at gå galt

**Butikker ændrer deres sider.** Det er den normale fejl. Agenten opdager det
selv, fordi den ikke kan finde priser, og skriver det i rapporten. Den skal
ikke fikses med kode — den bliver fikset ved, at agenten læser siden på ny.
Det er hele fordelen ved en agent frem for en scraper.

**Kilopriser kan mangle.** Mange danske gårde sælger i kasser eller "pr. bøf"
uden gramangivelse. Reglerne siger, at feltet så skal stå tomt. Det er
meningen. En tom celle kan du arbejde med; et gæt kan du ikke.

**Forbrug.** Hver kørsel starter en fuld Claude Code-session og tæller mod dine
limits. Én gang om måneden over ~15 butikker er beskedent. Dagligt ville være
spild — priserne på det her marked rykker sig ikke i den takt.

**EU-sælgerne er usikre.** Fem rækker i `kilder.csv` står som
`skal_verificeres`. De fleste gårde sender kun indenlands, fordi kølekæden er
dyr. Bed agenten afklare leveringsområde, før du bruger tid på deres priser.
Det er ikke usandsynligt, at kun én eller to reelt kan nå Danmark.

**Fragt kan æde gevinsten.** Derfor regner reglerne kilopris ved en 5 kg-ordre
inkl. fragt. Et irsk tilbud, der ser 30% billigere ud pr. kilo, kan sagtens
ende dyrere end gården i Jylland, når kølekuréren er betalt.

## Hvis du vil udvide senere

Nogle idéer, i den rækkefølge jeg ville tage dem:

1. **Lagervarsling** — hyppigere, men meget lettere kørsel, der kun tjekker om
   udsolgte `100_graes`-varer er tilbage. Det er den mest værdifulde alarm på
   det her marked.
2. **Rapport via e-mail eller Telegram** i stedet for i chatten
3. **Graf over kilopris pr. udskæring** ud fra de daterede CSV-filer
4. **Sæsonmønstre** — flere gårde slagter kun to gange om året, og det slår
   igennem på både pris og udbud
