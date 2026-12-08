# Search strategy and eligibility criteria

Review: *Chemical contaminants in cetaceans of Latin America*
Laboratório de Ecologia e Conservação (LEC), Universidade Federal do Paraná (UFPR) · www.lecufpr.net

This document records, verbatim, the search strings executed for the review, the number of records each returned, and the eligibility criteria applied during screening. Section 2 adds expanded strings recommended for a future full systematic update. Those strings were **not** executed for the current dataset.

---

## 1. Searches executed (18 November 2026)

### 1.1 PubMed

PubMed was queried through the NCBI E-utilities interface with relevance sorting and no date limit, unless stated otherwise. The interface accepted at most 20 Boolean operators per query. For that reason, a broad strategy was split into the thematic queries below rather than run as a single combined string.

| ID | Search string (verbatim) | Limits | Hits | Records retrieved |
|---|---|---|---|---|
| P1 | `(dolphin OR cetacean OR porpoise OR whale) AND (mercury OR "trace elements" OR metals) AND (Brazil OR Argentina OR Uruguay OR Chile OR Colombia OR Amazon)` | none | 81 | 80 |
| P2 | `(dolphin OR cetacean OR porpoise OR whale) AND (PCB OR DDT OR organochlorine OR PBDE OR "persistent organic pollutants" OR PFAS OR perfluoroalkyl) AND (Brazil OR Argentina OR Uruguay OR Chile OR Colombia OR "South America")` | none | 69 | 69 |
| P3 | `(dolphin OR cetacean OR whale OR porpoise) AND (microplastic OR "plastic debris" OR "emerging contaminants" OR pharmaceuticals OR "UV filters" OR PAH OR organotin OR butyltin) AND (Brazil OR Argentina OR Uruguay OR Chile OR Colombia OR "South America")` | none | 29 | 29 |
| P4 | `(dolphin OR cetacean OR whale OR Sotalia OR Inia) AND ("noise" OR "vessel traffic" OR "boat traffic" OR "seismic") AND (Brazil OR Argentina OR Chile OR Colombia OR Panama OR Venezuela OR Uruguay OR "South America")` | none | 25 | 25 |
| P5 | `(dolphin OR cetacean OR whale OR porpoise) AND (mercury OR PCB OR pollutants OR metals OR contaminants) AND (Venezuela OR Suriname OR "French Guiana" OR Peru OR Ecuador OR Mexico OR Caribbean OR Panama)` | none | 130 | 40 (first page) |
| P6 | `(cetaceans OR "marine mammals" OR odontocetes) AND (mercury OR "persistent organic pollutants" OR PCBs OR PFAS OR "trace elements") AND (global OR worldwide OR "meta-analysis" OR review)` | 2010–2026 | 218 | 40 (first page) |
| P7 | `(cetaceans OR "marine mammals" OR dolphins) AND (contaminants OR pollutants OR mercury OR PCBs) AND review[Publication Type]` | none | 234 | 40 (first page; 30 screened in full) |

P1 to P5 constitute the regional search. P6 and P7 target global reviews and were used only to provide a comparative context.

### 1.2 SciSpace

SciSpace takes natural-language questions; filter tokens are part of the query text.

| ID | Query (verbatim) | Records retrieved |
|---|---|---|
| S1 | `What are the concentrations of heavy metals and trace elements (mercury, cadmium, lead, selenium, arsenic) in dolphins, whales and porpoises from South America? limit:50` | 50 |
| S2 | `What levels of mercury, trace elements or persistent organic pollutants have been measured in cetaceans from French Guiana, Suriname, Guyana, Venezuela or the Guianas coast? limit:15` | 15 |

### 1.3 Consensus

Consensus performs semantic search over Semantic Scholar, OpenAlex and PubMed. Each query was run with `page_size = 100` and no filters.

