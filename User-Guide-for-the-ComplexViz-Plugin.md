# User Guide for the ComplexViz Plugin

## Installation
The plugin can be installed from the Plugin Manager in Pathvisio.

The plugin adds a side panel _"Components"_ and a menu item _"ComplexViz Options"_ to the Data tab of the menu bar. The menu item is disabled and only gets enabled when expression data is loaded. 

## Usage
### Components tab in the side panel
When a pathway is opened in PathVisio, clicking on any complex node displays the complex components of the clicked complex node in the side tab _“Components”_. When data is uploaded, the data is also visualized on these complex component nodes. Next to the complex components nodes is a list of buttons with the names of the complex components. Clicking these buttons displays the back page with the cross references of the clicked complex component on the bottom half of the side panel from all mapped databases, and the data if so loaded.
### Complex node context menu
Complex component nodes for each complex node are arranged on the lower edge of the main pathway. Right clicking on a complex node in the main pathway displays the context menu which contains the option _“Highlight complex components”_. Clicking this option highlights the complex components of that complex on the bottom of the pathway.
### Load data
For instructions on how to load data in PathVisio, consult the main Pathvisio Users guide ([Using experimental data in pathvisio](http://www.pathvisio.org/documentation/using-experimental-data-in-pathvisio/)).
After data is loaded, the _“ComplexViz options”_ option become available in the **Data** tab of the menu bar. Clicking it opens a window with the following three functions:
Mark complex components 
Choosing this option allows the user to choose a colour for the border of each complex node. The same colour border appears around the corresponding complex components along the bottom edge of the pathway.
### Percent scores
Calculate the percentage of complex components fulfilling user defined criteria for each complex. These criteria can for instance be p-value or fold change. A table is displayed that shows the calculation for each complex. The data can be saved s a text file. The percentage calculated for each complex can be visualized on the complex node using colour rule or colour gradient.

### Text label
Ticking this option displays text labels on complex nodes. The text label can be the name or the ID of the complex and the font is fully customizable.