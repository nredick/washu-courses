---
title: A probabilistic classifier for olivine CPO
author: Nathalie Redick
date: 2026-12-02
description: Final paper presentation for EEPS 5534
keywords: [CPO, deformation, olivine]

# header: "EEPS 5534 - Interior of the Earth"
# footer: Nathalie Redick
# footer: "[`Back to Contents`](#2)"

marp: true
theme: castle-blue
paginate: true
# transition: fade

size: 16:9
lang: en
math: mathjax

bibliography: /Users/nathalieredick/repos/research/vault/Library.bib
---

<!-- _class: title -->

# A physically-informed, multidimensional probabilistic classifier for olivine CPO
Nathalie Redick
<!-- 2026/12/02 -->

---
<!-- * BACKGROUND * -->
<!-- footer: Background -->
<!-- _class: split-right -->
# Seismic anisotropy records **deformation** in the Earth's interior

Olivine makes up ~60% of the upper mantle by volume
=> we expect olivine to **dominate observed seismic anisotropy**

![h:400px](../figures/skemerInferringUppermantleFlow2016-fig1.png)
*Skemer & Hansen, 2016*

---
# Olivine deforms along **slip systems** that define a **CPO**

![h:500px](../figures/skemerInferringUppermantleFlow2016-fig4.png)
*Skemer & Hansen, 2016*

<!-- **CPO**: crystallographic preferred orientation -->

<!-- ![left](../figures/hansenReviewMechanismsGenerating2021-fig3.png)
![right h:300px](../figures/karatoGeodynamicSignificanceSeismic2008-fig6.png) -->

---
<!-- _class: split-right -->
# Different fabrics develop depending on the **local conditions**

- temperature
- pressure
- stress
- water content
- silica activity
- oxygen fugacity

![right h:550px](../figures/hansenReviewMechanismsGenerating2021-fig3.png)
*Hansen et al., 2021*

---
# And microphysical processes control the **speed** and **mechanisms** of fabric development

<!-- - dislocation vs. diffusion -->

| Process                        | Effect on CPO                                                         |
| ------------------------------ | --------------------------------------------------------------------- |
| Dislocation creep              | Builds and strengthens the fabric                                     |
| Grain boundary sliding   | Weakens or randomizes the fabric                                      |
| Grain boundary migration | Hard-orientation grains consume soft ones, which reorients the fabric |
| Subgrain rotation | New grains form => can strengthen or disperse the fabric          |

<!-- > these are not independent of the environmental conditions -->

---
# The dominant olivine CPO fabric determines **how deformation can be interpreted** from seismic anisotropy

![h:500px](../figures/karatoGeodynamicSignificanceSeismic2008-fig8b.png)
*Karato et al., 2008; modified after Kneller et al., 2005*

---
# These fabrics include **A, B, C, D, E,** and **AG** types

![h:500px](../figures/karatoGeodynamicSignificanceSeismic2008-fig3.png)
*Karato et al., 2008; modified after Jung et al., 2006*

---
# To predict the fabric, most models use maps based on environmental conditions

<!-- ![center h:500px](../figures/karatoGeodynamicSignificanceSeismic2008-fig4.png)
*Karato et al., 2008* -->

![h:500px](../figures/bernardRelationshipsOlivineCPO2019-fig1.png)
*Bernard et al., 2019*

<!-- * MOTIVATION * -->
---
<!-- footer: Motivation -->
# However, natural and experimental samples indicate that **water and stress alone cannot uniquely determine the resultant fabric**

<!-- while the map is still useful as a first-order approximation... -->

- B-type CPO may occur across a wide range of mantle conditions (Bernard et al., 2019)
- Low water at high pressure can produce B- or C-type (Couvy et al., 2004; Raterron et al., 2009)—used to think only under high water conditions

> “... we do not see evidence that olivine CPO is primarily determined by water content and differential stress magnitude” (Bernard et al., 2019)

---
<!-- _class: side-by-side -->
# These traditional fabric maps are **deterministic** and **low-dimensional**

<!-- ![alt text](../figures/karatoGeodynamicSignificanceSeismic2008-fig4.png)

![alt text](../figures/karatoGeodynamicSignificanceSeismic2008-fig6.png) -->

<div class="two-imgs">
  <figure>
    2D Fabric Map (stress vs. water)
    <img src="../figures/karatoGeodynamicSignificanceSeismic2008-fig4.png" alt="Karato et al., 2008" />
    <figcaption>Karato et al., 2008</figcaption>
  </figure>
  <figure>
    3D Fabric Map (+temperature)
    <img src="../figures/karatoGeodynamicSignificanceSeismic2008-fig6.png" alt="Karato et al., 2008" />
    <figcaption>Karato et al., 2008</figcaption>
  </figure>