| ID | Query (verbatim) | Records retrieved |
|---|---|---|
| C1 | `mercury cadmium trace elements concentrations in dolphins, whales and porpoises from South America, Central America and the Caribbean` | 100 |
| C2 | `persistent organic pollutants PCBs DDT PBDE PFAS in cetaceans from Brazil, Argentina, Uruguay, Chile, Colombia, Venezuela, Ecuador, Peru, Mexico and Caribbean` | 100 |
| C3 | `microplastics, emerging contaminants and underwater noise affecting cetaceans in Latin America` | 100 |

### 1.4 Record flow

| Stage | Records |
|---|---|
| PubMed records retrieved (P1–P7, before deduplication) | 323 |
| Unique PubMed records after deduplication by PMID | 249 |
| SciSpace records added (S1–S2), after title deduplication | 38 new |
| Consensus records (C1–C3) | 300 retrieved; 296 unique, of which 47 were already in the dataset |
| Records mentioning a cetacean taxon in title or abstract | 233 (PubMed + SciSpace) + 140 new (Consensus) |
| **Studies included** | **119** (107 primary studies, 12 reviews) |
| Included studies contributing at least one concentration value | 67 |
| Included studies used only as a global comparison | 10 |

Included studies by database of first retrieval: PubMed 89, SciSpace 15, Consensus 15.

Records were deduplicated by normalised title (lower case, punctuation removed) and by DOI. One preprint/peer-reviewed pair was found: Montone et al. 2022, *SSRN* and *Environmental Research*. Only the peer-reviewed version was retained.

The PubMed retrieval and deduplication counts above are reconstructed from the retrieval logs. The screening counts are approximate, because screening was carried out iteratively rather than as separate recorded rounds of title, abstract and full-text review. The 119 included studies are listed in [`data/studies.csv`](../data/studies.csv).

---

## 2. Expanded strings recommended for a systematic update (not executed)

These strings combine all the themes in a single query and add Spanish and Portuguese terms and taxon names. They are intended for a PRISMA-compliant update in databases without an operator limit.

### 2.1 PubMed

```
("Cetacea"[MeSH] OR cetacean*[tiab] OR dolphin*[tiab] OR whale*[tiab] OR porpoise*[tiab]
  OR odontocete*[tiab] OR mysticete*[tiab] OR Sotalia[tiab] OR Pontoporia[tiab] OR Inia[tiab]
  OR Tursiops[tiab] OR Stenella[tiab] OR Steno[tiab] OR Delphinus[tiab] OR Cephalorhynchus[tiab]
  OR Pseudorca[tiab] OR Globicephala[tiab] OR Kogia[tiab] OR Megaptera[tiab] OR Eubalaena[tiab]
  OR Balaenoptera[tiab] OR Phocoena[tiab] OR boto[tiab] OR tucuxi[tiab] OR franciscana[tiab])
AND
("Metals, Heavy"[MeSH] OR "Trace Elements"[MeSH] OR "Environmental Pollutants"[MeSH]
  OR mercury[tiab] OR methylmercury[tiab] OR cadmium[tiab] OR lead[tiab] OR selenium[tiab]
  OR arsenic[tiab] OR "trace element*"[tiab] OR metal*[tiab] OR metalloid*[tiab]
  OR organochlorine*[tiab] OR PCB*[tiab] OR "polychlorinated biphenyl*"[tiab] OR DDT[tiab]
  OR HCB[tiab] OR mirex[tiab] OR "persistent organic pollutant*"[tiab] OR PBDE*[tiab]
  OR "flame retardant*"[tiab] OR dechlorane*[tiab] OR PFAS[tiab] OR PFOS[tiab]
  OR perfluoro*[tiab] OR organotin*[tiab] OR butyltin*[tiab] OR tributyltin[tiab]
  OR "polycyclic aromatic hydrocarbon*"[tiab] OR PAH*[tiab] OR "emerging contaminant*"[tiab]
  OR pharmaceutical*[tiab] OR "UV filter*"[tiab] OR sunscreen*[tiab] OR pyrethroid*[tiab]
  OR phthalate*[tiab] OR microplastic*[tiab] OR "plastic debris"[tiab] OR "marine debris"[tiab]
  OR "underwater noise"[tiab] OR "anthropogenic noise"[tiab] OR "vessel traffic"[tiab]
  OR "seismic survey*"[tiab])
AND
("Latin America"[MeSH] OR "South America"[MeSH] OR "Central America"[MeSH]
  OR "Caribbean Region"[MeSH] OR "Mexico"[MeSH] OR "Latin America"[tiab]
  OR "South America"[tiab] OR "Central America"[tiab] OR Caribbean[tiab] OR Brazil*[tiab]
  OR Argentin*[tiab] OR Uruguay[tiab] OR Chile*[tiab] OR Peru*[tiab] OR Ecuador*[tiab]
  OR Colombia*[tiab] OR Venezuela*[tiab] OR Guyana[tiab] OR Suriname[tiab]
  OR "French Guiana"[tiab] OR Panama*[tiab] OR "Costa Rica"[tiab] OR Mexic*[tiab]
  OR Bolivia*[tiab] OR Amazon*[tiab] OR Orinoco[tiab] OR "Rio de la Plata"[tiab]
  OR "Southwest Atlantic"[tiab] OR "Southwestern Atlantic"[tiab] OR "Southeast Pacific"[tiab]
  OR Patagonia*[tiab] OR "Gulf of California"[tiab])
```

