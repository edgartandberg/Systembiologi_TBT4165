# TBT4165 — Revision Worksheet

Reconstructed from the project notebooks in this repo (`Systembio prosjekt 3`, `Systembio_prosjekt_4`, `Systembio_prosjekt_5`) plus the lecture overview (`oversikt forelesninger systembio.txt`). Projects 1 and 2 are not present in this repo — the sections below for them are **reconstructed guesses** based on the Section I (Networks) lecture topics and the unused `Lotr_network.txt` dataset, not verified originals.

Legend: **[confirmed]** = taken directly from your notebook. **[guessed]** = inferred for revision practice, not verified.

---

## Project 1 (guessed) — Basic network properties

Likely topic: Lectures 1–2 (adjacency matrices, degree/connectivity, clustering). Probably built around the Lord of the Rings character co-occurrence network (`Lotr_network.txt`), which sits unused in this repo.

1. Build the (weighted) adjacency matrix from the LOTR character edge list.
2. Compute the connectivity (degree) of each node, and the network's connectivity distribution.
3. Compute the average connectivity of the network.
4. Compute the clustering coefficient of individual nodes and the average clustering coefficient of the network.
5. Compute network distance between pairs of nodes and the network diameter.
6. Compare the real network's degree distribution and clustering to an Erdős–Rényi (ER) random graph with matching node/edge count — discuss differences.

## Project 2 (guessed) — Network models, centrality, robustness

Likely topic: Lectures 3–6 (small-world/scale-free models, centrality, robustness, disease networks).

