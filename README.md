# Grondwaterstanden in Gouda (versie 1)

Live: https://jolietjakeblues.github.io/GrondwaterGouda_1/
Artifact: https://claude.ai/public/artifacts/82b3493b-636f-4dce-b815-581d60694bd1

## Wat je ziet

Grondwaterstanden in Gouda over tijd, gekoppeld aan bodemtype en de kwetsbaarheid van de historische binnenstad.

## Waarom relevant

Schommelende grondwaterstanden bedreigen funderingen van monumentale panden op houten palen. Een te lage grondwaterstand betekent paalrot, met funderingsschade aan monumenten tot gevolg.

## Databronnen en MCP-tooling

- **Grondwatermetingen**: `NL-MCP:rijkswaterstaat_waterdata_measurements` en `NL-MCP:rijkswaterstaat_waterdata_search` — actuele en historische waterstandsmetingen.
- **Bodemtype en ondergrond**: `NL-MCP:bro_ondergrond_search` — bodemopbouw uit de Basisregistratie Ondergrond (BRO), nodig om de kwetsbaarheid van de fundering te duiden.
- **Locatiebepaling**: `NL-MCP:pdok_search` — koppeling van meetpunten aan de binnenstad van Gouda.

## Methode

Grondwaterstanden per meetpunt worden uitgezet in de tijd en gecombineerd met de BRO-bodemopbouw ter plaatse. Zo wordt zichtbaar waar de combinatie van bodemtype en waterstandsdaling een verhoogd risico op paalrot geeft.

## Kanttekeningen

- Meetpunten liggen niet exact onder elk pand; interpretatie tussen meetpunten in vraagt voorzichtigheid.
- Funderingstype (houten paal versus staal) is hier niet per pand geverifieerd, alleen afgeleid uit bouwperiode en gebied.

## Relatie tot versie 2 (6b)

Deze versie is de eerste uitwerking. Versie 2 (`GrondwaterGouda_2`) bevat een verbeterde weergave en aanvullende metingen, zie de README in die map.
