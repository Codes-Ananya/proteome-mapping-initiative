# Proteome Mapping Initiative

A browser-based research tool for RV College of Engineering's Center of Excellence for Biotechnology. Our two-person team built it so researchers could find protein records, inspect residue-level disorder scores, and view a 3D structure alongside those results.

[Read the project case study](https://ananya-anand-portfolio.pages.dev/technology/protein-disorder-and-3d-structure/) · [See the later cloud implementation](https://github.com/Codes-Ananya/biotech-cloud)

![Proteome Mapping Initiative results showing residue-level data beside a 3D structure](docs/screenshots/structure-view.webp)

*Project screenshot from the public portfolio. The viewer sits alongside residue scores and links to available structures.*

## What I built

I implemented the Python parsing, the relational schema and SQL procedures, and the web interface, including the structure viewer. The project brought spreadsheet measurements and external annotations into one interface. Putting the residue table and 3D view side by side let researchers inspect the same record without switching tools.

## How this version works

- **Browser interface.** Flask renders the landing and search pages. JavaScript requests typeahead suggestions and renders the search results.
- **Research database.** The Flask backend queries MySQL for the project's records and returns residue-level results to the interface.
- **Structure and annotation sources.** The app retrieves external metadata through UniProt and presents available PDB and AlphaFold entries alongside the local research data.

## Screenshots

These captures come from the [public project case study](https://ananya-anand-portfolio.pages.dev/technology/protein-disorder-and-3d-structure/) and show the project interface across its development.

![Project landing page with Search Proteomes, Statistics, and About Us cards](docs/screenshots/landing-page.webp)

*The project landing page gives researchers a direct entry point to search.*

![Proteome search interface with autocomplete suggestions](docs/screenshots/search-suggestions.webp)

*Typeahead surfaces matching identifiers and names while the researcher enters a query.*

## Repository status

This repository contains the earlier MySQL implementation. The later [cloud implementation](https://github.com/Codes-Ananya/biotech-cloud) reflects the deployment phase, which the case study describes separately.

A full local run requires a compatible MySQL database populated with project records, plus network access for external lookups. This checkout lacks a versioned database schema, a sample dataset, and a dependency manifest. The screenshots and case study are the quickest way to inspect the complete workflow.
