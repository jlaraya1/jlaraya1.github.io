---
title: 'Experience'
date: 2023-10-24
type: landing

design:
  spacing: '5rem'

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: resume-experience
    content:
      username: me
    design:
      # Hugo date format
      date_format: 'January 2006'
      # Education or Experience section first?
      is_education_first: false
  - block: markdown
    content:
      title: 'Technical Skills'
      text: |-
        | Area | Tools and methods |
        | :--- | :--- |
        | Machine learning | Regression, classification, deep learning, ensemble methods, feature engineering, time series analysis |
        | Programming | Python (pandas, NumPy, SciPy, scikit-learn, TensorFlow, Matplotlib, Django), R, SQL, Bash, Octave, Scilab, GnuPlot, ImageMagick, Hadoop, Spark |
        | Atmospheric and HPC | CDO, NCO, NCL, Ferret, WRF, CyTera, Git, Anaconda, Jupyter |
        | Data and instrumentation | PostgreSQL, Oracle, Grafana, Campbell Scientific AWS (Edlog, CR-Basic, LoggerNet), GIS |
    design:
      columns: '1'
  - block: markdown
    content:
      title: 'Languages'
      text: |-
        Spanish (native) · English (advanced, IELTS Academic 7.0) · Russian (intermediate) · German (basic)
    design:
      columns: '1'
---
