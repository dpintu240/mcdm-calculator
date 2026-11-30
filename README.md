# 🌍 Spatial MCDM Tools
### A Web-Based Decision Support Toolkit for Geospatial Research

**Spatial MCDM Tools** is a web-based Multi-Criteria Decision-Making (MCDM) toolkit developed to support spatial analysis, GIS-based modeling, and natural hazard susceptibility assessment. The platform provides nine widely used techniques: five criteria-weighting methods (AHP, Fuzzy AHP, Entropy, CRITIC and ANP) and four alternative-ranking methods (TOPSIS, SAW, VIKOR and COPRAS) for multi-criteria spatial decision-making.

The toolkit is designed to simplify the weighting process, support systematic research analysis, and provide useful inputs for GIS-based spatial modeling.

---

## 🚀 Live Demo

**Explore the Application:**  
[Spatial MCDM Tools – Live Website](https://dpintu240.github.io/mcdm-calculator/)

---

## 📌 Available Methods

### 1. Analytical Hierarchy Process (AHP)
A widely used subjective weighting technique based on pairwise comparisons of decision criteria.

**Key Features:**
- Pairwise comparison matrix construction (judgments from 1/9 to 9).
- Calculation of priority vectors and normalized criteria weights.
- Consistency Index (CI) and Consistency Ratio (CR) calculation.
- Evaluation of consistency in expert judgments.

### 2. Fuzzy Analytical Hierarchy Process (Fuzzy AHP)
An extension of the conventional AHP method that incorporates uncertainty and ambiguity in expert judgments.

**Key Features:**
- Pairwise comparisons using linguistic judgments (Saaty levels 1–9 and their reverses 1/2–1/9).
- Application of Triangular Fuzzy Numbers (TFNs).
- Buckley's fuzzy geometric mean method for fuzzy weight derivation.
- Centroid defuzzification and normalization of criteria weights.
- Consistency diagnostic (CI/CR) on the crisp Saaty matrix.

### 3. Shannon's Entropy Method
An objective criteria-weighting technique that determines the relative importance of criteria based on the information contained in the dataset.

**Key Features:**
- Min–max normalization with benefit/cost criterion types.
- Copy-and-paste of data blocks directly from Excel.
- Calculation of entropy values.
- Determination of degree of diversification.
- Derivation of objective criteria weights.
- Excel (.xlsx) export as one organised, step-by-step sheet with live formulas (click any cell to see the calculation).

### 4. CRITIC (CRiteria Importance Through Intercriteria Correlation)
An objective weighting technique that combines the contrast intensity (standard deviation) and the conflict (correlation) of the criteria.

**Key Features:**
- Min–max normalization with benefit/cost criterion types.
- Standard deviation and Pearson correlation matrix.
- Conflict, information content and objective weights.
- Alternative names and Excel paste support.

### 5. ANP (Analytic Network Process)
A subjective weighting technique that extends AHP by modelling the interdependence among criteria.

**Key Features:**
- Goal comparison matrix and one inner-dependence matrix per criterion (Saaty scale 1/9–9).
- Interdependence matrix W₂ and ANP weights w = W₂ × w₁.
- Consistency check (λmax, CI, CR) of every comparison matrix.

### 6. TOPSIS (Technique for Order of Preference by Similarity to Ideal Solution)
Ranks alternatives by their relative closeness to the ideal solution.

**Key Features:**
- Vector normalization and weighted normalized matrix.
- Ideal and anti-ideal solutions (benefit/cost aware).
- Euclidean separation measures and closeness coefficient.

### 7. SAW (Simple Additive Weighting)
Ranks alternatives by the weighted sum of linearly normalized criterion values.

**Key Features:**
- Linear max/min normalization for benefit and cost criteria.
- Weighted normalized matrix and total scores.

### 8. VIKOR (VIseKriterijumska Optimizacija I Kompromisno Resenje)
Ranks alternatives and proposes a compromise solution.

**Key Features:**
- Best/worst values, group utility S, individual regret R and index Q (strategy weight v).
- Compromise-solution check (acceptable advantage C1 and acceptable stability C2).

### 9. COPRAS (COmplex PRoportional ASsessment)
Ranks alternatives by proportional assessment of benefit and cost criteria.

**Key Features:**
- Weighted column-sum normalization, S⁺ and S⁻ sums.
- Relative significance Q and utility degree (%).

All calculators export a single, organised Excel sheet with live formulas, so every step can be checked in Excel.

### Single-file mode
`index.html` is a self-contained home page that **contains all nine calculators**: choose a method and it opens inside the same page (with a bar to switch quickly between methods, and the work in each method is kept while you switch). Every calculator is also published as its own page (`ahp.html`, `fuzzy-ahp.html`, `entropy.html`, `critic.html`, `anp.html`, `topsis.html`, `saw.html`, `vikor.html`, `copras.html`) and is linked from the home page ("Open as a separate page"). Direct links such as `index.html#/topsis` open a calculator immediately.

---

## 🛠️ Key Applications

The toolkit can support research and analytical workflows involving:

- Natural Hazard Susceptibility Mapping
- Flood Susceptibility Assessment
- Landslide Susceptibility Modeling
- Groundwater Potential Zone Mapping
- Site Suitability Analysis
- Environmental and Resource Management
- GIS-Based Multi-Criteria Decision Analysis

---

## 📖 How to Use

1. Visit the [Spatial MCDM Tools Homepage](https://dpintu240.github.io/mcdm-calculator/).
2. Select a weighting method (AHP, Fuzzy AHP, Entropy, CRITIC or ANP) or a ranking method (TOPSIS, SAW, VIKOR or COPRAS).
3. Enter the required pairwise comparison values, criteria dataset or decision matrix (with criteria weights for the ranking methods).
4. Run the calculation to obtain criteria weights or the ranking of alternatives.
5. Review the calculated results, download the Excel report and use the weights or rankings in your spatial modeling workflow.

The resulting criteria weights can be incorporated into GIS-based analysis using software and platforms such as **ArcGIS, QGIS, and Google Earth Engine (GEE)**.

---

## 💻 Technologies Used

- HTML5
- CSS3
- JavaScript
- GitHub Pages

---

## 👨‍🎓 Developer Information

**Pintu Das**  
Research Scholar  
Department of Geography  
Raiganj University, West Bengal, India

**Research Supervisor:**  
Dr. Prolay Mondal  
Assistant Professor  
Department of Geography  
Raiganj University, West Bengal, India

---

## 🎯 Project Objective

The primary objective of this project is to develop an accessible and user-friendly computational platform for determining criteria weights using established MCDM techniques. It aims to facilitate geospatial research, improve the efficiency of weighting procedures, and support GIS-based multi-criteria decision analysis.

---

## 📜 Citation and Acknowledgement

If you use this toolkit in academic research, please acknowledge the **Spatial MCDM Tools** project and cite the relevant methodological publications associated with the weighting techniques used in your study.

---

**Developed by Pintu Das**  
*Research Scholar, Department of Geography, Raiganj University*

*Supporting geospatial research through computational MCDM techniques.*
