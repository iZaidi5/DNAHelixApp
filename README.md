# DNA double helix explorer

An interactive 3D model of a DNA double helix built from the real beta-globin (HBB) gene.

- **Explore:** drag to rotate, scroll to zoom, right-drag to pan. Click any base pair to fly in and see the phosphate, deoxyribose sugar, bases and hydrogen bonds labelled, with the codon and amino acid it encodes. Arrow keys step along the strand.
- **Compare species:** two helices side by side. Differing bases are marked in pink. The panel shows DNA similarity, protein identity and every amino acid change.

## Run it

Open `index.html` in any modern browser (needs WebGL and an internet connection to load Three.js from a CDN). No build step.

## Data

Complete coding sequences (444 nt) from NCBI RefSeq:

| Species | Gene | Accession |
|---|---|---|
| Human | HBB | NM_000518.5 |
| Chimpanzee | HBB | XM_508242.5 |
| Mouse | Hbb-bt | NM_008220.5 |
| Human, sickle-cell | HBB c.20A>T (Glu6Val) | derived from NM_000518.5 |

The helix is an idealised B-form model (10.5 bp per turn, 3.4 Å rise).

## Files

- `index.html` – the built, self-contained app
- `template.html` – source with a `__SEQS__` placeholder
- `seqs.json` – the sequences injected into the template

## Controls

| Action | Mouse / key |
|---|---|
| Rotate | Left-drag |
| Zoom | Scroll |
| Pan | Right-drag |
| Zoom into a base pair | Click it |
| Step to next / previous pair | Right / left arrow |
| Zoom back out | Esc |