</div>

<!-- * PROPOSED METHODOLOGY * -->
---
<!-- footer: Proposed Methodology -->
# Solution: train a **probabilistic classifier** on compiled samples

<!-- ```drawio
<mxfile>
  <diagram id="-XhA1BIJHO9iyjVmPiRb" name="Page-1">
    <mxGraphModel dx="1151" dy="1930" grid="1" gridSize="10" guides="1" tooltips="0" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="850" pageHeight="1100" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <UserObject label="" mermaidData="{&#xa;  &quot;data&quot;: &quot;flowchart LR\n    A[Natural samples&lt;br/&gt;peridotites, xenoliths] --&gt; C\n    B[Experimental samples&lt;br/&gt;deformation experiments] --&gt; C\n    C[Compiled dataset] --&gt; D[Estimated conditions&lt;br/&gt;P, T, water, stress,&lt;br/&gt;strain geometry, grain size]\n    C --&gt; E[Quantitative fabric descriptors&lt;br/&gt;BA-index, fabric type,&lt;br/&gt;strength]\n    D --&gt; F[Probabilistic classifier]\n    E --&gt; F\n    F --&gt; G[Fabric probabilities&lt;br/&gt;with uncertainty]\n\n    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#111\n    classDef model fill:#fef3c7,stroke:#b45309,color:#111\n    classDef out fill:#dcfce7,stroke:#15803d,color:#111\n    class A,B,C,D,E data\n    class F model\n    class G out&quot;,&#xa;  &quot;config&quot;: null&#xa;}" id="16">
          <mxCell connectable="0" parent="1" style="group;transparentBounds=1;editIcon=1;lockedGroup=0;groupPadding=10;" vertex="1">
            <mxGeometry as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Natural samples&lt;br&gt;(peridotites, xenoliths)" mermaidId="n:A" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dbeafe;strokeColor=#1d4ed8;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Natural samples&#xa;peridotites, xenoliths" id="2">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#0050ef;strokeColor=#001DBC;fontColor=#ffffff;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="214" x="24" y="30" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Compiled dataset" mermaidId="n:C" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dbeafe;strokeColor=#1d4ed8;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Compiled dataset" id="3">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#a0522d;strokeColor=#6D1F00;fontColor=#ffffff;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="54" width="186" x="302" y="101" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Experimental samples from&lt;br&gt;deformation experiments" mermaidId="n:B" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dbeafe;strokeColor=#1d4ed8;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Experimental samples&#xa;deformation experiments" id="4">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#0050ef;strokeColor=#001DBC;fontColor=#ffffff;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="242" x="10" y="153" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Estimated conditions:&lt;br&gt;P, T, water, stress,&lt;br&gt;strain geometry, grain size" mermaidId="n:D" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dbeafe;strokeColor=#1d4ed8;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Estimated conditions&#xa;P, T, water, stress,&#xa;strain geometry, grain size" id="5">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#60a917, #dae538);strokeColor=#2D7600;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;fontColor=#ffffff;" vertex="1">
            <mxGeometry height="93" width="250" x="554" y="10" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Quantitative fabric descriptors:&lt;br&gt;strength indices, fabric type" mermaidId="n:E" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dbeafe;strokeColor=#1d4ed8;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Quantitative fabric descriptors&#xa;BA-index, fabric type,&#xa;strength" id="6">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#60a917, #dae538);strokeColor=#2D7600;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;fontColor=#ffffff;" vertex="1">
            <mxGeometry height="93" width="281" x="538" y="153" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="&lt;b&gt;Probabilistic classifier&lt;/b&gt;" mermaidId="n:F" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#fef3c7;strokeColor=#b45309;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Probabilistic classifier" id="7">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#d80073;strokeColor=#A50040;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="54" width="217" x="869" y="101" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Fabric probabilities&#xa;with uncertainty" mermaidId="n:G" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#dcfce7;strokeColor=#15803d;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Fabric probabilities&#xa;with uncertainty" id="8">
          <mxCell parent="16" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=#008a00;strokeColor=#005700;fontColor=#111;fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="199" x="1136" y="92" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:A-&gt;C#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.22;entryY=0;" mermaidBaseValue="" id="9">
          <mxCell edge="1" parent="16" source="2" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.22;entryY=0;" target="3">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="277" y="67" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:B-&gt;C#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.22;entryY=1;" mermaidBaseValue="" id="10">
          <mxCell edge="1" parent="16" source="4" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.22;entryY=1;" target="3">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="277" y="190" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:C-&gt;D#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=0.74;exitY=0;entryX=0;entryY=0.51;" mermaidBaseValue="" id="11">
          <mxCell edge="1" parent="16" source="3" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=0.74;exitY=0;entryX=0;entryY=0.51;" target="5">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="513" y="57" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:C-&gt;E#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=0.74;exitY=1;entryX=0;entryY=0.51;" mermaidBaseValue="" id="12">
          <mxCell edge="1" parent="16" source="3" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=0.74;exitY=1;entryX=0;entryY=0.51;" target="6">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="513" y="200" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:D-&gt;F#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.27;entryY=0;" mermaidBaseValue="" id="13">
          <mxCell edge="1" parent="16" source="5" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.27;entryY=0;" target="7">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="844" y="57" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:E-&gt;F#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.27;entryY=1;" mermaidBaseValue="" id="14">
          <mxCell edge="1" parent="16" source="6" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0.27;entryY=1;" target="7">
            <mxGeometry relative="1" as="geometry">
              <Array as="points">
                <mxPoint x="844" y="200" />
              </Array>
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:F-&gt;G#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.5;entryX=0;entryY=0.49;" mermaidBaseValue="" id="15">
          <mxCell edge="1" parent="16" source="7" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.5;entryX=0;entryY=0.49;" target="8">
            <mxGeometry relative="1" as="geometry">
              <Array as="points" />
            </mxGeometry>
          </mxCell>
        </UserObject>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>

``` -->

