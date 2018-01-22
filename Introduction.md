Welcome to the Deformable-Motifs wiki!

Application of the deformable motifs discovery algorithm, as described in [Daphne koller paper](http://ai.stanford.edu/users/koller/Papers/Saria+al:IJCAI11.pdf), to the stability analysis of human walking. See paper http://rsbl.royalsocietypublishing.org/content/10/9/20140405.

Using probability graphical models we infer the pattern in the gait data, namely the time series for the upper body and the foot position. We can then infer how the foot position depends on the state of the upper body (pelvis) state during the previous step, by building non-linear predictive models and extending the set-up in http://rsbl.royalsocietypublishing.org/content/10/9/20140405.

Data set consisting of the torso position and feet position for 10 subjects is given as an attachment to the M. Srinivasan paper.

This algorithm will then be optimized for applications in other areas such as finance (e.g., modelling series where a certain "momentum" is interspersed with non-repeating random walk), molecular biology (e.g., biochemical reactions data), medical diagnostics (ECG), etc.

