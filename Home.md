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
: Text file containing models' log-evidence in the same order of _ModelXX.txt_

### Using evidence_plotter
`from evidence_plotter import plotter`

`fig = plotter('model.txt','evidence.txt','legend_of_plot')`

`fig.plot()`

If no error occurred, plot will be saved as '_legend_of_plot.pdf_'
![](https://github.com/antolonappan/Bayesian-Evidence-Plotter/blob/master/legend_of_plot.png)

### Plotter 
`plotter(model_file,evidence_file,plotlabel,lw_ref=0.3,lw_bf=0.2,bf_x=0.2,bf_y=0.2,color='r')`
* *model_file* : File containing model names.
* *evidence_file* : File containing log evidence values.
* *plotlabel* : Legend of the plot, for example data used for comparing models.
* *lw_ref (optional)* : Line width of reference dashed line.
* *lw_bf (optional)* : Line width of verticle line.
* *bf_x (optional)* : x-axis correction for placing Bayes factor values.(0.1<bf_x<0.4)
* *bf_y (optional)* : y-axis correction for placing Bayes factor values.(0.1<bf_y<0.4)
* *color (optional)* : Color of evidence points('r','g','b')

### How to read plot
For a particular model, if the evidence point is above the reference dashed line the Bayes factor tells the evidence of that model against the reference model, else it's the evidence of the reference model against that model. For evidence scale, please refer _Jeffrey's scale_