---
title: "Building a Custom Vertical Gel Electrophoresis System"
date: 2026-12-13
lastmod: 2026-12-23
draft: 
categories:
    - EXPERIMENT
tags:
    - Molecular Biology
---
## Why did I start
Since my first year in Cai lab, Mini-PROTEAN Tetra&reg; (Bio-Rad) had been the only system I used to perform protein electropherosis. It is obvious that this system is perfect and convinient for most of the standard electrophoresis assays. However, I encountered several problems when I started to try new experiments.
- Insufficient seperation length for 2D SDS-PAGE to distinguish certain spot.
- I hope to achieve high resolution nucleic acids seperation across 100-1000 bp.
- I could only supply up to 15 samples up to 20 ul volumn at one run, but usually too few for screening multiple mutants.

They are majorily due to the insufficient available area (~ 85 × 85 mm) of the plate.

This drived me to find a proper system for these tasks. Years ago, date back to the first generation of Sanger sequencing, scientists used huge glass to seperate DNA. Such system is either thrown away or expensive to purchase a new one. So, after consulting with some experts who had co-exited with this system, I realized that it is possible to assemble a similar by myself in lab.
- Prof. Cai explained the key processes handling the huge gel electrophoresis system, which he observed in laboratory of Robertson. Also, Prof. Robertson told me that the large glass was just custom-made by local glass shop. Just soaping it finely before experiments.

Thus, after collecting parameters of frequently seen systems, I decided to made my vertical electrophoresis system 250  250 mm, with working area of ~ 200 × 200 mm.

## Material
|Component|Material|Specification|Qty|Subtotal (CNY)|(USD)|
|---|---|---|---:|---:|---:|
|Main chamber|Acrylic (PMMA)|Custom [detail](attachments/CAD_for_main_tank.dxf)|1|560|84|
|Glass plate|Float glass|250 × 250 × 3 mm/<br>250 × 230 × 3 mm|1|44|7|
|Spacer|Acrylic (PMMA)|250 × 20 × 1.8 mm|2|45|7|
|Electrode|Platinum|From *Mini-PROTEAN Tetra*|2|-|-|
|Gasket|Silicone|Custom 1[A](attachments/CAD_for_sealing_strip_A.dxf) + 2[B](attachments/CAD_for_sealing_strip_B.dxf)|1|90|13|
|Connector|Brass|From *Mini-PROTEAN Tetra*|2|-|-|
|Comb|PLA|3D Printed by *Bambu Lab H2C*; [1](attachments/CAD_for_1.8_1-well_comb-Body.stl)/[24](attachments/CAD_for_1.8_24-well_comb-Body.stl)-well|1|1|0.1|

**Design files:** **DXF** files for custom fabrication and **STL** files for 3D printing are available for download.

## Assembly and quality control
1. Tank Assembly
The acrylic panels were assembled (by producer) using acrylic solvent cement to form the upper and lower buffer chambers. Following assembly, the tank was left in a well-ventilated area to allow the volatile components of the acrylic cement to dissipate.

2. Electrode Installation
The electrodes were secured in place using hot-melt glue. LEGO Techinic&reg; like components were incorporated as auxilary supports for the electrical terminals.

3. Gel Casting
Before gel casting, the bottom and both sides of the glass plate assembly were sealed with transparent adhesive tape. Four binder clips were applied to each side of the assembly in a symmetrical arrangement to ensure a tight seal.

4. Quality Control
Prior to routine use, the assembled apparatus was inspected for structural integrity, leakage, and electrical safety. Its electrophoresis performace was subsequently evaluated using DNA samples in PAGE.

{{<figure
    default=true
    src="images/image1.jpg"
    alt="Electrophoresis tank"
    title="Fig.1 Custom-built electrophoresis tank."
    caption="Upper and lower chambers connected by gel in the middle. A 8% PAGE is running under 300 V."
    attr="**Photo by QHuang**"
>}}

## Acknowledgment
I thank Dr. Qiliang Cai, Mr. Feng Yu, Mr. Gaoshuai Zhang, and Dr. Erle Robertson for advice and technical support during the process.