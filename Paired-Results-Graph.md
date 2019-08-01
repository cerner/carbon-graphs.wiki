# Paired Results Graph

| Requirement      | Test Plan Tracing |
| ----------- | ----------- |
| **Legend**      |        |
| A legend shall display for each graph and include a label for each data series that makes up a specific graph.   [CH10252017.41]    | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The consumer shall have the option to disable the legend if the consumer provides only a single data series.  [CH10252017.42]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The consumer shall have the option to hide the legend if the consumer provides only a single data series.  [CH10252017.43]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The legend shall display the data series in the sequence the consumer provides them.   [CH10252017.44]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The graph generated will display the data points in the same sequence as in the legend.   [CH10252017.45]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The corresponding symbol/color will display for each data series in the legend.   [CH10252017.46]     | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084)      | 
| The symbol/color indicator shall: - Display to the left of the label.  [CH10252017.47] - Display as a toggle button.     [CH10252017.48] - Display symbol centered in the button.      [CH10252017.49]| [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| The consumer shall have the ability to display or hide a data series on the graph by toggling the symbol within the legend.   [CH10252017.50]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| A data series will be on by default.    [CH10252017.51]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| When a data series is turned on: -  Display that data series line bold in the graph. [CH10252017.54] - Display all other data series lines with a lower opacity of 20%. [CH10252017.55] **Note**: The data series line shall be faded in the background but will still be view-able. [CH10252017.56]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| Upon hover of a data series label for a data series within the legend that is turned on:  [CH10252017.54]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| All data series lines other than the hovered upon shall be faded in the background but will still be view-able.  [CH10252017.55]      | [Test ID: 435084 MPD-W-1-000000129585- Fusion Graphing - Gantt Chart](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=435084) |
| **Grid Lines**      |  |
| If the display of horizontal grid lines was defined by the user, the grid lines shall display lined up with the tick marks on the primary Y-Axis.   [CH10252017.57]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259) |
| The system shall allow the consumer to display vertical lower step grid lines. [CH09122018.05] **Note**: Lower step grid lines are considered the default vertical grid line. Note: Lower step grid lines are considered the default vertical grid line.     |  <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L758> |
| If the display of vertical lower step grid lines was defined by the user, the grid lines shall display lined up with the tick marks on the X-Axis.   [CH10252017.58]      | <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L464> |
| The system shall allow the consumer to display vertical midpoint grid lines. [CH09122018.02]      | <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L758> , <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L464>||
| The system shall not display a tick mark on the X-Axis for a vertical midpoint grid line. [CH09142018.01]      | <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L758> , <https://github.cerner.com/Geneva/carbon-graphs/blob/598d4ec6801f17df1ece8599a685492288a03deb/src/test/controls/Gantt/Gantt-spec.js#L464>|
| The system shall darken the lower step grid line if the consumer displays midpoint grid lines or upper step grid lines. [CH09122018.01]| Test Plan Tracing |
| The system shall allow the consumer to display vertical upper step grid lines. [CH09122018.03]      | Test Plan Tracing |
| The grid lines shall display lined up with a tick mark on the X-Axis. [CH09122018.04]      | Test Plan Tracing |
| **Y-Axis**      |  |
| The line-graph shall support the display of one Y-Axes.   [CH10252017.59]      | Test Plan Tracing |
| The graph will supply and display both a Min and a Max for the Y-Axis.    [CH10252017.60]      | Test Plan Tracing |
| The time-series graph shall have the option for the consumer to define if a second Y Axis is displayed.   [CH10252017.61]      | Test Plan Tracing |
| The system shall require the consumer to provide labels for each Y Axis.    [CH10252017.62]      | Test Plan Tracing |
| If a second Y-Axis is defined to display, the second Y-Axis shall display on the right side of the graph.    [CH10252017.63]      | Test Plan Tracing |
| The tick marks on the Y-Axes shall be generated based on the range(s) supplied by the consumer.    [CH10252017.64] **Note:** d3 will automatically generate these ticks based on these ranges      | Test Plan Tracing |
| The system shall allow the consumer to enable padDomain for the Y and Y2 axis. [CH01232019.01] **Note:** padDomain shall be enabled by default, but when disabled, the axis will start at 0.      | Test Plan Tracing |
| If the consumer provided a label and all data series share a single Y-Axis, the consumer provided label will display.    [CH10252017.66]      | Test Plan Tracing |
| The corresponding symbol(s) will display for each Y-Axis label. [CH02082019.01] | Test Plan Tracing |
| The system shall display symbol(s) on the line below the Y Axis label.  [CH02082019.05]      | Test Plan Tracing |
| The system shall display a single symbol for each individual data series for Y-Axis labels.  [CH02082019.06]      | Test Plan Tracing |
| The system shall require the consumer to define which data variables will display on which y-axis.   [CH10252017.67]      | Test Plan Tracing |
| Upon hover of a data series on the legend, the system shall:  - Fade all symbols other than the one hovered upon within the legend [CH02132019.01]| Test Plan Tracing |
| Y-Axis Reference Line      |  |
| If the Y Axis contains negative values, the graph shall display reference line at 0. [CH07312018.01]      | Test Plan Tracing |
| The reference line shall be displayed as a horizontal line that spans the width of the graph. [CH08222018.01]      | Test Plan Tracing |
| The consumer shall have the option to disable axis range rounding for the X axis and both Y axes. [CH01312019.01]      | Test Plan Tracing |
| **X-Axis**      |  |
| The graph will support the display of one X-Axis.    [CH10252017.70]      | Test Plan Tracing |
| The X-Axis shall display at the bottom of the graph.     [CH10252017.71]      | Test Plan Tracing |
| The time-series graph view model shall:- Have the option for the consumer to define a date/time range to display date/time intervals on the x-axis.    [CH10252017.75] - Have the option for the consumer to explicitly define their own tick values on the x-axis.    [CH10252017.76]- Have the option for the consumer to define if a label is displayed for the x-axis.    [CH10252017.77]      | Test Plan Tracing |
| Timeline shall only a timeline series to be defined for the x-axis. [BF11062018.01]      | Test Plan Tracing |
| If the consumer defines a date/time range for the x-axis, the system will determine the appropriate number of ticks on the x-axis.    [CH10252017.78]      | Test Plan Tracing |
| The number of ticks will be responsive based on the graph width. [CH10252017.79]      | Test Plan Tracing |
| If the consumer defines a date/time range for the x-axis, the first tick on the x-axis shall be the start of the date range defined and the last tick on the x-axis shall be the end of the date range defined.    [CH10252017.80]      | Test Plan Tracing |
| The above requirement is true regardless of whether or not data exists for the start of the range.     [CH10252017.81]  For Example, if the first data point does not occur until halfway through the range defined, you will have a blank space between the first tick mark up until where the first data point is plotted.  
**Note:** The start and end tick marks will always be represented, but may not be explicitly labeled in all instances.  This is due to a d3 limitation.      | Test Plan Tracing |
| If the consumer defines a date/time range for the x-axis, the date shall display only once for each day the range encompasses.   [CH10252017.82]   For Example: If the date/time range is from Yesterday 1900 to Today 1600, yesterday's date shall display with 1900 on the first tick mark and then shall display today's date with the tick mark that includes the time that crosses into today. | Test Plan Tracing |
| If the consumer defines  a date/time range for the x-axis, the system shall display the year only once for each year the range encompasses.   [CH10252017.83] For Example: If the date/time range is from December 30, 2016 to January 2, 2017, the year 2016 will only display with the first tick mark for December 30th and then the year 2017 will display only for first tick mark that includes 2017.      | Test Plan Tracing |
| The system shall allow the consumer to select x-axis orientation. [CM12202018.01]      | Test Plan Tracing |
| The system shall display x-axis on either top or bottom based on consumer selection. [CM12202018.02]       | Test Plan Tracing |
| **Data Point**      |  |
| A data point shall be plotted for each numeric value for the item(s) that make up the graph. [CH10252017.84]
**Note:** A data point is a specific value that is represented by a single symbol on the graph.      | Test Plan Tracing |
| Each data point shall be represented in the appropriate position corresponding with the X-Axis.   [CH10252017.85]      | Test Plan Tracing |
| Each data point shall display in the appropriate position corresponding with the correct Y-Axis.     [CH10252017.86]      | Test Plan Tracing |
| The system shall connect the High and low data points with a line.   [CH10252017.106]      |  [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259)|
| The system shall allow a High or a  Low to be plotted alone.     [CH10252017.108]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259) |
|  If a data point is plotted alone, there will be no line present.     [CH10252017.109]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259)|
| Upon selection of a data point, the system shall highlight the data point pair.     [CH10252017.110]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259)|
| Clicking on a data point will result in the display of a pop-up.      [CH10252017.111]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259) |
|  The contents of the pop-up shall be defined by the consumer.     [CH10252017.112]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259) |
| The Pop-up can include the following information: -Date/Time    [CH10252017.113] -High Value    [CH10252017.114] -Mid Value     [CH10252017.115] -Low Value     [CH10252017.116]      | [Test ID: 399259 MPD-W-1-12961275266 -MPages Fusion Graphing Control](td://td_validation_tests.ip.qualitycenter.cerner.com/qcbin/TestPlanModule-00000000395028973?EntityType=ITest&EntityID=399259) |
| If multiple data points exist in the same position, the system shall stack the symbols on top of each other based on the order they are displayed in the legend.    [CH10252017.89]      | Test Plan Tracing |
| The system shall display the first item at the top of the legend on the bottom.    [CH10252017.90]      | Test Plan Tracing |
| The system shall display the last item in the legend on the top.    [CH10252017.91]      | Test Plan Tracing |
| When a data point is selected, the system shall highlight the data point by adding an indicator around the data point.    [CH10252017.92]      | Test Plan Tracing |
| The selection of a single data point shall trigger a pop-up.     [CH10252017.93]      | Test Plan Tracing |
| The content of the pop-up shall be defined by the consumer.      [CH10252017.94]      | Test Plan Tracing |
| The Pop-up can include the following information: - Result Value    [CH10252017.95] - Unit of Measure (if present)    [CH10252017.96] - Normalcy Indicator (if present)       [CH10252017.97] - Modify Indicator (if present)     [CH10252017.98] - Comment Indicator (if present)     [CH10252017.99] - Date/Time     [CH10252017.100] - - The Date/Time within the popup will be consistent with the Date/Time on the X-Axis.    [CH10252017.101]      | Test Plan Tracing |
| If a data point exists that is above or below the defined Max and Min Y-Axes ranges (i.e. an outlier), the system shall - Display the outlier(s) above or below the view-able area of the graph.    [CH10252017.102] - Display a vertical scroll bar on the right side of the graph.    [CH10252017.103]      | Test Plan Tracing |
| If the 2nd Y-Axis is present, the system shall display the vertical scroll bar to the right of the 2nd Y-Axis.  [CH10252017.104]      | Test Plan Tracing |
| If a vertical scroll bar is present, the system shall allow the ability to scroll up or down to view the outlier(s).    [CH10252017.105] | Test Plan Tracing |
| **Regions**      |  |
| The system shall allow the consumer to indicate a reference range (Region) for the data points. [CH02052018.01]      | Test Plan Tracing |
| The system shall display regions (if provided) for the data set.  [CH02052018.02] **Note:** A data set is a collection of data points that are related, and can be connected by a single line.      | Test Plan Tracing |
| The system shall display region face up by default. [CH02052018.03]      | Test Plan Tracing |
| When a data type is toggled off within the legend, the system shall remove the region. [CH02052018.04]      | Test Plan Tracing |
| When data type is toggled off within the legend, and legend item is hovered upon, the region will not display. [CH02052018.05]      | Test Plan Tracing |
| **Non-Contiguous Data**      | |
| If null data is sent for Y-axis for a particular data point, the system shall end the line at the previous data point. The system shall create a new line with the next valid data point received. [CH02202018.03]      | Test Plan Tracing |
| **Criticality Indicators**      | Test Plan Tracing |
| Critiality Indicators shall be available for the following graph types: - Line        [CH07112019.01]       | Test Plan Tracing |
| The system shall allow the consumer to display an indicator for critical data points. [CH02052018.17]      | Test Plan Tracing |
| The indicator will display as a red ring around the data point. [CH02052018.18]      | Test Plan Tracing |
| Criticality indicators shall display by default. [CH02052018.19]      | Test Plan Tracing |
| Upon hover of legend items, the system shall display the corresponding criticality indicators. [CH02052018.22]      | Test Plan Tracing |