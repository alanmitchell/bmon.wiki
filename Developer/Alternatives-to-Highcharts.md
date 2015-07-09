Here are some general notes and ideas on replacing Highcharts and Highstock with open-source alternatives.

A number of comments on JavaScript charting packages at: https://news.ycombinator.com/item?id=5400477 (Lots of praise for HighCharts).

[Great article comparing Python Web Visualization Libraries](http://nipunbatra.github.io/2014/04/comparing-python-web-visualization/).

* [Bokeh](http://bokeh.pydata.org/en/latest/index.html) is designed to handle large datasets.  Built by the people who built Anaconda.  No easy way to toggle series through legend clicks.
* [Plotly](https://plot.ly/).  Very nice, but not open source.  If your site is public, it may be Free to use??
* [NVD3](https://nvd3-community.github.io/nvd3/).  Has clickable legend items to toggle series.
* [Flot](http://www.flotcharts.org/).  Pretty nice.  Does have a date/time axis.  Can toggle series.
* [Chart.js](http://www.chartjs.org/).  Lots of GitHub downloads.  Doesn't seem to have a Scatter chart, or also don't see anything related to Date axes.
* [morris.js](http://www.oesmith.co.uk/morris.js/)
* [Rickshaw](http://code.shutterstock.com/rickshaw/)
* [jqPlot](http://www.jqplot.com/)
* [gRaphaël](http://g.raphaeljs.com/)
* [YUI charts](http://yuilibrary.com/yui/docs/charts/)
* [Polychart.js](http://polychartjs.com/)

[A list of JavaScript Charting Packages](http://www.sitepoint.com/top-10-jquery-graphs/)

Potential Replacement for HighStock: [dygraphs](http://dygraphs.com/).  Handles very large data sets but has somewhat cumbersome handling of multiple series with differing X-axis values (like the wireless sensor data).