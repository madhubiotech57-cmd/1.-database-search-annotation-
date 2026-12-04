# Task 2: Database Search and Sequence Annotation

## 1. Project Overview
This repository contains the query sequence, BLAST search parameters, annotation table of top homologous matches, and biological interpretation of the sequence hits.

---

## 2. Search Parameters Recorded
The query sequence was analyzed using the **NCBI BLAST** (Basic Local Alignment Search Tool) web interface with the following parameters:

* **Program:** `blastp` (Protein-Protein BLAST)
* **Database:** ClusteredNR (`clustered_nr`)
* **Algorithm:** `blastp` (protein-protein BLAST)
* **Query Length:** 147 amino acids
* **Expect Threshold (E-value):** `0.05`
* **Word Size:** `5`
* **Scoring Matrix:** `BLOSUM62`
* **Gap Costs:** Existence: `11`, Extension: `1`
* **Compositional Adjustments:** Conditional compositional score matrix adjustment

---

## 3. Annotation Table (Top 5 Matches)

| Rank | Accession ID | Protein Description | Organism | Query Cover | E-value | Per. Ident |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | `NP_000509.1` | Hemoglobin subunit beta | *Homo sapiens* | 100% | 1e-103 | 100.00% |
| 2 | `XP_001164488.1` | Hemoglobin subunit beta | *Pan troglodytes* | 100% | 1e-103 | 100.00% |
| 3 | `NP_001157485.1` | Hemoglobin subunit beta | *Gorilla gorilla* | 100% | 4e-103 | 99.32% |
| 4 | `NP_001036094.1` | Hemoglobin subunit beta | *Macaca mulatta* | 100% | 3e-97 | 94.56% |
| 5 | `NP_032246.2` | Hemoglobin subunit beta-1 | *Mus musculus* | 100% | 2e-80 | 80.27% |

---

## 4. Biological Interpretation of Hits

1. **Sequence Identification:** 
   The unknown query sequence shows a **100% sequence identity** and **100% query coverage** with **Hemoglobin subunit beta (HBB)** in *Homo sapiens* (`NP_000509.1`). This confirms the query is the human beta-globin protein.

2. **Statistical Significance (E-value):** 
   The E-values for the top matches range from `1e-103` to `2e-80`. Since these values are extremely close to zero, the alignments are statistically significant and not due to random chance.

3. **Evolutionary Conservation:** 
   * Great apes (*Pan troglodytes* and *Gorilla gorilla*) share **99%–100% sequence identity** with the human sequence, reflecting close evolutionary relatedness.
   * More distantly related mammals like *Macaca mulatta* (94.56%) and *Mus musculus* (80.27%) still maintain high sequence similarity, showing that the beta-globin gene is evolutionarily conserved across vertebrates due to its essential role in oxygen transport.

4. **Functional Annotation:** 
   Hemoglobin subunit beta combines with alpha-globin subunits to form adult hemoglobin (HbA), which is responsible for transporting oxygen from the lungs to peripheral tissues in red blood cells.
