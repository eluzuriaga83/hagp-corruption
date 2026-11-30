# Following the Money at Hospital Abel Gilbert Pontón (2017–2020)

**A public-procurement analysis of Guayaquil's Hospital de Especialidades Dr. Abel Gilbert Pontón (HAGP). It picked out the suppliers that later turned up in Ecuador's largest hospital-corruption investigation.**

*Verónica Carrasco & Elena Luzuriaga · Introduction to Data Science (ICD) project, ESPOL · Summer 2020*

---

> ### 🔎 Update, 2026: the red flags were real
> In summer 2020 we scraped every *Subasta Inversa Electrónica* and *Régimen Especial* contract the hospital awarded from 2017 to mid-2020. Using only public data, we flagged three things: spending jumped in 2019, a few **individual people (not companies)** won some of the largest medical-supply contracts, and the same hospital staff kept administering contracts for the same suppliers.
>
> Around the same time, Ecuador's Fiscalía (Attorney General's Office) was building an organized-crime case around the same hospital. Investigators raided HAGP on **18 June 2020**, after the governor of Guayas filed a complaint in May 2020. In September 2021 a judge sent **25 people** to trial, including the hospital's former manager, hospital officials, and suppliers. Several suppliers at the top of our 2020 rankings were later named in that case ([see below](#what-happened-next-20202024)).

---

