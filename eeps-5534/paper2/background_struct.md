The background section has to show reviewers that your classifier is needed, that it is feasible, and that you know the data well enough to build it. Here is what I'd include, in a logical order.

## 1. Olivine fabric fundamentals
- **Slip systems to fabrics.** Explain how dislocation slip systems, such as (010) and (001), produce A-, B-, C-, D-, E- and AG-type fabrics. Keep this short and include a pole-figure schematic. Your Bernard figure may already cover it.
- **Fabric to seismic anisotropy.** Connect the CPO to elastic anisotropy and to shear wave splitting. Show how different fabrics give different splitting patterns, such as fast direction parallel versus perpendicular to flow. This is the link that makes fabric identification matter.

## 2. What controls fabric type
- **The standard map.** Cover the evolution from Jung et al. 2006 and Karato et al. 2008 to Bernard et al. 2019. State its assumptions and where it is known to fail.
- **Variables beyond the map.** Review the evidence for temperature, pressure, grain size, strain, melt, deformation mechanism and starting fabric. Hansen et al. 2021 is a good anchor.
- **Recent lab results.** Include results from the last several years: diffusion-creep fabrics, type-B fabric from antigorite dehydration, torsion studies at high strain, and the role of grain boundaries. These show the picture is still changing, which justifies a data-driven approach.

## 3. How natural samples and models disagree
- Show where natural peridotite fabrics don't fit the experimental map. Oman harzburgites are a recent example.
- Show how numerical models (D-Rex, VPSC, ELLE) treat fabric type. Many assume one fabric or a fixed set of slip-system strengths.
- Describe subduction-zone SWS observations that single-fabric models can't explain, such as trench-parallel versus trench-perpendicular splitting. This is your motivating case.

## 4. State of ML in this space
- ML for mineral physics and petrology, and for EBSD and fabric analysis.
- What is missing: no existing probabilistic fabric classifier takes multiple variables.
- Why a probabilistic approach suits the problem. Experiments are sparse and noisy, and fabric boundaries are gradational.

## 5. Data, which is where reviewers will push hardest
- **Sources.** Which experiments and natural-sample datasets you'll compile.
- **Coverage.** Known gaps in temperature, pressure, water content and strain.
- **Standardization.** How you'll handle inconsistent fabric labels, units, water-content calibrations and CPO metrics (J-index, BA-index and similar).
- **Imbalance and bias.** Some fabric types are far better represented in experiments than others. Say how you will validate despite this.

## 6. Gaps and a bridge to the aims
Close with a short paragraph listing the specific gaps the background exposed, and tie each one to a proposed aim.

## Practical notes
- Organize it by the problem each part sets up, not as a literature review. Every subsection should lead toward the classifier.
- Reserve the heaviest citation weight for sections 2 and 5. They carry the justification and the feasibility case.
- Give preliminary results or a pilot dataset if you have one, even a small compilation. NSF reviewers weigh this heavily for data-driven projects.