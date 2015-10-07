## User Guide for the ComplexViz Plugin

### Installation
The plugin can be installed from the Plugin Manager in Pathvisio.

The plugin adds a side panel _"Components"_ and a menu item _"ComplexViz Options"_ to the Data tab of the menu bar. The menu item is disabled and only gets enabled when expression data is loaded. 

### Highlighting Complex Components
#### Components tab in the side panel
When a pathway is opened in PathVisio, clicking on any complex node displays the complex components of the clicked complex node in the side tab _“Components”_. When data is uploaded, the data is also visualized on these complex component nodes. Next to the complex components nodes is a list of buttons with the names of the complex components. Clicking these buttons displays the back page with the cross references of the clicked complex component on the bottom half of the side panel from all mapped databases, and the data if so loaded.

![Components Pane](https://github.com/pennatula/ComplexViz/blob/master/website/images/ComponentsPane.png)

#### Complex node context menu
Complex component nodes for each complex node are arranged on the lower edge of the main pathway. Right clicking on a complex node in the main pathway displays a context menu which contains the option _“Highlight complex / components”_. Clicking this option highlights the complex components of that complex on the bottom of the pathway. 

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/Screenshot%20from%202015-10-07%2015:06:46.png)

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/Screenshot%20from%202015-10-07%2015:05:47.png)

Right clicking on a complex component node in the bottom of the pathway also displays the same context menu containing the option _“Highlight complex / components”_. Clicking this option highlights the complex node to which this component belongs on the main pathway. 

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/Screenshot%20from%202015-10-07%2015:07:21.png)

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/Screenshot%20from%202015-10-07%2015:06:32.png)

### Visualizing data
#### Load data
For instructions on how to load data in PathVisio, consult the main Pathvisio Users guide ([Using experimental data in pathvisio](http://www.pathvisio.org/documentation/using-experimental-data-in-pathvisio/)).

After data is loaded, the _“ComplexViz options”_ option become available in the **Data** tab of the menu bar. Clicking it opens a window with the following three functions:

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/complexVizPlugin.png)

#### Mark complex components
Choosing this option allows the user to choose a colour for the border of each complex node. The same colour border appears around the corresponding complex components along the bottom edge of the pathway.

#### Percent score calculation and visualization
Calculate the percentage of complex components fulfilling user defined criteria for each complex. These criteria can for instance be p-value or fold change.
> **Calculation**

> x = No. of components that meet the user defined criterion

> y = Total no.of components

> Percentage = (x/y) * 100

**Mock data for complex components**

    ID  |  logFC |  Pvalue |  Complex
  ------|--------|---------|----------
  1234  |  1.5   |  0.01   | Complex A
  7653  |  0.5   |  0.06   | Complex A
  3452  |  0.9   |  0.03   | Complex A
  7546  |  1.7   |  0.02   | Complex B
  8465  |  1.0   |  0.08   | Complex B

**User defined criterion**
logFC >=1.5 AND Pvalue <= 0.05

**Complex A Percentage calculation**
x = 1
y = 3 
Percentage = (1/3)* 100 = 33%

**Complex B Percentage calculation**
x = 1
y = 2 
Percentage = (1/2)* 100 = 50%

    Complex    |  Score 
  -------------|--------
    Complex A  |  33   
    Complex B  |  50   
  
A table is displayed that shows the calculation for each complex. The data can be saved s a text file. The percentage calculated for each complex can be visualized on the complex node using colour rule or colour gradient.

#### Text label
Ticking this option displays text labels on complex nodes. The text label can be the name or the ID of the complex and the font is fully customizable.

![](https://github.com/pennatula/ComplexViz/blob/master/website/images/complexcolours.png)
_Complexes highlighted with the same colour and percent scores visualized on complex nodes. Complexes with a percent score higher than 25 are coloured in blue the rest dark gray._

Dataset : [Download]
(https://github.com/pennatula/ComplexViz/blob/master/website/data/GEO2R_processing_%20request.pgex)

Bridge file : [Download](http://bridgedb.org/data/gene_database/pre-release/Release80/Hs_Derby_Ensembl_80.bridge)