### 2.2 Scopus

```
TITLE-ABS-KEY ( cetacean* OR dolphin* OR whale* OR porpoise* OR odontocete* OR mysticete*
  OR sotalia OR pontoporia OR inia OR tursiops OR stenella OR franciscana OR boto OR tucuxi )
AND TITLE-ABS-KEY ( mercury OR cadmium OR "trace element*" OR metal* OR metalloid* OR selenium
  OR arsenic OR organochlorine* OR pcb* OR ddt OR "persistent organic pollutant*" OR pbde*
  OR "flame retardant*" OR pfas OR pfos OR perfluoro* OR organotin* OR butyltin* OR pah*
  OR "emerging contaminant*" OR pharmaceutical* OR "uv filter*" OR pyrethroid* OR phthalate*
  OR microplastic* OR "plastic debris" OR "marine debris" OR "underwater noise"
  OR "anthropogenic noise" OR "vessel traffic" OR "seismic survey*" )
AND TITLE-ABS-KEY ( "latin america" OR "south america" OR "central america" OR caribbean
  OR brazil* OR argentin* OR uruguay OR chile* OR peru* OR ecuador* OR colombia* OR venezuela*
  OR guyana OR suriname OR "french guiana" OR panama* OR "costa rica" OR mexic* OR bolivia*
  OR amazon* OR orinoco OR "rio de la plata" OR "southwest* atlantic" OR patagonia* )
```

For **Web of Science**, use the same three blocks with `TS=( … )` in place of `TITLE-ABS-KEY( … )`.

### 2.3 SciELO and LILACS (Portuguese, Spanish and English)

```
(cetáceo* OR cetaceo* OR golfinho* OR delfín* OR delfin* OR baleia* OR ballena* OR boto*
  OR toninha OR franciscana OR tucuxi OR cetacean* OR dolphin* OR whale*)
AND (mercúrio OR mercurio OR mercury OR metal* OR "elementos-traço" OR "elementos traza"
  OR organoclorado* OR organochlorine* OR PCB* OR DDT OR PBDE* OR PFAS OR contaminante*
  OR contaminant* OR poluente* OR pollutant* OR microplástico* OR microplastic* OR plástico*
  OR plastic* OR ruído OR ruido OR noise)
```

Also recommended: Google Scholar (first 200 results), the *Latin American Journal of Aquatic Mammals* (LAJAM) archive, the Brazilian CAPES thesis catalogue, and backward and forward citation searching from the included reviews.

---

## 3. Eligibility criteria

The criteria are framed as PECOS: Population, Exposure, Comparator, Outcomes, Study design.

