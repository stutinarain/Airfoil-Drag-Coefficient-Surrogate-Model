# Airfoil-Drag-Coefficient-Surrogate-Model

# Description
Surrogate models are lightweight alternatives to expensive CFD simulations. Instead of running a full simulation every time, we can train a model on existing CFD data and use it for fast predictions.

This project focuses on the Boeing KC-135 winglet airfoil. We took the airfoil coordinate data, ran CFD to generate polar parameters (Cl, Cd, Cm, etc.), and trained regression models on that polar data to predict drag coefficient at any given angle of attack.
The coordinate data has 75 points. The polar data was generated at Reynolds number 1,000,000 and Ncrit 9, covering all available angles of attack rather than just one fixed value.

Coordinates: https://m-selig.ae.illinois.edu/ads/coord_updates/kc135winglet.dat

Polar data: http://airfoiltools.com/polar/details?polar=xf-kc135winglet-il-1000000