## Table of contents
1. [Key numbers](#key-numbers)
2. [Findings](#findings)
3. [Case study: the largest contractor](#case-study-the-largest-contractor)
4. [What happened next (2020–2024)](#what-happened-next-20202024)
5. [Method and pipeline](#method-and-pipeline)
6. [Repository structure](#repository-structure)
7. [Limitations](#limitations)
8. [Sources](#sources)

---

## Key numbers

| Metric | Value |
|---|---|
| Contracts analyzed (awarded, SIE + RE) | **307** |
| Total awarded value, 2017 – mid-2020 | **$97.9 M** |
| Share of all value awarded in 2019 | **69%** ($67.9 M) |
| Contracts won by individuals (*Persona Natural*, PN) | 69 of 307 (**22%** of contracts) |
| Value won by individuals | $37.9 M (**39%** of value) |
| Top 3 suppliers by value | **All three are individuals, not companies** |

PN = *Persona Natural* (an individual registered with the tax authority, SRI). S = *Sociedad* (a company).

---

## Findings

### 1. Spending exploded in 2019

| Year | Awarded value |
|---|---|
| 2017 | $3,577,501.30 |
| 2018 | $11,556,172.75 |
| **2019** | **$67,898,705.46** |
| 2020 (Jan–Jun) | $14,890,580.57 |

<p align="center"><img src="images/01-spend-by-year-pie.png" width="480" alt="Pie chart of awarded value by year; 2019 dominates"></p>

The hospital awarded about 6× more in 2019 than in 2018, and about 19× more than in 2017. Purchases covered medicines, radiology services, maintenance, and medical devices.

### 2. In 2019, individuals won large contracts in specific months

<p align="center"><img src="images/02-2019-monthly-boxplot.png" width="700" alt="Box plot of 2019 contract values by month, split by PN and S"></p>

In **March, May, and June 2019** (and again in December), contracts awarded to individuals (orange) were much larger than contracts awarded to companies. It is unusual for a single person to win million-dollar medical-supply tenders over and over again.

### 3. Who won the biggest contracts, year by year

| 2017 | 2018 |
|---|---|
| <img src="images/03-top10-2017.png" alt="Top 10 suppliers 2017"> | <img src="images/04-top10-2018.png" alt="Top 10 suppliers 2018"> |
| **2019** *(the colors are swapped in this chart: blue = PN)* | **2020 (Jan–Jun)** |
| <img src="images/05-top10-2019.png" alt="Top 10 suppliers 2019"> | <img src="images/06-top10-2020.png" alt="Top 10 suppliers 2020"> |

In 2017 the largest suppliers were mostly pharmaceutical companies (Sanofi, Merck). By 2019, **individuals held the top three spots**, and in 2020 half of the top 10 were individuals.

### 4. Top suppliers over the full period: individuals lead

<p align="center"><img src="images/07-top15-2017-2020.png" width="760" alt="Top 15 suppliers 2017–2020 by total awarded value"></p>

| Rank | Supplier | Type | Contracts | Total awarded |
|---|---|---|---|---|
| 1 | CORNEJO FRANCO ALEX RICARDO | PN | 4 | $5,868,800.00 |
| 2 | SALAZAR TORIS EDUARDO RENATO | PN | 7 | $5,116,572.29 |
| 3 | CHICAIZA ALVARADO PEDRO GIOVANNY | PN | 5 | $4,832,352.00 |
| 4 | SANOFI-AVENTIS DEL ECUADOR S.A. | S | 9 | $4,587,497.43 |
| 5 | GARBOCORP S.A. | S | 3 | $4,108,880.00 |
| 6 | SIMED S.A. | S | 6 | $3,741,484.59 |
| 7 | CHIRCULESCU SORIN HOREA | PN | 5 | $3,374,000.00 |

*Computed from `scripts/contratos-unificados-contipocontribuyente.csv`.*

### 5. Spending grew for both supplier types, then fell sharply in 2020

<p align="center"><img src="images/08-spend-change-pn-vs-s.png" width="680" alt="Year-over-year change in spending for individuals vs companies"></p>

| Year | Individuals (PN) | Companies (S) |
|---|---|---|
| 2017 | $0.71 M (6 contracts) | $2.86 M (53) |
| 2018 | $3.23 M (9) | $8.33 M (63) |
| 2019 | **$27.73 M (42)** | $40.17 M (89) |
| 2020 (H1) | $6.26 M (12) | $8.63 M (33) |

Money going to individuals grew almost **40× in two years**, from $0.7 M to $27.7 M.

### 6. Network: hospital contract administrators ↔ suppliers (2019)

<p align="center"><img src="images/09-contract-network-2019.png" width="800" alt="Network graph linking hospital contract administrators to suppliers in 2019"></p>

Each edge links a hospital staff member listed as a contract's administrator to the supplier that won it. Most suppliers sit in **one dense cluster** around a small group of administrators. For example, one administrator managed all seven of Salazar Toris's contracts.

### 7. Where the suppliers are

| Concentration across Ecuador | Pins in Guayas | Heat map in Guayas |
|---|---|---|
| <img src="images/10-supplier-heatmap-ecuador.png" alt="Heat map of supplier addresses across Ecuador"> | <img src="images/11-suppliers-guayas-pins.png" alt="Supplier locations in Guayas"> | <img src="images/12-suppliers-guayas-heat.png" alt="Heat map of suppliers in Guayas"> |

Supplier addresses come from the procurement records and were geocoded with the Google Maps API (`Map.ipynb`).

<details>
<summary><b>8. Side analysis: hospital staffing (2017–2019)</b></summary>

We also parsed the hospital's monthly payroll PDFs (*distributivo de personal*, *remuneración mensual*) and checked staff against SENESCYT's registry of professional degrees.

| Roles with the most staff vs. registered degrees | Medical roles |
|---|---|
| <img src="images/13-staff-roles-vs-degrees.png" alt="Top 10 roles by headcount vs registered degrees"> | <img src="images/14-medical-roles.png" alt="Top 10 medical roles by headcount"> |

- The largest roles were nursing assistant (*Auxiliar de enfermería*) and health administrative assistant. Both had far fewer registered degrees than staff.
- **General practitioner** was the largest medical role, larger than any specialist role, even though HAGP is a third-level *specialty* hospital.

</details>

---

## Case study: the largest contractor

The individual who won the most money in our dataset was **Cornejo Franco Alex Ricardo**: **four** Subasta Inversa Electrónica contracts worth **$5.87 M**, all for medical devices and surgical supplies.

| Process code | Date | Awarded | Budget | Object |
|---|---|---|---|---|
| SIE-HAGP-068-2018 | Oct 2018 | $1,048,800 | $1,075,625 | High-turnover wound-care medical devices |
| SIE-HAGP-007-2019 | Mar 2019 | $1,938,000 | $1,998,380 | Materials and supplies for general surgery |
| SIE-HAGP-048-2019 | May 2019 | $1,150,000 | $1,176,314 | 48 items of general-use medical devices |
| SIE-HAGP-099-2019 | Dec 2019 | $1,732,000 | $1,753,050 | Medical devices for the surgery service |

All four winning bids came in only **1.2–3.0% below the reference budget**. In a competitive reverse auction you would usually expect bigger discounts. The same hospital administrator was listed on all four contracts.

---

## What happened next (2020–2024)

- **May 2020:** The governor of Guayas files a complaint about corruption at HAGP.
- **18 Jun 2020:** The Fiscalía and police raid the hospital. Investigators review **140 contracts** signed between 1 January and 16 June 2020, several of them awarded repeatedly to alleged members of a network.
- **Jul–Aug 2020:** The case grows to 18 and then 35 people. Press reports link it to a wider supplier network around **Zoldan Corporeishon**, which won about 300 contracts worth **$119 M** across public hospitals between 2009 and 2020. Suppliers reportedly *took turns* winning tenders.
- **Sep 2021:** A judge sends **25 people** to trial for organized crime (*delincuencia organizada*), including the hospital's former manager, who was named as the alleged leader.
- **Dec 2023:** Three of the network's leaders are declared innocent after the prosecutor withdraws the accusation.
- **Feb 2024:** **22 defendants**, including five former HAGP officials, are still awaiting a verdict.

### Suppliers from our 2020 rankings later named in the case

| Supplier | Our 2020 analysis | Later reporting |
|---|---|---|
| CHICAIZA ALVARADO PEDRO GIOVANNY | #3 overall, $4.83 M, 5 contracts | Added to the Fiscalía case in July 2020 |
| SALAZAR TORIS EDUARDO RENATO | #2 overall, $5.12 M, 7 contracts | Named among those investigated, over a $1.1 M 2019 contract for critical-patient medicines |
| AYALA TOBAR KARINA GABRIELA | #13 overall, $2.51 M, 2 contracts | Sent to trial in Sept 2021 as one of four alleged Zoldan-network members |
| ANDRADE LARA JAVIER ROBERTO | Top 10 in 2017, $2.04 M, 5 contracts | Sent to trial; declared innocent in Dec 2023 |
| CHIRCULESCU SORIN HOREA | #7 overall, $3.37 M, 5 contracts | Described by the press as close to the network and part of the rotation of tender winners; not among those prosecuted |

Press reports also named **Daniel Petroche** and **Francisco Moreno** among the tender committee members said to be involved. Both names match contract administrators in our data: *Petroche Torres Daniel Joel* (the third most frequent administrator, with 27 contracts worth $13.5 M, including all seven of Salazar Toris's) and *Moreno Soria Francisco Xavier*.

> ⚖️ **Important:** Being investigated or sent to trial is not a conviction, and several people named above were acquitted or never charged. This repository presents **public procurement data** and **published news reports**. It makes no claim about anyone's guilt.

---

## Method and pipeline

```
Hospital website (PDFs)  ─┐
                          ├─► scrape ─► parse/clean ─► unify 2017–2020 ─► enrich awarded contracts ─► analyze & visualize
compraspublicas.gob.ec  ──┘                                                     (SRI taxpayer type, addresses)
```

| Step | Notebook / script | What it does |
|---|---|---|
| 1. Collect | `get-urls.ipynb` | Collects PDF links from the hospital's transparency pages (staffing, payroll, procurement) |
| | `download-pdfs.ipynb` | Downloads the PDFs |
| 2. Procurement | `search-processSIE.ipynb` | Scrapes *Subasta Inversa Electrónica* processes from compraspublicas.gob.ec |
| | `search-processRE.ipynb` | Scrapes *Régimen Especial* processes |
| | `get-alldata.ipynb` | Adds contract details for processes with status **Adjudicado** (awarded) |
| | `concat_allfiles.ipynb` | Merges the yearly files → `data-final/*-informacion-contratos.csv` |
| 3. Analysis | `SIE-RE-Contratos.ipynb` | Adds year/month columns, first exploratory charts |
| | **`newgraphics.ipynb`** | **Main analysis: every procurement chart in this README** |
| | `Map.ipynb` | Geocodes supplier addresses and draws the heat maps (`coordenadas.csv`) |
| 4. Staffing | `ExtractTablesPDF.ipynb`, `transform_pdf_*.py` | Turns payroll PDFs into tables (`remuneracion_mensual-*.csv`) |
| | `Get Employees Details.ipynb`, `Senescyt Data.ipynb` | Looks up staff degrees in SENESCYT |

**Stack:** Python · pandas · Selenium · tabula-py · seaborn / matplotlib · gmaps / Google Maps API · Jupyter

### Reproduce the main charts

```bash
git clone https://github.com/eluzuriaga83/hagp-corruption.git
cd hagp-corruption/scripts
pip install pandas seaborn matplotlib jupyter
jupyter notebook newgraphics.ipynb   # reads contratos-unificados-contipocontribuyente.csv
```

---

## Repository structure

```
hagp-corruption/
├── README.md
├── images/                  # charts used in this README (from the 2020 presentation)
├── data-final/              # unified contract data by year (2017–2020)
└── scripts/                 # scraping, parsing and analysis notebooks + intermediate CSVs
```

---

## Limitations

- **Scope:** only *Subasta Inversa Electrónica* and *Régimen Especial* processes with status *Adjudicado*. Other procurement types and emergency purchases are not included.
- **2020 is partial:** January to June only.
- **Nominal values:** amounts are award values, not amounts actually paid.
- **Correlation, not proof:** concentration, timing, and supplier type are red flags that call for a closer look. They do not prove wrongdoing.
- Some charts are presentation screenshots from 2020. Their labels are in Spanish and a few are low-resolution.

---

## Sources

**Data**
- Sistema Oficial de Contratación Pública del Ecuador: [compraspublicas.gob.ec](https://www.compraspublicas.gob.ec)
- Hospital de Especialidades Dr. Abel Gilbert Pontón, transparency (LOTAIP) publications
- SENESCYT professional-degree registry

**Reporting on the investigation**
- Primicias, *Hospital Abel Gilbert: primer eslabón de una red de corrupción a gran escala* (Jul 2020): https://primicias.ec/noticias/politica/hospital-abel-gilber-red-corrupcion-gran-escala
- Primicias, *Caso Zoldan: proveedores se turnaban para ganar contratos* (Aug 2020): https://primicias.ec/noticias/politica/zoldan-personas-millones-contratos-turnos
- Primicias, *Llaman a juicio por delincuencia organizada en Hospital Abel Gilbert* (Sep 2021): https://primicias.ec/noticias/lo-ultimo/juicio-delincuencia-organizada-hospital-abel-gilbert
- Primicias, *Cuatro miembros de la red Zoldan, a juicio por caso del hospital Abel Gilbert* (Sep 2021): https://primicias.ec/noticias/politica/integrantes-zoldan-juicio-abel
- El Comercio, *25 implicados en delincuencia organizada en hospital de Guayaquil, a juicio* (Sep 2021): https://www.elcomercio.com/actualidad/seguridad/implicados-presunta-delincuencia-organizada-hospital-guayaquil-juicio.html
- Primicias, *Corrupción hospitalaria: Así fueron declarados inocentes los líderes de la red Zoldan* (Dec 2023): https://primicias.ec/noticias/politica/zoldan-corrupcion-hospitalaria-inocentes
- Primicias, *Red Zoldan: El caso de corrupción se diluye y el Abel Gilbert sigue sin medicinas* (Feb 2024): https://www.primicias.ec/noticias/politica/red-zoldan-hospital-guayaquil-abel-gilbert-ponton-medicinas/

---

*Built as the final project for ESPOL's Introduction to Data Science course (2020) and revisited in 2026. Questions or corrections: open an issue.*