### 3.1 Inclusion criteria

1. **Population.** Free-ranging cetaceans of any species (Odontoceti or Mysticeti), age class or sex, including fetuses. Samples may come from stranded, bycaught or biopsied animals.
2. **Geographic scope.** Marine, estuarine or freshwater habitats of Latin America and the Caribbean: Mexico, Central America, the Caribbean islands and territories (including the French Antilles), South America (including French Guiana, Guyana and Suriname), and the Amazon and Orinoco basins.
3. **Exposure.** At least one of the following:
   - **chemical contaminants measured in cetacean tissues or excreta:** metals and metalloids, legacy POPs, brominated flame retardants and natural organobromines, PFAS, organotins, PAHs, or contaminants of emerging concern such as pharmaceuticals, UV filters, pyrethroids and phthalates;
   - **ingestion of plastic debris or microplastics;**
   - **anthropogenic underwater noise, vessel traffic or seismic activity,** assessed in relation to cetaceans.
4. **Outcomes.** Contaminant concentrations, frequency of occurrence of debris, exposure levels, or behavioural or acoustic responses to noise.
5. **Study design.** Peer-reviewed primary studies, reviews, book chapters, and theses or dissertations with an available abstract. Studies of several taxa were included when cetacean results were reported separately.
6. **Language and date.** No language or date restrictions. The included studies span 1980–2026, in English, Portuguese and Spanish.
7. **Global comparison.** Studies from outside the region were retained only when they provided a directly comparable value for the same species group and contaminant, or a global synthesis (for example, the PBDE and PFAS reviews). These records are flagged `scope = Global` and excluded from all regional summaries.

### 3.2 Exclusion criteria

1. Studies of non-cetacean taxa only, such as pinnipeds, otters, sea turtles, seabirds, fish or whale sharks.
2. Studies outside Latin America and the Caribbean that met none of the global-comparison conditions. This includes studies from the northern Gulf of Mexico (United States).
3. Captive or rehabilitated animals, experimental or in-vitro studies (for example, cetacean cell lines), and toxicity modelling without field samples.
4. Studies on cetaceans without a contaminant, plastic or noise component: abundance, diet or trophic ecology only, pathogens, genetics, morphology or bycatch only.
5. Analytical-method development without reported environmental concentrations.
6. Duplicate records, and preprints whose peer-reviewed version was available.
7. Records without an accessible abstract, and conference abstracts without data.

### 3.3 Data extraction rules

1. Values were transcribed from abstracts only. Studies reporting results solely in full-text tables were included in the study list without values.
2. A value was recorded only when the abstract stated it with an explicit unit. The statistic reported (mean, median, geometric mean, range, maximum or < LOD), tissue, basis, sample size and area were recorded alongside it.
3. Units were standardised to µg/g for metals and metalloids and to ng/g for organic compounds (µg/g × 1,000). The basis was kept as reported (wet, dry or lipid weight) and never converted between bases.
4. Standard deviation was recorded only as reported or not reported (`sd_reported`); it was not transcribed, pooled or recomputed.
5. Sampling locations of focal species were assigned by the reviewer as approximate centroids of the area named in the abstract. Areas described too broadly to locate were not mapped.

---

## 4. Limitations relative to PRISMA 2020

- **Screening and extraction:** a single reviewer, assisted by an AI tool, screened records and extracted data. There was no independent duplicate screening and no measure of inter-rater agreement.
- **Abstracts only:** eligibility and extraction were based on abstracts, not full texts.
- **Databases not searched:** Scopus, Web of Science, SciELO, LILACS and the grey-literature sources were not searched. Latin American literature in Portuguese and Spanish may therefore be under-represented.
- **PubMed limits:** the operator limit forced the search into thematic sub-queries, and the broader queries P5–P7 were screened only on their first page of results.
- **Risk of bias:** no formal risk-of-bias or quality appraisal was performed.

The expanded strings in Section 2 and duplicate independent screening are recommended for any update intended for publication.
