---
title: Introduction
layout: default
nav_order: 3
output:
  github_document:
    toc: true
    toc_depth: 3
---

##########**UNDER CONSTRUCTION**##########

# Introduction
Background as to what sero-surveillence is, what it does, and steps to interpret multi-pathogen, multiplex datasets

## Table of contents
* [Serology](#serology)
  * [Sero-epidemiology](#sero-epi)
* [Multiplex serology](#multiplex)
* [Applications of multiplex serology](#applications)
* [Seroanalytics](#seroanalytics)
* [Relevant publications](#papers)


## Serology
Antibodies, also known as immunoglobulins (Ig), are produced by the immune system in response to exposure to antigens in the form of infections or vaccinations. 
One way to study and ultimately eliminate some diseases is through antibody analysis. There are multiple antibodies produced after this exposure, with IgG being the longest lasting isotype. It wanes but slower than other isotypes and often plateaus at detectable levels. IgG levels accumulate with re-exposure to the antigen, making it a useful tool for historical epidemiological surveillance by revealing past infections even after the pathogen is cleared. 
The COVID-19 pandemic amplified interest in analysing serological biomarkers[Arora et al., 2021](https://www.sciencedirect.com/science/article/pii/S1473309920306319?via%3Dihub), with a heightened focus on measuring the presence of various circulating pathogens [Bastard et al., 2022](https://www.nature.com/articles/s43856-022-00230-4), [Moss et al., 2018](https://www.ajtmh.org/view/journals/tpmd/85/2/article-p229.xml)[Haselbeck et al., 2022](https://www.mdpi.com/2076-0817/11/7/732). Since infections do not always manifest symptoms, many cases often go unreported through traditional surveillance methods [Menezes et al., 2025](https://www.sciencedirect.com/science/article/pii/S0966842X24003226?via%3Dihub). Serology enhances a study's power and precision by identifying individuals who were infected but exhibited mild symptoms or were asymptomatic [Wu et al., 2022](https://www.thelancet.com/journals/eclinm/article/PIIS2589-5370(22)00002-5/fulltext). Additionally, this approach is valuable as it provides a longer-term view of exposure than polymerase chain reaction (PCR) or rapid diagnostic tests (RDT) [Drakeley and Cook, 2009](https://www.sciencedirect.com/science/chapter/bookseries/abs/pii/S0065308X09690059).

### Types of antibodies and their utility
- There are 5 different types of immunoglobulins in humans. IgM produces first but quickly wanes after the infection is cleared. IgG is the longest lasting isotype
- [(Metcalf et al., 2016)](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(16)30164-7/fulltext)

Serology, what it is, and what it can tell us  
 

### Sero-epidemiology
- Traditional surveillance methods often miss asymptomatic and mild cases 
- By integrating serology, we can capture transmission in a population often missed. 
- reference book chapter - Examples of applications of serology as an epidemiological tool(https://link.springer.com/chapter/10.1007/978-3-031-76448-6_6)
[Serology as a Tool to Assess Infectious Disease Landscapes and Guide Public Health Policy](https://www.mdpi.com/2076-0817/11/7/732)

## Multiplex serology
- A sample is added to a well containing colour-coded beads pre-coated with the antigen of interest. The antibodies in the sample bind to the bead and a detection antibody allows for the signaling of binding. The average magnitude of the signal for the beads in a well are reported as the median fluorescence intensity. The MFI value is proportional to levels of the antibody in the sera, so a higher MFI values likely represent some kind of exposure
- multiple antigens either from a single pathogen or multiple pathogens
- assays sensitive as ELISAs and becoming increasingly established
- MBA
  

## Applications of multiplex serology
There are many applications of multiplex multi-pathogen serology from mapping prevalence, to evaluating interventions, to understanding immune dynamics across populations. This section will highlight a few publications show casing the use of multi-pathogen multiplex serology.

1. [Estimate seroprevalence of NTDs in Malaysia](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2022.924316/full)  
Multiplex serology has been used to establish the prevalence of 6 neglected tropical diseases in Malaysia. When combining the serology with survey information, the researchers found risk factors associated with each pathogen. They noted that across the pathogens, age was the most consistent risk factor, with exposure generally increasing over time. Socio-economic status was also important, as individuals with higher wealth tended to have lower exposure for several diseases. Risk also varied by ethnicity, gender, and certain behaviors, such as going to the forest. Geostatistics maps were produced to show the sero-prevalence of each antigen.  

2. [Evaluate the impact of bed net distribution on burden of lymphatic filariasis and human malaria in Mozambique](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0006278)  
Multi-pathogen multiplex serology has been used to assess the impact of bed nets distribution on malaria and lymphatic filariasis in Mozambique. In this example, two cross-sectional household surveys were conducted with both collecting dried blood spots before bed net distribution and one year later. The bed net campaign did not achieve enough coverage to decrease P. falciparum Rapid Diagnostic Test positivity. However, serological analysis revealed notable intervention impacts. Using multiplex serology, community bed net use was associated with reduced seropositivity for two malaria antigens. Additionally, there were significant decreases in P. malariae antigen seroconversion rates. This illustrates the enhanced sensitivity of multiplex serological approaches for intervention evaluation.  

3. [Identify geographic factors of malarial focal spots in very low transmission settings in the Amazon](https://www.nature.com/articles/s41598-024-52239-5)  
In the Peruvian Amazon, multiplex serology confirmed extremely low malaria transmission in a setting where microscopy and PCR detected no active infections. Despite this, low but measurable seropositivity revealed ongoing exposure patterns, particularly in older individuals and in villages farthest from health facilities. Spatial analyses identified hot spots of transmission in remote areas.  

4. [Identify immunological interactions](https://www.researchgate.net/publication/394338266_Assessing_the_effect_of_malaria_exposure_history_on_tetanus_antibody_waning_rates_among_children_in_Jinja_and_Tororo_Districts_Uganda)  
Multiplex serology has also been used to study immune interactions. In Uganda, antibodies to the tetanus toxoid waned faster in children living in high-malaria transmission areas, suggesting that malaria exposure may influence vaccine-derived immunity and potentially inform booster timing.  

5. [Assess immunity gaps](https://www.nature.com/articles/s41467-025-65957-9)  
In a post-pandemic respiratory study, young children experienced larger drops in antibody levels to multiple respiratory diseases during COVID-19 restrictions and showed faster waning across multiple respiratory pathogens, demonstrating how multiplex platforms can assess population-level immunity debt.  






## Seroanalytics
Unravelling the historic exposure of a pathogen through serology is a multi-step process that is broadly visualized through this pipeline created by the Seroanalytics Hub from Johns Hopkins. 

![Figure 1: Seroanalytics pipeline](https://github.com/mikamalouf/sero_wiki/blob/main/images/seroanalytic_pipeline.png)
- sample collection
- lab (preprocess)
- defining seropositivity (binary cutoff and cutoff free approaches)  
[Serodynamics: A primer and synthetic review of methods for epidemiological inference using serological data](https://www.sciencedirect.com/science/article/pii/S1755436524000677)

**Other papers**  
[Toolkit for Integrated Serosurveillance of Communicable Diseases in the Americas](https://www.paho.org/en/documents/toolkit-integrated-serosurveillance-communicable-diseases-americas)  
A toolkit made by the Pan American Health Organization to help with the design, analysis, interpretation, and use of integrated sero-surveys to aid in surveillance and disease elimination.

[Multiplex bead assays enable integrated serological surveillance and reveal cross-pathogen vulnerabilities in Zambezia Province, Mozambique](https://www.nature.com/articles/s41467-025-62305-9)  
Gold standard of multi-pathogen multiplex analyses.  

[Characterising spatial patterns of neglected tropical disease transmission using integrated sero-surveillance in Northern Ghana](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0010227)  
Mapping of multiple pathogens in a single map.  


**examples**  
- enteric  
  [Enteropathogen antibody dynamics and force of infection among children in low-resource settings](https://elifesciences.org/articles/45594)
- malaria  
- NTD  
- VPDs  
- [Measuring changes in transmission of neglected tropical diseases, malaria, and enteric pathogens from quantitative antibody levels](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0005616)

Elimination setting
  Trachoma
  [Characterizing trachoma elimination using serology](http://nature.com/articles/s41467-025-60581-z)
  

***Cholera***   
[Identifying Recent Cholera Infections Using a Multiplex Bead Serological Assay](https://journals.asm.org/doi/10.1128/mbio.01900-22)   
[Clinical surveillance systems obscure the true cholera infection burden in an endemic region](https://www.nature.com/articles/s41591-024-02810-4)   
