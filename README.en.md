# Mitochondrial Fission and Fusion Dynamics: the Mfn1/Mfn2, OPA1 and Drp1 GTPase Machinery

- **Date**: 2026-12-13 02:12 (Asia/Shanghai)
- **Field**: Physiology or Medicine (cell biology / mitochondrial dynamics / membrane remodeling)
- **Status**: Open — formal statement, NOT proved
- **Repo**: `haibo18/doubao-nobel-mitochondrial-fission-fusion-dynamics-skill`

> Honesty boundary (must read): this repository treats "likely laureate" as a topic judgment based only on public prominence and influence. It is **not a prediction of the Nobel Prize and does not claim any original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` in `Topic.lean` does not represent a completed proof.

## 1. Research Background

Mitochondria were long regarded as static "powerhouses," but live-cell imaging shows they are highly dynamic organelles that continuously fuse into tubular networks, divide into smaller daughter mitochondria, and are actively trafficked to high-demand sites (such as neuronal synapses and the mitotic spindle). **Mitochondrial fission and fusion** is this continuous morphological remodeling, executed by an evolutionarily conserved family of large dynamin-related GTPases.

The core machinery falls into three classes:

- **Outer-membrane fusion**: the mitofusins Mfn1 and Mfn2 (Fzo1p / Fzo in yeast and Drosophila), embedded in the outer mitochondrial membrane, tethering and fusing adjacent outer membranes through their GTPase domain and coiled-coil regions.
- **Inner-membrane fusion**: OPA1 (Mgm1 in yeast), located in the inner membrane facing the intermembrane space; the only known inner-membrane dynamin-like GTPase, required for inner-membrane fusion and cristae-junction maintenance.
- **Fission**: the cytosolic soluble GTPase Drp1 (Dnm1 in yeast), recruited to the outer membrane and self-assembling into rings/spirals at constriction sites; GTP hydrolysis drives membrane constriction and scission. Recruiting cofactors include Fis1, MFF, MID49 and MID51.

The balance of fusion and fission sets mitochondrial morphology (fragmented, tubular or reticulated) and carries function: fusion allows gene products and matrix contents of damaged mitochondria to complement and dilute defects; fission separates damaged segments for clearance by mitophagy (the PINK1–Parkin pathway) and distributes mitochondria during cell division and to distal synapses; fission is also required for the early mitochondrial fragmentation and cytochrome-c release of apoptosis.

## 2. Key Milestones and Researchers (facts verified from public sources)

**Fusion line (fzo / Fzo1p / Mfn)**:

- Hales, K. G. & Fuller, M. T. (1997) *Cell* 90:121–129, "Developmentally Regulated Mitochondrial Fusion Mediated by a Conserved, Novel, Predicted GTPase." Identified the Drosophila **fuzzy onions (fzo)** gene during spermatogenesis, encoding the first known mediator of mitochondrial fusion, a transmembrane predicted GTPase; fzo mutant males fail to fuse spermatid mitochondria into the giant nebenkern and are sterile; missense mutations in conserved GTP-binding residues abolish fusion activity without affecting localization.
- Hermann, G. J. et al. (1998) *J. Cell Biol.* 143:359–373, showed the yeast transmembrane GTPase Fzo1p is required for mating-induced mitochondrial fusion and mtDNA maintenance; Rapaport et al. (1998) reported yeast Fzo1 in parallel.
- Chen, H., Detmer, S. A., Ewald, A. J., Griffin, E. E., Fraser, S. E. & Chan, D. C. (2003) *J. Cell Biol.* 160(2):189–200, "Mitofusins Mfn1 and Mfn2 coordinately regulate mitochondrial fusion and are essential for embryonic development," generated Mfn1- and Mfn2-knockout mice and showed both coordinate outer-membrane fusion and are essential for embryonic development; Santel & Fuller (2001) first identified Mfn1/Mfn2 in mammals.

**Inner-membrane fusion line (Mgm1 / OPA1)**:

- Yeast Mgm1 (Jones & Fangman 1992, named for the mitochondrial-genome-maintenance defect) is required for inner-membrane fusion; its human homolog OPA1 was cloned by linkage mapping in dominant optic atrophy (ADOA):
  - Alexander, C. et al. (2000) *Nature Genetics* 26:211–215, mapped the dynamin-related GTPase gene OPA1 to 3q28–q29 and identified mutations in seven independent ADOA families.
  - Delettre, C., Lenaers, G., Pelloquin, L., Belenguer, P. & Hamel, C. P. (2000) *Nature Genetics* 26:207–210, "Nuclear gene OPA1, encoding a mitochondrial dynamin-related protein, is mutated in dominant optic atrophy."

**Fission line (Dnm1 / Drp1)**:

- Yeast Dnm1 was the first identified mitochondrial fission gene (Otsuga 1998; Tieu & Nunnari 2000 showed spiral assembly at constriction sites); Sesaki & Jensen (1999) *J. Cell Biol.* 147:699–706 showed Dnm1p and Fzo1p antagonistically regulate mitochondrial shape.
- Smirnova, E., Shurland, D. L., Ryzhov, S. N., Pankov, R. & van der Bliek, A. M. (2001) *Molecular Biology of the Cell* 12:2228–2239, characterized mammalian Drp1 (also DLP1) as a cytosolic dynamin-related GTPase that assembles at fission sites and mediates scission.
- Recruiting cofactors: Fis1 (Yoon et al. 2003, *Mol. Cell. Biol.* 23:5409–5420); MFF, MID49, MID51 are later-identified outer-membrane receptors.

**Function and disease links**:

- Frank, S. et al. (2001) *Developmental Cell* 1:515–525, first reported Drp1-mediated mitochondrial fragmentation in apoptosis.
- Ishihara, N. et al. (2009) *Nature Cell Biology* 11:958–966; Wakabayashi, J. et al. (2009) *J. Cell Biol.* 186:805–816, showed Drp1 is essential for mouse embryonic development and synapse/brain development.
- Human genetic disease: Mfn2 mutation causes Charcot-Marie-Tooth type 2A peripheral neuropathy (Züchner et al. 2004, *Nat. Genet.*); OPA1 mutation causes autosomal dominant optic atrophy (ADOA, the most common inherited optic neuropathy); Drp1 and Mff mutations cause a broad spectrum of neurodevelopmental defects.

**Principal researchers**:

- Margaret T. Fuller (Stanford developmental biology), corresponding author of the 1997 fzo paper, a pioneer of Drosophila germ cells and mitochondrial fusion.
- David C. Chan (Harvard A.B. 1988, MD/PhD 1996; Caltech faculty from 2000, professor from 2010, HHMI Investigator 2008–14, now Alvarez Professor), used mouse genetics to establish the physiological framework of Mfn1/Mfn2 and mitochondrial fusion.
- Christiane Alexander, Bernd Wissinger (Tübingen, Germany) and Christian P. Hamel, Cécile Delettre (Montpellier, France) contributed in parallel to the 3q28 linkage mapping and OPA1 cloning.
- Alexander M. van der Bliek (UCLA) and Elena Smirnova characterized mammalian Drp1.

**Recognition (none is a Nobel Prize)**: this field is basic cell biology; no dedicated single-team major endorsement by the Gairdner, Wolf, Breakthrough or Lasker awards was found. Several core researchers are NAS members and HHMI investigators. This field has not received the Nobel Prize in Physiology or Medicine.

## 3. Open Problem

This repository does not claim a solution. The following remain open:

1. **Inner-membrane scission mechanism**: how the Drp1 ring completes final inner-membrane scission, whether inner-membrane constriction is independent of the outer membrane, and how outer- and inner-membrane fusion are coupled are not fully resolved.
2. **Constriction initiation and mechanics**: how the ER wrap, actin and septin scaffold initiate pre-constriction before Drp1 arrives, and how the Drp1 ring size and GTP hydrolysis generate sufficient scission force, remain debated.
3. **Tethering-to-fusion transition**: how Mfn homo/heterotypic tethering complexes progress to membrane merging, and the quantitative mechanism of OPA1 lipid-deforming activity, are unclear.
4. **Disease-allele mechanism**: OPA1 haploinsufficiency versus dominant-negative effect, and how Mfn2 simultaneously affects fusion and axonal transport; the causal chain in neurodegeneration remains open.

## 4. Expected Contribution

- Clarify how mitochondrial morphology is governed by the fusion–fission balance, providing a morphological basis for oxidative phosphorylation, mtDNA maintenance, calcium buffering and apoptosis.
- Provide molecular targets and a mechanistic framework for ADOA, CMT2A and the broader mitochondrial encephalomyopathies and neurodegenerative diseases.
- Offer a unifying view linking mitochondrial dynamics to PINK1–Parkin mitophagy quality control and the selective clearance of damaged mitochondria.

## 5. Limitations and Risks

- "Likely laureate" is a topic judgment based on public prominence and influence, not a prediction of the award, and does not claim original research; this field has no single major prize endorsement and relatively weaker Nobel prospects, belonging to active basic cell biology.
- The mechanism was contributed by many laboratories; core attribution (fzo, Fzo1p, Mfn, OPA1, Drp1) was established in parallel by several teams, so a single-laureate framing would mislead.
- Inner-membrane scission, mechanics and disease causality remain open; some conclusions come from yeast/Drosophila/mouse models and require caution when extrapolated to humans.
- `candidateStatement` is a placeholder True and `sorry` is an unfinished proof; the cloud has no Lean toolchain or Mathlib, so `lake build` is not guaranteed.

## 6. Key References

1. Hales K.G., Fuller M.T. (1997) Developmentally regulated mitochondrial fusion mediated by a conserved, novel, predicted GTPase. *Cell* 90:121–129.
2. Hermann G.J. et al. (1998) Mitochondrial fusion in yeast requires the transmembrane GTPase Fzo1p. *J. Cell Biol.* 143:359–373.
3. Chen H., Detmer S.A., Ewald A.J., Griffin E.E., Fraser S.E., Chan D.C. (2003) Mitofusins Mfn1 and Mfn2 coordinately regulate mitochondrial fusion and are essential for embryonic development. *J. Cell Biol.* 160(2):189–200.
4. Alexander C. et al. (2000) OPA1, encoding a dynamin-related GTPase, is mutated in autosomal dominant optic atrophy linked to chromosome 3q28. *Nature Genetics* 26:211–215.
5. Delettre C., Lenaers G., Pelloquin L., Belenguer P., Hamel C.P. (2000) Nuclear gene OPA1, encoding a mitochondrial dynamin-related protein, is mutated in dominant optic atrophy. *Nature Genetics* 26:207–210.
6. Smirnova E., Shurland D.L., Ryzhov S.N., Pankov R., van der Bliek A.M. (2001) Characterization of the mammalian fission GTPase Drp1. *Molecular Biology of the Cell* 12:2228–2239.
7. Sesaki H., Jensen R.E. (1999) Division versus fusion: Dnm1p and Fzo1p antagonistically regulate mitochondrial shape. *J. Cell Biol.* 147:699–706.
8. Frank S. et al. (2001) The role of dynamin-related protein 1, a mediator of mitochondrial fission, in apoptosis. *Developmental Cell* 1:515–525.
9. Okamoto K., Shaw J.M. reviews; the Chan D.C. lab page (Caltech BBE); *Nature Reviews Molecular Cell Biology* mitochondrial-dynamics reviews (nrm3013, nrm2275).

## 7. Repository Structure

```
doubao-nobel-mitochondrial-fission-fusion-dynamics-skill/
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md    # English abstract, aligned section-by-section with Chinese
├── Topic.lean      # Lean 4 open-problem stub (namespace NobelDaily; sorry, unproved)
├── lakefile.toml  # Lake build config (defaultTargets = NobelDaily)
├── lean-toolchain  # leanprover/lean4:v4.37.0-rc1
├── .gitignore      # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md    # 0.1.0 initial entry (bilingual)
```

## 8. License

This repository is released under the **Apache-2.0** license as a public research dossier and topic record only; it does not constitute medical advice or original research.
