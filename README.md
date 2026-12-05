<p align="center">
  <img src="docs/logo.svg" alt="Barcelona Heat Relief logo" width="96" height="96">
</p>

<h1 align="center">Barcelona Heat Relief</h1>

<p align="center">
  <strong>A knowledge graph from open data, linked to Wikidata, to find where to cool down in Barcelona</strong>
</p>

<p align="center">
  <img alt="RDF" src="https://img.shields.io/badge/RDF-OWL%202-eb6834">
  <img alt="SPARQL" src="https://img.shields.io/badge/SPARQL-GraphDB-2a78d6">
  <img alt="RML" src="https://img.shields.io/badge/RML-Morph--KGC-1baf7a">
  <img alt="SHACL" src="https://img.shields.io/badge/SHACL-conforms-555555">
  <img alt="Data licence" src="https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey">
</p>

---

A knowledge graph and web application that bring together the public resources Barcelona offers against heat: the climate shelter network, public drinking fountains and street trees. Three open datasets are cleaned, described with an OWL ontology, transformed into RDF with RML mappings, linked to Wikidata, validated with SHACL and published as a SPARQL endpoint. A web application then lets users explore them on a map, browse a catalogue and compare neighbourhoods.

Team project (Group 08) for the course *Open Data and Knowledge Graphs* 2026–2027, Universidad Politécnica de Madrid (ETSI Informáticos). The project was developed in the [course repository](https://github.com/FacultadInformatica-LinkedData/Curso2026-2027-ODKG/tree/master/HandsOn/Group08). This repository holds the group folder only, with its commit history and the original authors.

## In numbers

| | |
|---|---|
| Triples | about 1.57 million |
| Resources | 550 climate shelters, 1,760 fountains, 145,034 street trees, 288 species, 73 neighbourhoods, 10 districts |
| Links to Wikidata | all neighbourhoods and districts; 203 species with `owl:sameAs` and 85 cultivars with `skos:broadMatch`; 235 shelters through the 213 facilities that host them |
| Validation | SHACL shapes over the whole graph: 20 violations in the first run, conforms after the fixes |

## Pipeline

```
Open Data BCN (3 CSV, CC BY 4.0)
   │  OpenRefine: cleaning, with replayable JSON histories           openrefine/
   ▼
Cleaned CSV                                                           csv/*-updated.csv
   │  RML mappings run with Morph-KGC, using the HeatRelief ontology  mappings/, ontology/
   ▼
RDF (Turtle)                                                          rdf/
   │  Reconciliation with Wikidata, verified matches only             lodrefine/, rdf/*-with-links.ttl
   │  SHACL validation with pySHACL                                   shacl/
   ▼
GraphDB SPARQL endpoint  ◄── Web application (map, catalogue,         app/
                              neighbourhoods, queries) + Wikidata
```

## Design choices

- **Ontology.** `ontology/HeatRelief.ttl` is a lightweight OWL 2 DL ontology. Its main class `UrbanElement` has three disjoint subclasses (`ClimateShelter`, `DrinkingFountain`, `StreetTree`), plus `Neighbourhood`, `District`, `TreeSpecies`, `ShelterCategory` and `Facility`. It reuses W3C Basic Geo for coordinates, and OWL and SKOS for links.
- **URIs.** The ontology uses hash URIs. Resources use slash URIs under `https://w3id.org/barcelona-heat-relief/resource/{Class}/{id}`, with ids taken from the keys of the source data.
- **A shelter is not its building.** A climate shelter is a service offered in a place. The shelter is therefore `hr:isHostedBy` a `Facility`, and only the facility is `owl:sameAs` its Wikidata item. One facility can host several shelters.
- **Cultivars are not species.** Cultivars get `skos:broadMatch` to the species instead of `owl:sameAs`.
- **The application reads only the SPARQL endpoint.** It never reads the CSV files. Images, descriptions and population come live from Wikidata, reached through the links in the graph.

## Repository contents

| Folder / file | Content |
|---|---|
| `requirements/` | Dataset and application requirements, with mock-ups |
| `analysis.html` | Data analysis, licence and resource naming strategy |
| `ontology/` | Ontology (`HeatRelief.ttl`) and sample instantiation |
| `csv/`, `openrefine/` | Original and cleaned CSV, OpenRefine operation histories |
| `mappings/` | RML mappings and Morph-KGC configurations |
| `rdf/` | RDF in Turtle, with and without Wikidata links, and the verification queries |
| `lodrefine/` | OpenRefine histories of the reconciliation with Wikidata |
| `graphdb/` | SPARQL queries for the competency questions and their results in GraphDB |
| `shacl/` | SHACL shapes and validation reports ([details](shacl/README.md)) |
| `app/` | Web application ([how to run it](app/README.md)) |
| `scripts/` | Python scripts to convert, check and query the RDF, and to generate and run the SHACL validation |
| `selfAssessmentHandsOn*.md`, `HO_evaluation_1.md` | Course self-assessments and evaluation comments |

## Running it

Generate the RDF (from this folder, `pip install morph-kgc`):

```
python -m morph_kgc mappings/config.ini
python scripts/nt2ttl.py rdf/graph.nt rdf/graph.ttl
python scripts/check_rdf.py ontology/HeatRelief.ttl "rdf/*.ttl"
python scripts/run_queries.py rdf/queries.sparql "rdf/*.ttl"
```

Morph-KGC writes N-Triples and appends to its output file, so delete the `.nt` file before running it again. The configuration files for each dataset are in `mappings/`.

To validate the graph (`pip install pyshacl`), run `python scripts/validate_shacl.py`. To run the application, load the ontology and the `rdf/*-with-links.ttl` files into GraphDB, then run `python app/serve.py` (see [app/README.md](app/README.md)).

## Team

| Member | GitHub | Main contributions |
|---|---|---|
| Arianna Balducci | [ariannabalducci](https://github.com/ariannabalducci) | Ontology and sample instantiation; RML mappings and RDF for shelters, fountains and areas; linking of shelters to Wikidata facilities; SHACL validation; web application (with Bilal) |
| Bilal Soussane | [sousbila](https://github.com/sousbila) | Group coordination and repository; data analysis; street tree mappings; linking of neighbourhoods and districts; readable URIs after the evaluation; web application (with Arianna) |
| Livia Scoppola | [LiviaScoppola](https://github.com/LiviaScoppola) | Requirements; data analysis; cleaning of the shelter and fountain datasets |
| Valentin Blin | [ValYu777](https://github.com/ValYu777) | Application requirements; naming strategy; cleaning of the tree dataset; linking of tree species; GraphDB publication and competency queries |

## Data sources and attribution

All datasets are published by the Ajuntament de Barcelona through Open Data BCN under the [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) licence:

| Dataset | File in `csv/` | Source |
|---|---|---|
| Climate shelters network | `xarxa-refugis-climatics.csv` | https://opendata-ajuntament.barcelona.cat/data/ca/dataset/xarxa-refugis-climatics |
| Drinking fountains (2026) | `fonts-beure-2026.csv` | https://opendata-ajuntament.barcelona.cat/data/en/dataset/fonts |
| Street trees | `arbrat-viari.csv` | https://opendata-ajuntament.barcelona.cat/data/en/dataset/arbrat-viari |

The shelter file was converted from UTF-16 to UTF-8 and otherwise left unchanged. The `*-updated.csv` files are the cleaned versions. Wikidata content is CC0. Map tiles © OpenStreetMap contributors.
