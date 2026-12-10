# DNA Helix App

I wanted a way to actually see DNA instead of reading about it, so I built this. It's a 3D double helix you can spin around and zoom into, made from a real gene: beta-globin (HBB), which codes for part of hemoglobin.

Click any rung of the ladder and the camera flies in so you can see what it's made of: the phosphate and sugar backbone, the two bases, and the hydrogen bonds holding them together. The side panel tells you which codon that base belongs to and which amino acid it codes for.

There's also a compare mode that puts two species side by side and marks every base that's different. A few things I found interesting:

- Human vs chimp: 443 of 444 bases match. The one difference doesn't even change the protein.
- Human vs mouse: about 83% the same at the DNA level, with 29 amino acids different.
- Human vs sickle-cell: a single A to T change. That's all it takes to swap glutamic acid for valine and cause the disease.

## Running it

Open `index.html` in a browser. That's it, there's no build step. You do need an internet connection the first time since it pulls Three.js from a CDN.

Mouse controls:

- Left-drag to rotate
- Scroll to zoom
- Right-drag to pan
- Click a base pair to zoom in
- Left/right arrow keys step along the strand, Esc zooms back out

## Where the sequences come from

All of them are the full coding sequence (444 bases, start codon to stop codon) pulled from NCBI RefSeq:

- Human HBB: [NM_000518.5](https://www.ncbi.nlm.nih.gov/nuccore/NM_000518.5)
- Chimpanzee HBB: [XM_508242.5](https://www.ncbi.nlm.nih.gov/nuccore/XM_508242.5)
- Mouse Hbb-bt: [NM_008220.5](https://www.ncbi.nlm.nih.gov/nuccore/NM_008220.5)
- Sickle-cell: the human sequence with the c.20A>T change applied

The helix shape is a simplified B-form model (10.5 base pairs per turn, 3.4 Å between pairs). Atoms are drawn as rings and spheres, so it's accurate in scale and structure but not a full atomic model.

## Files

`index.html` is the app. `template.html` is the same page with a `__SEQS__` placeholder, and `seqs.json` has the sequences that get dropped into it. To add a species, put its sequence in `seqs.json`, add an entry to the `SP` list near the top of the script in `template.html`, then rebuild `index.html`.
