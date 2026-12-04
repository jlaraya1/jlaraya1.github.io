---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    id: papers
    content:
      title: 'Recent Publications'
      text: |-
        - Neira, M., Georgiades, P., Proestos, Y., Economou, T., **Araya, J.**, Malas, S., et al. (2026). Climate change and thermal stress in cattle: Global projections with high temporal resolution. *PLOS Climate*, 5(1), e0000761. [DOI](<https://doi.org/10.1371/journal.pclm.0000761>)
        - Georgiades, P., Economou, T., Proestos, Y., **Araya, J.**, Lelieveld, J., & Neira, M. (2025). Global projections of heat stress at high temporal resolution using machine learning. *Earth System Science Data*, 17, 1153–1171. [DOI](<https://doi.org/10.5194/essd-17-1153-2025>)
        - Hajat, S., Proestos, Y., **Araya-Lopez, J.-L.**, Economou, T., & Lelieveld, J. (2023). Current and future trends in heat-related mortality in the MENA region: a health impact assessment with bias-adjusted statistically downscaled CMIP6 (SSP-based) data and Bayesian inference. *The Lancet Planetary Health*, 7(4), e282–e290. [DOI](<https://doi.org/10.1016/S2542-5196(23)00045-1>)

        [All publications](publications/)
    design:
      columns: '1'
  - block: markdown
    id: talks
    content:
      title: 'Recent Talks'
      text: |-
        - **WMO TECO 2026**, Amsterdam: *A Framework for Quality Control and Data Restoration of Meteorological Data Over Cyprus Using Machine Learning Methods, WRF Data and High Performance Computing*
        - **EGU General Assembly 2025**: *Use of Synthetic Time Series Datasets for Quality Control of Meteorological Data*
        - **CARE-C Seminar** (May 18, 2025): *Reducing Collinearity Using PCA: A Case Study with Synthetic Datasets*

        [All talks and service](talks/)
    design:
      columns: '1'
---
