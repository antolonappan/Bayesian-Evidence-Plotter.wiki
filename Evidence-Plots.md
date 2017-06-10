### Welcome to the Bayesian Evidence Plotter wiki!
Bayesian statistics plays an important role in data analysis. Particularly in the case of model comparison, Bayesian evidence and Bayes factor determination are well-known methods. This python module can plot beautiful 2D plots, with the x-axis as models and y-axis as log evidence.For determining log evidence you can use _pymultinest_ or _nestle_.

### Installation
`git clone https://github.com/antolonappan/Bayesian-Evidence-Plotter.git`.

`cd Bayesian-Evidence-Plotter`.

`python setup.py install`

### Files required
* **ModelXX.txt**
: Text file containing models name or label each separated by a line. The user can include LaTex format here. **_First entry of this file must be the reference model with which Bayes factor is to be determined_**.

* **EvidenceXXX.txt**
: Text file containing models log-evidence in the same order of _ModelXX.txt_

### Using evidence_plotter
`from evidence_plotter import plotter`

`fig = plotter('model.txt','evidence.txt','legend_of_plot')`

`fig.plot()`

