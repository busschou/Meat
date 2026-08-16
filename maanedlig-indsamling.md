# Månedlig prisindsamling

Dette er prompten til den skemalagte opgave. Kopiér hele teksten nedenfor ind,
når du opretter opgaven i Claude Code Desktop.

---

Kør den månedlige prisindsamling for græsfodret oksekød.

1. Læs `CLAUDE.md` og følg reglerne deri. De går forud for alt i denne prompt.
2. Læs `kilder.csv`. Behandl kun rækker med `status = aktiv`, og tag dem i
   rækkefølgen høj → mellem → lav prioritet.
3. Spring rækker over med `leverer_til_dk = nej`, medmindre de har ændret
   leveringsområde. Tjek det kun én gang i kvartalet, ikke hver måned.
4. For hver sælger: find alle oksekødsprodukter, klassificér fodring efter
   reglerne, og beregn kilopris inkl. fragt for en 5 kg-ordre.
5. Skriv `data/priser-ÅÅÅÅ-MM-DD.csv` og kopiér til `data/priser-seneste.csv`.
6. Sammenlign med forrige kørsel:
   `git diff HEAD~1 -- data/priser-seneste.csv`
7. Commit resultatet.
8. Skriv til sidst en kort rapport i chatten — ikke som fil.

Rapporten skal indeholde, i denne rækkefølge:

- Ændringer der opfylder kriterierne i CLAUDE.md afsnit 6. Ingen? Skriv én
  linje om at der intet er sket, og stop her.
- Sælgere du ikke kunne læse (side nede, ny struktur, adgang blokeret)
- Produkter hvor du måtte lade kilopris stå tom, og hvorfor
- Foreslåede rettelser til `kilder.csv` — men ret den ikke selv uden at spørge

Hold rapporten under 20 linjer. Ingen tabeller med alle priser — de står i
CSV-filen.

---

## Ekstra opgave — kun i januar, april, juli og oktober

Tilføj dette til prompten fire gange om året:

> Brug desuden 15 minutter på at lede efter sælgere, der ikke står i
> `kilder.csv`. Søg på både danske og engelske termer: "100% græsfodret
> oksekød levering", "ingen slutfedning oksekød", "grass finished beef ships
> to Denmark", "grasgevoerd rundvlees bezorging EU". Foreslå fund som nye
> rækker — tilføj dem ikke selv.
>
> Genbesøg samtidig rækkerne med `leverer_til_dk = nej` og `skal_verificeres`
> og afklar deres faktiske leveringsområde.

---

## Førstegangskørsel

Første gang findes der ingen historik at diffe mod. Brug denne prompt i
stedet — kør den manuelt, ikke skemalagt, så du kan følge med:

> Læs `CLAUDE.md` og `kilder.csv`. Start med de fem sælgere med
> `prioritet = høj` og `leverer_til_dk = bekraeftet`. Byg baseline-CSV'en for
> dem alene.
>
> Vis mig de første 10 rækker og stop. Jeg vil se på klassificeringen og
> vægtgætterierne, før du kører resten. Særligt: kontrollér at du ikke har
> sat `100_graes` uden et citat i `belaeg`.

Lad være med at sætte det hele på skema, før du har set på den første batch
med egne øjne. Klassificeringsfejl, der bliver siddende, forurener hele
historikken bagud.
