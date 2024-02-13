Model Description

The developing model aims to facilitate the understanding of the behavior of the intestinal microbiota and the exchange of metabolites in different sections of the intestines in 1-month-old infants subjected to different types of feeding.

### Model Assumptions

- Control volume: The control volume under study corresponds to the space within the walls of the intestines, between the beginning of the small intestine and the end of the large intestine.
- Distribution of intestinal microbiota: The intestinal microbiota is found in four environments: duodenum, jejunum, ileum, and large intestine, reflecting differences in size and nutrient absorption in the real system.
- Piston flow bio-reactors: Each section of the intestine is modeled as a piston flow bio-reactor (PFR) with a constant square cross-section. The cross-section simplifies the simulation using the R library: BacArena.
- Differences between environments: The only differences between the environments are their dimensions and the metabolites exchanged.
- Longitudinal diffusion is insignificant: Metabolite diffusion along the longitudinal axis of each PFR is insignificant compared to the flow of matter through the intestines.
- Negligible differences in physical properties: Differences in physical properties, such as viscosity and diffusivity of nutrients, between intestinal fluid and water are negligible.
- Steady-state: The flow and composition of material within the control volume change with position but remain constant over time. Both bacteria and nutrients are continuously fed into the control volume.
- Flow balance analysis: Flow balance analysis describes the dynamics of different bacterial groups in the intestinal microbiota.
- Diffusion as the limiting step: Metabolite diffusion along dimensions perpendicular to the flow limits and defines its absorption in the intestinal walls and its consumption by the microbiota.

### Model Limitations

- Flow balance analysis does not consider kinetic limitations.
- BacArena only considers two dimensions, and they are Cartesian.