# BU–DU canvas versie 2.0

Ondersteuning voor de business understanding- en data understanding-fasen van CRISP-DM.
Dit canvas is het artefact van een masterthesis (BPMIT, Open Universiteit), ontwikkeld
volgens Design Science Research.

## Inhoud

| Bestand | Wat het is |
|---|---|
| `index.html` | de interactieve uitwerking van het canvas, één zelfstandig bestand zonder externe afhankelijkheden |
| `papier/canvas-papier.pdf` | het canvas als lege A4-liggend versie, met per onderdeel de design requirements |
| `papier/canvas-papier-ingevuld.pdf` | dezelfde versie, ingevuld met de illustratiecasus |
| `papier/*.html` | de bronbestanden waaruit de twee pdf's zijn gegenereerd |

## Opzet van het canvas

Twaalf in te vullen onderdelen in vier groepen:

- **Probleem** — Achtergrond, Stakeholders, Terminologie
- **Oplossing** — Beoogde toepassing, Analysedoelen, Randvoorwaarden, Regels en risico's
- **Data** — Databronnen, Databeschrijving, Dataverkenning
- **Samenhang** — Haalbaarheid van de doelen, Terugkoppeling naar het probleem

Uit de twee oordelen bij Samenhang volgt de uitkomst: de opdracht kan starten, er is een
nieuwe iteratie nodig, of er is binnen de gestelde randvoorwaarden geen uitvoerbaar project.
Vanaf de tweede iteratie komt daar het veld voor wat is bijgesteld bij.

Het canvas ligt vast in zijn onderdelen, vragen, oordelen en de regel die daaruit een
uitkomst leidt. `index.html` is daarvan één instantiatie.

## Publiceren

Het is een statische site: `index.html` in de root is genoeg. Op Netlify volstaat
"deploy from GitHub" zonder buildcommando, met de repositoryroot als publicatiemap.