1. Generate a Watts–Strogatz small-world model and a Barabási–Albert (BA) scale-free model; compare their degree distributions and clustering to the real (LOTR) network.
2. Explain preferential attachment in the BA model and why many biological/social networks are scale-free.
3. Compute betweenness centrality for all nodes; identify "bridge" nodes/edges that connect otherwise separate clusters.
4. Simulate network decomposition ("peeling") / node removal:
   - Random node removal (simulating an ER-like network's robustness)
   - Targeted removal of highest-degree nodes (simulating a scale-free network's vulnerability)
   - Plot and compare robustness curves (e.g., size of largest connected component vs. fraction of nodes removed)
5. Discuss degree correlations / assortativity in the network.
6. (Possible extension) Relate findings to disease networks / the human diseasome if Project 2 reached Lecture 6 material.

---

## Project 3 [confirmed] — Toy model & intro to *E. coli* core FBA

### 1.1 Toy metabolic network (8 reactions R1–R8, 8 metabolites A, B, C, D, E, ATP, ADP, Pi)

1. **(i)** Specify which metabolites are transported across the cell boundary, and in which direction.
2. **(ii)** Write the stoichiometric matrix **S** (reactions × metabolites ordering as given). How many degrees of freedom does the system have, and what is the dimensionality of the solution space (null space of **S**)?
3. **(iii)** Given an upper flux bound of 10 mmol gDW⁻¹h⁻¹ for R1, what is the maximal attainable flux through R8, and the corresponding flux distribution? What is the net ATP production (flux through R7)? Implement in `cobrapy` and verify by setting R8 as the objective.
4. **(iv)** Maximizing ATP yield has been shown to be a realistic cellular objective in some cases. With the same R1 bound as (iii), explain and discuss the maximal feasible net ATP production (flux through R7). Verify with `cobrapy`.
5. **(v)** Constrain the flux of R6 to zero by adding a new row to **S** (all zero except a 1 in the R6 column). Explain why this constrains R6's flux to zero. What is the new dimensionality of **S**?

### 1.2 *E. coli* core model

6. **(i)** Load `ecoli_core_model.xml` via `read_sbml_model`. Describe its contents (number of reactions, metabolites, genes) and list the metabolic subsystems implemented (`model.groups`).
7. **(ii)** Simulate optimal aerobic growth on minimal glucose media (glucose uptake lower bound −18.5, O₂ lower bound −1000 mmol gDW⁻¹h⁻¹). What is the maximal specific growth rate, and the uptake fluxes of glucose, ammonia, oxygen, and inorganic phosphate?
8. **(iii)** What is the secretion profile under anaerobic growth on glucose? Compare to aerobic growth (ii) and give a biochemical explanation for the differences.
9. **(iv)** Visualize aerobic vs. anaerobic flux distributions on the *E. coli* core pathway map in Escher (export reaction fluxes to a JSON dict, load into Escher). Describe and discuss the differences.
10. **(v)** With substrate uptake capped at 10 mmol gDW⁻¹h⁻¹, maximize growth individually on each carbon source in Table 1 (acetate, acetaldehyde, 2-oxoglutarate, ethanol, D-fructose, fumarate, D-glucose, L-glutamine, L-glutamate, D-lactate, L-malate, pyruvate, succinate), under both aerobic and anaerobic conditions.

---

## Project 4 [confirmed] — Phenotype Phase Plane (PhPP) & gene essentiality

### 1.1 Phenotype phase plane analysis

1. **(i)** Using `cobrapy`'s `production_envelope`, calculate growth rate vs. glucose uptake flux (0 to −25 mmol gDW⁻¹h⁻¹) with O₂ unlimited. Plot it.
2. **(ii)** Repeat with O₂ uptake capped at −10 mmol gDW⁻¹h⁻¹. Compare and explain the differences from (i).
3. **(iii)** Repeat (i)–(ii) using succinate as the sole carbon source. Compare, using the growth rates from Project 3's Table 1 to support your argument.
4. **(iv)** Plot a 2D PhPP and associated shadow prices for glucose vs. oxygen using the `PhPP` function from `tbtFunctions`, with a flux range evenly spaced between 0 and −20 (50 points).
5. **(v)** How many unique phases does this PhPP have? Classify each as: dual-substrate limitation (α < 0), futile phase (α > 0), single-substrate limitation (π_x = 0 or π_y = 0), or infeasible phase.
6. **(vi)** Assuming growth optimality, where would real *E. coli* strains be located on this PhPP in vivo?

### 1.2 Gene deletion analysis

7. **(i-a)** Run a single-gene-deletion study (aerobic glucose). Scatter-plot relative growth rates (mutant/WT). Define what counts as an "essential gene."
8. **(i-b)** Identify the name and function of each essential gene found (check model annotations and/or EcoCyc).
9. **(i-c)** Give plausible explanations for why each is essential.
10. **(ii)** Switch the carbon source to acetate and redo the single-deletion analysis. Compare the general trend to glucose; identify essential genes common to both environments vs. specific to acetate, and explain why.
11. **(iii-a)** Run a complete double-gene-deletion study (original nutrient environment). What fraction of double knockouts are essential (lethal)?
12. **(iii-b)** Which genes appear in the largest number of essential double-knockout combinations? Why might that be?
13. **(iv)** Repeat the double-deletion analysis with acetate as the sole carbon source.
14. **(v)** Using results from (i) and (iii), identify the synthetic-lethal gene pairs (individually non-essential, jointly lethal). How many are there?
15. **(vi)** Pick a partially-essential gene (reduces growth but not to zero). Visualize its optimal flux distribution in Escher vs. wild type. Discuss and explain the differences.

---

## Project 5 [confirmed] — OptKnock & metabolic engineering

1. **(i)** Explain Flux Variability Analysis (FVA) and how it's used to find reaction flux ranges in constraint-based models.
2. **(ii)** Using the *E. coli* core model, what is the flux variability of acetate and succinate excretion at optimal growth? At 50% of optimal growth? Is secretion of these metabolites coupled to growth? Discuss.
3. **(iii)** In your own words, describe OptKnock — its purpose and underlying assumptions.
4. **(iv)** Using the brute-force `phonyOptKnock` function from `tbtFunctions.py`:
   - **(a)** Is `fva_min` or `fva_max` more useful for predicting acetate secretion?
   - **(b)** Run a single-knockout OptKnock search for acetate secretion. How many candidate mutants enforce acetate production at optimal growth? What is/are the best-performing mutant(s)?
   - **(c)** Repeat with double knockouts.
   - **(d)** Plot the production envelope (acetate secretion vs. growth) for wild type vs. a best-performing mutant from (b)/(c). Explain what the plot shows.
5. **(v)** Repeat (iv)(b)–(d) with succinate secretion as the target reaction.
6. **(vi)** Pick one of the best double-knockout mutants from (iv) or (v); visualize and compare its optimal flux distribution to wild type. Give a biochemical explanation for the mutant's higher secretion.
7. **(vii)** Explain Minimization of Metabolic Adjustment (MOMA) and its underlying assumptions. Simulate the MOMA flux distribution for your selected mutant; discuss the resulting growth rate and target-metabolite secretion flux. If MOMA production is lower than the FBA prediction, what could be done experimentally to improve the secretion flux?
8. **(viii)** Thraustochytrids accumulate ω-3 lipids under nitrogen depletion and growth cessation. Given what you've learned about OptKnock, discuss whether this method is applicable to identifying knockout mutants with increased lipid productivity in this case.
