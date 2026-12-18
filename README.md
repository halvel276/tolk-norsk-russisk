# Tolk norsk ⇄ russisk / ukrainsk

Ein nettapp som tolkar ein samtale mellom norsk og russisk, eller mellom norsk og ukrainsk. Du vel det andre språket øvst i appen. Du trykkjer Start éin gong, og etterpå går samtalen av seg sjølv: norsk tale blir lesen opp på det andre språket, og det andre språket blir lese opp på norsk.

Opne appen: https://halvel276.github.io/tolk-norsk-russisk/

## Modusar

- **Gratis:** bruker talegjenkjenninga i nettlesaren (Chrome, Edge eller Safari; ikkje Vivaldi, Brave eller Opera). Appen byter språk etter kvar replikk. Trykk NO eller RU/UA for å velje språk sjølv.
- **Automatisk:** OpenAI kjenner att språket sjølv. Krev ein OpenAI API-nøkkel, som berre blir lagra i nettlesaren din.

**Bordmodus** deler skjermen i to, med den russiske eller ukrainske halvdelen opp ned, så telefonen kan liggje på bordet mellom dykk.

Mikrofonen fungerer berre over https.

## Nynorsk

All norsk tekst blir skriven på nynorsk som standard. I Automatisk-modus skriv omsetjingsmodellen nynorsk direkte. I Gratis-modus blir bokmål gjort om til nynorsk med [Apertium](https://apertium.org). Du kan slå det av i innstillingane.

## Mann- eller kvinnestemme

I innstillingane vel du stemma til opplesinga: **Automatisk**, **Mann** eller **Kvinne**. Automatisk måler stemmeleiet (grunntonen) til den som snakkar, og les opp med mannsstemme under om lag 165 Hz og kvinnestemme over. Det er ei gjetting som kan ta feil, til dømes for barn eller menn med lys stemme. I Automatisk-modus blir OpenAI-stemmene onyx (mann) og nova (kvinne) brukte; dei kan endrast under Avansert. I Gratis-modus vel appen ei nettlesarstemme med rett kjønn når han kjenner henne att på namnet, og justerer elles tonehøgda. På Android kan ikkje Gratis-modus måle stemmeleiet, fordi telefonen si taleteneste treng mikrofonen åleine; vel då Mann eller Kvinne, eller bruk Automatisk-modus.

## Pause før omsetjing

I innstillingane vel du kor lenge appen ventar etter at du har slutta å snakke, før han omset (0,5–5 sekund, standard 1,5). Byrjar du å snakke igjen før pausen er over, blir det nye lagt til, og alt blir omsett samla. Auk pausen om du blir avbroten midt i ein tanke.
