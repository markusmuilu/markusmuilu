## Markus Muilu

Master's student in Machine Learning, Data Science and AI at Aalto University.
ML engineer at Synergi, working on energy forecasting and optimisation. Based in Helsinki.

I build things that run unattended, then measure whether they actually work.

**NBA prediction system**: predicts every NBA game twice, once early and once an hour before
tip-off after the injury report, and logs both before the game starts. The main model is a
PyTorch network over each team's players (Deep Sets), running on Fly.io next to a logistic
regression kept as a shadow. This season 67.0% of 327 games right; on the 2025-26 backtest
log loss 0.590 against 0.606 for the regression. The same service predicts the Finnish leagues
from the public results pages: [`Predicting-Nba`](https://github.com/markusmuilu/Predicting-Nba)

**Building automation**: replaced a house's failed control computer with a Raspberry Pi
and AppDaemon layer driving 24 heating zones over Modbus. Running in production. The
bridge is published: [`fidelix-modbus-bridge`](https://github.com/markusmuilu/fidelix-modbus-bridge)

**Blueprint Evidence** (Junction 2026, built solo in a weekend): answers questions about
construction drawings (IFC, CAD, PDF, scans) and marks the evidence on the drawing. 84.8% right
on a 39,807-question test split: [`blueprint-evidence`](https://github.com/markusmuilu/blueprint-evidence)

**Basketball computer vision**: RF-DETR fine-tuned on NBA broadcast footage, ByteTrack for
tracking, 0.561 mAP on a held-out split. Players and referees are detected well; the ball and
jersey numbers are the weak classes, which is what box score statistics would need. Unfinished:
[`basketball-cv`](https://github.com/markusmuilu/basketball-cv)

**Bachelor's thesis**: gym exercise recognition from wrist, leg and pocket sensors. LightGBM
against Random Forest, macro F1 0.889 at the wrist, graded 5:
[`gym-exercise-recognition`](https://github.com/markusmuilu/gym-exercise-recognition)

More, including the live NBA and Finnish basketball pages, at [markusmuilu.page](https://markusmuilu.page)
