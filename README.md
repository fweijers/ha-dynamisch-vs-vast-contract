# Home Assistant: Dynamisch vs. Vast Contract — Netto Kostenvergelijking

Een ApexCharts-dashboard dat live bijhoudt wat je **werkelijk betaalt** op een dynamisch
energiecontract, vergeleken met wat je zou betalen op een vast contract — inclusief
vaste leveringskosten, energiebelasting en teruglevering (situatie vanaf
1 januari 2027, zonder saldering).

Netbeheerkosten en de vermindering energiebelasting zijn voor beide contracten gelijk
en zitten daarom **niet** in de bedragen. De grafieken tonen dus niet je totale rekening.

![voorbeeld](screenshot.png) <!-- optioneel: voeg zelf een screenshot toe -->

## Benodigdheden

- Home Assistant met de [apexcharts-card](https://github.com/RomRider/apexcharts-card) (via HACS)
- Een vermogenssensor voor verbruik (kW) en één voor teruglevering/productie (kW) —
  bijvoorbeeld uit een DSMR/P1-integratie
- Een dynamische-prijssensor in €/kWh (bijvoorbeeld via de
  [ENTSO-E](https://github.com/JaccoR/hass-entso-e) of Nordpool-integratie)

Pas in alle onderstaande templates de volgende entity_id's aan naar die van jouw
installatie:
- `sensor.electricity_meter_energieverbruik` → jouw vermogen-verbruik-sensor (kW)
- `sensor.electricity_meter_energieproductie` → jouw vermogen-teruglevering-sensor (kW)
- `sensor.frank_current_electricity_market_price` → jouw dynamische prijssensor (€/kWh)

## Stap 1 — Helpers (Instellingen → Apparaten & diensten → Helpers → Getal)

| Entity ID | Naam | Min | Max | Stap | Eenheid | Startwaarde |
|---|---|---|---|---|---|---|
| `input_number.energieprijs_vast` | Energieprijs vast | 0 | 1 | 0.01 | EUR/kWh | 0.34 |
| `input_number.terugleververgoeding_vast` | Terugleververgoeding vast | 0 | 1 | 0.01 | EUR/kWh | 0.05 |
| `input_number.vaste_kosten_vast_maand` | Vaste kosten vast contract | 0 | 200 | 0.01 | EUR/maand | 10 |

Vul deze in met de tarieven van het vaste-contractaanbod waarmee je wilt vergelijken.

- **Terugleververgoeding:** vul het netto bedrag in, dus na aftrek van terugleverkosten
  per kWh. De 0,05 is een schatting.
- **Vaste kosten:** alleen de vaste leveringskosten. Terugleverkosten horen hier niet in.

## Stap 2 — Template sensoren (kostenstroom in €/uur)

Via **Helpers → Helper toevoegen → Sjabloon → Sjabloonsensor**.
Belangrijk: de eenheid moet `EUR/h` zijn (een kostenstroom), niet `EUR` (een bedrag) —
anders rekent de integraal-helper in stap 3 verkeerd.

### `sensor.kostenstroom_netto_vast`

```jinja2
{% set verbruik_kw = states('sensor.electricity_meter_energieverbruik') | float(0) %}
{% set productie_kw = states('sensor.electricity_meter_energieproductie') | float(0) %}
{% set prijs = states('input_number.energieprijs_vast') | float(0) %}
{% set terugleverprijs = states('input_number.terugleververgoeding_vast') | float(0) %}
{% set vaste_kosten_maand = states('input_number.vaste_kosten_vast_maand') | float(0) %}
{% set vaste_kosten_per_uur = vaste_kosten_maand / 30.44 / 24 %}
{{ ((verbruik_kw * prijs) - (productie_kw * terugleverprijs) + vaste_kosten_per_uur) | round(5) }}
```
Eenheid: `EUR/h`

### `sensor.kostenstroom_netto_dynamisch`

Deze versie modelleert de situatie vanaf 1 januari 2027 (geen saldering meer), op basis
van een dynamisch-contractstructuur zoals bij veel Nederlandse leveranciers: marktprijs
+ inkoopvergoeding + energiebelasting voor verbruik, marktprijs − verkoopvergoeding voor
teruglevering, plus vaste leveringskosten. Alle tarieven hieronder zijn **inclusief btw**,
behalve waar de prijs voor teruglevering kaal (zonder btw) wordt berekend.

```jinja2
{% set verbruik_kw = states('sensor.electricity_meter_energieverbruik') | float(0) %}
{% set productie_kw = states('sensor.electricity_meter_energieproductie') | float(0) %}
{% set frank = states('sensor.frank_current_electricity_market_price') | float(0) %}

{# Pas deze constanten aan naar jouw eigen contract / het jaar waarvoor je rekent #}
{% set inkoopvergoeding = 0.01989 %}
{% set verkoopvergoeding = 0.01199 %}
{% set energiebelasting = 0.1065 %}        {# 2027-tarief incl. btw, was 0,1108 in 2026 #}
{% set btw = 1.21 %}
{% set vaste_leveringskosten_dag = 0.19890 %}
{% set vaste_kosten_per_uur = vaste_leveringskosten_dag / 24 %}

{% set kale_marktprijs = frank / btw %}
{% set verbruik_prijs = frank + inkoopvergoeding + energiebelasting %}
{% set teruglever_prijs = kale_marktprijs - verkoopvergoeding %}

{{ ((verbruik_kw * verbruik_prijs) - (productie_kw * teruglever_prijs) + vaste_kosten_per_uur) | round(5) }}
```
Eenheid: `EUR/h`

> **Let op:** de `frank`-sensor in dit voorbeeld geeft de markt­prijs inclusief 21% btw
> maar exclusief energiebelasting en leveranciersopslag. Controleer bij jouw eigen
> prijssensor welke componenten er al wel/niet in zitten, anders tel je dingen dubbel
> of helemaal niet.

## Stap 3 — Cumulatieve kosten (Riemann-som integraal)

Via **Helpers → Helper toevoegen → Hulpprogramma → Integraal (Riemann-som)**:

| Veld | Vast | Dynamisch |
|---|---|---|
| Invoersensor | `sensor.kostenstroom_netto_vast` | `sensor.kostenstroom_netto_dynamisch` |
| Integratiemethode | Links | Links |
| Eenheid tijd | Uren | Uren |
| Naam | Cumulatieve Kosten Netto Vast | Cumulatieve Kosten Netto Dynamisch |

Controleer na het aanmaken dat de resulterende sensoren eenheid **"eur"** hebben
(niet "eurh") — dat is je bevestiging dat de brontemplate de juiste eenheid (`EUR/h`) heeft.

## Stap 4 — Dagelijkse reset (Verbruiksmeter)

Via **Helpers → Helper toevoegen → Hulpprogramma → Verbruiksmeter**:

| Veld | Vast | Dynamisch |
|---|---|---|
| Bronsensor | `sensor.cumulatieve_kosten_netto_vast` | `sensor.cumulatieve_kosten_netto_dynamisch` |
| Cyclus | Dagelijks | Dagelijks |
| Naam | Kosten Netto Vast Vandaag | Kosten Netto Dynamisch Vandaag |

## Stap 5 — Dashboardkaarten

Drie `custom:apexcharts-card` kaarten: vandaag, laatste 7 dagen, laatste 30 dagen.
Zie [`dashboard.yaml`](dashboard.yaml) in deze repo voor de volledige YAML.

## Bekende aandachtspunten

- De cumulatieve integraal-sensoren beginnen te tellen vanaf het moment dat je ze
  aanmaakt — er is geen historische data van ervoor.
- Pas de constanten in `kostenstroom_netto_dynamisch` (inkoopvergoeding,
  energiebelasting, vaste leveringskosten) aan zodra je leverancier/netbeheerder de tarieven voor een
  nieuw jaar bekendmaakt.
- Reset je de helpers, verwijder dan de integraal-helper en maak 'm opnieuw aan
  (een state via Ontwikkelaarstools overschrijven werkt niet blijvend, de integraal
  helper onthoudt zijn eigen laatste stand).

## Licentie

MIT — gebruik, wijzig en deel vrij.
