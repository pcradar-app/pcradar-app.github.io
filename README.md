# PCRadar

In-silico PCR in the browser. Paste a primer pair (and optional probe), click **Run PCR**, and PCRadar predicts every amplicon across a built-in bacterial genome library and NCBI resistance-gene alleles.

## Features
- Searches both strands, with IUPAC degenerate bases, a mismatch limit, a 3′-end exact-match rule and circular genomes
- Built-in library: 350 bacterial genomes (185 species) with plasmids, including ATCC QC strains, several strains each for variable species, and 31 Indian clinical isolates; 11 viruses; and the NCBI AMRFinderPlus reference alleles (all acquired AMR genes, plus a carbapenemase subset)
- Automatic whole-library search, or only the genomes you tick
- Near-miss report: when one primer binds but no product forms, shows the closest site of the other primer, its mismatches and the product size it would give
- Products with 2 or more mismatches in a primer are labelled "weak"
- Results: hit summary, virtual gel, map of product positions, product table with primer alignments, amplicon sequences, and CSV/FASTA copy
- Your own genomes: paste FASTA, upload files, or upload or drag-and-drop a whole folder (subfolders and .gz included; each file is one genome, contigs grouped). Files are processed only in your browser and never uploaded anywhere

## Use
Open the GitHub Pages site. The first full run downloads the library (a few hundred MB), which is then kept in the browser.

To run it locally, serve the folder with any static server (for example `python3 -m http.server`) and open `http://localhost:8000`. Opening `index.html` directly from disk will not load the library.

## Data
Genomes are from NCBI RefSeq and resistance genes are from NCBI AMRFinderPlus. They are stored 2-bit packed and base64-encoded in `genomes/`, indexed by `genomes.json`.

PCRadar is an in-silico prediction tool: it does not model Tm, primer dimers or PCR efficiency. Confirm results in the wet lab.