![alt text](../figures/proposed_workflow.png)

---
<!-- _class: split-right -->
# Training data will be sourced from a recent compilation by Bernard et al., 2019

- Bernard et al., 2019 compiled 510 total samples
- For each sample, they report fabric strength indices, modal composition, stress estimations, temperature ranges, grain size, and measured water content
- Train/test split will be pseudo-random, with whole localities held out for testing to prevent data leakage

![alt text](../figures/bernardRelationshipsOlivineCPO2019-fig2.png)
*Bernard et al., 2019*

---
<!-- _class: split-right -->
# Model will be **benchmarked** against widely accepted CPO models

![h:400px](../figures/hansenReviewMechanismsGenerating2021-fig7.png)
*Hansen et al., 2021*

- Compare accuracy and efficiency to existing models
- Ideally, “beat” predictions from the traditional water vs. stress map (baseline)

---
# The new model will have, of course, some limitations to consider

- Built on estimated *present* conditions, which will not include the effect of strain history
- Sampled fabrics are imbalanced, and may reflect biases in research interest rather than abundance (Bernard et al., 2019)
- Classifier can only find correlations between values, not determine causes

---
# The trained classifier will return fabric probabilities

```
(fabric: A, likelihood: XX%;
fabric: B, likelihood: YY%,
...)
```

Based on:
- Pressure
- Temperature
- Water
- Stress
<!-- - Strain geometry -->
- Grain size

<!-- * PROPOSED APPLICATIONS * -->
---
<!-- footer: Potential Applications -->
# Which can be incorporated into geodynamic models for more accurate predictions of fabric evolution

<!-- <div class="two-imgs">
  <figure>
    <img src="image-3.png" alt="Vedavyas et al., 2026" />
    <figcaption>Vedavyas et al., 2026</figcaption>
  </figure>
  <figure>
    <img src="image-5.png" alt="Fraters & Billen, 2021" />
    <figcaption>modified from Fraters & Billen, 2021</figcaption>
  </figure>
</div> -->

![h:400px](../figures/fratersImplementationUsabilityCrystal2021-fig7-mod.png)
*modified from Fraters & Billen, 2021*

- Models could determine a probability-weighted fabric based on instantaneous conditions at each node during model evolution

---
# They can also serve as a prior for seismic anisotropy inversions

![alt text](../figures/karatoGeodynamicSignificanceSeismic2008-fig10.png)
*Karato et al., 2008*

> At present, seismologists generally assume A-type fabric everywhere

---
# Or, to guide future laboratory experiments

- Classifier uncertainty maps where fabric is **poorly constrained**
- Future experiments should target those conditions first
- New data could be used to tune/improve the classifier

<!-- * EXPECTED OUTCOMES * -->

---
<!-- footer: Anticipated Outcomes -->
# The outcome should be **better-calibrated predictions** with **quantified uncertainty**

| | Traditional map | Proposed classifier |
|---|---|---|
| **Inputs** | Water content & stress, sometimes temperature | Pressure, temperature, water, stress, strain geometry, grain size |
| **Output** | One fabric per region | Probability for each fabric |
| **Boundaries** | Sharp | Gradual |
| **Uncertainty** | Not represented | Quantified |
| **Intermediate fabrics** | Not represented | Captured by mixed probabilities |

---
# And, it can show which factors matter most and where data are poorly constrained

- Can use predicted probabilities to determine which fabrics we have less confident correlations for
- Use the model results to evaluate feature importance