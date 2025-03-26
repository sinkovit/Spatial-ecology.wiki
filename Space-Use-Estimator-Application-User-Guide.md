### <h4>This following describes how to use the application to estimate animals&#39; space use. This guide covers all steps to complete analyses, from loading data through downloading results. &nbsp;If you are using the container version of this application, please see our <a href="https://github.com/sinkovit/Spatial-ecology">GitHub README</a>&nbsp;for info on setting up your own Stadia Maps key.</h4>

<h2><a id="toc" name="toc"></a>Table Of Content (TOC)</h2>

<ul>
	<li><a href="#starting_app"><strong>Starting app</strong></a></li>
	<li><strong><a href="#loading_data">Loading data</a></strong></li>
	<li><a href="#viewing_data"><strong>Viewing data</strong></a></li>
	<li><a href="#quitting_app"><strong>Quitting app</strong></a></li>
	<li><a href="#appendix"><strong>Appendices</strong></a>
	<ul>
		<li><strong><a href="#data_format">Data format</a></strong></li>
		<li><a href="#projects"><b>Projects</b></a></li>
	</ul>
	</li>
</ul>

<p>&nbsp;</p>

<h3><a id="starting_app" name="starting_app"></a>STARTING APP (<a href="#toc">TOC</a>)<img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:Screenshot_2025-02-04_at_2.34.36_PM.png" style="width: 300px; height: 125px; float: right; margin-left: 1rem;" /></h3>

<p>You can start the space use estimator application from the main menu near the upper right by clicking on the &quot;<strong>Space Use Estimator</strong>&quot; drop-down menu and select &ldquo;<strong>Launch application</strong>&rdquo;:</p>

<h3><a id="loading_data" name="loading_data"></a>LOADING DATA (<a href="#toc">TOC</a>)</h3>

<p>After launching the application, the first step is to load your data. &nbsp;In the &quot;<strong>Data</strong>&quot; tab on the left side, you have 3 options on how to load your data:&nbsp;</p>

<ol>
	<li>
	<p><strong>Your computer (</strong>see <a href="#data_format">Data format appendix</a> for the support file format)</p>
	</li>
	<li><a href="http://movebank.org"><strong>Movebank</strong></a>: an online platform&nbsp;for archiving and sharing animal tracking data. &nbsp;To load data from Movebank, you need to have a Movebank account, know the study ID and have permission to access the study data. &nbsp;Permission are set by the data owner on the Movebank platform and can vary significantly across data sets so you may be required to first logging into Movebank directly to accept licensing terms, which can vary significantly across data sets.</li>
	<li><strong>Gateway</strong>: files in your SEG workspace</li>
</ol>

<p>When loading data files from your computer or the gateway, the data file <strong>must</strong> contain&nbsp;the Coordinate system (Latitude/Longitude or Universal Transverse Mercator (UTM)) and Datum parameters. &nbsp;Furthermore, if UTM is selected, the user must enter a zone and select a datum. The zone may include a &ldquo;N&rdquo; or &ldquo;S&rdquo; designation, but it is not required. For example, &ldquo;11&rdquo; and &ldquo;11N&rdquo; would both be valid. Currently, a&nbsp;zone must be entered, even if the data file contains a zone column. &nbsp;Once the path to the data file, coordinate system, and datum have been selected, clicking the &ldquo;<strong>Load</strong>&rdquo; button will load the data into the app.</p>

<p>Data loaded from Movebank always contains latitudes and longitudes so you do not need to select a coordinate system. &nbsp;Once you specify your Movebank username, password and study ID, clicking the &ldquo;<strong>Load</strong>&rdquo; button will load the data into the app. &nbsp;The app will save your info for future use. &nbsp;If you are having trouble loading the data from Movebank, it may be caused by one or more of the following conditions:</p>

<ul>
	<li>Movebank server - occasionally Movebank servers or data retrieval service&nbsp;will undergo maintenance or have problems and not be useable. &nbsp;Also, the Movebank server may throttle the data requests and deny a request; if this happens, you can wait a bit and try to load the data again.</li>
	<li>Data permission issue - depending on the license set by the&nbsp;owner of the data, you may need to <a href="https://www.movebank.org/cms/movebank-login">login on the Movebank platform</a>, request permission to access the data and also accept the license <strong>before</strong> you can retrieve the data with the SEG app.</li>
	<li>Data formatting issue - on rare occasions, there are errors loading some studies. &nbsp;If you would like us to help you debug the problem, <a href="https://uccommunityhub.hubzero.org/support/ticket/new">submit a support ticket</a> and <strong>be sure to include the study ID</strong> of the data you are trying to retrieve.</li>
</ul>

<p>Files that are loaded from your computer or Movebank can be saved to your SEG workspace for future use. &nbsp;This can be helpful when working with data that will be processed over the course of multiple sessions since the user will not need to retransfer data to the SEG. Storing data on the SEG can also help you to organize your work by keeping files in a subdirectory you&#39;ve specified.</p>

<p><img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:unnamed.png" style="width: 450px; height: 359px; float: right; margin-left:1rem;" />Once your data has been successfully loaded, you can save your data files within your home folder hierarchy or to your projects (see appendix &ldquo;Projects&rdquo; for more info).&nbsp; When you click on the &ldquo;<strong>Save</strong>&rdquo; button, a file browser will appear and you can choose either your <strong>Home</strong> or <strong>Volume</strong> (project) folders from the drop-down menu near the top and optionally change the filename on the lower right and then lastly click on the &quot;<strong>Save</strong>&quot; button on lower right:</p>

<p style="clear:right;">&nbsp;</p>

<h3><a id="viewing_data" name="viewing_data"></a>VIEWING DATA (<a href="#toc">TOC</a>)</h3>

<p><img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:Screenshot_2025-01-15_at_2.13.36_PM.png" style="width: 500px; height: 256px; float: right; margin-left:1rem;" />Once the data has been loaded, a&nbsp;&quot;<strong>Summary</strong>&quot; (one record per animal) tab will be displayed at the bottom of the app. &nbsp; This summary information is included so that the user can get a quick overview of the data, compare the relative spatial extents of the animals and estimate the sizes of the files that will be generated using the BBMM. &nbsp;This information&nbsp;includes:</p>

<ul>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">Easting and Northing minimum and maximum values, which identify the lower left and upper right most points from the dataset(latitude/longitude, if provided, are automatically converted to UTM coordinates).</p>
	</li>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">MCP Area, which presents the spatial extent of the location data for an animal as calculated from the Minimum Convex Polygon (MCP) , with options to display units as square meters (m2), hectares (ha) or square kilometers (km2). This provides an approximate area of the data, and should not be used as the area of the home range: this can be calculated in later steps with the package.</p>
	</li>
	<li>Grid dimensions, which provides approximate extend of a rectangular grid that encompasses all the data for that animal used in the Brownian Bridge Markov Model (BBMM) at different cell sizes of 30m, 60m, 100m, and 300m, for example.</li>
</ul>

<p>The complete data can be seen by selecting the &ldquo;<strong>All</strong>&rdquo; tab. This option is provided to confirm that data has been loaded and processed correctly. The column names will not necessarily correspond to those in the input file and instead reflect calculated and renamed quantities for internal use by the SEG.</p>

<h4>Estimating Space Use</h4>

<p>After loading and inspecting the data, the user can then estimate two different space use estimators: Minimum Convex Polygon (MCP) and Brownian Bridge Movement Model (BBMM) by choosing the respective tab on the left side.</p>

<h5>Minimum Convex Polygon (MCP)</h5>

<p>Although criticized as an estimator of space use, the MCP&nbsp;can potentially be useful for providing a quick glance at the data, identifying outliers, and finding animals with potentially overlapping ranges. The MCP is calculated as the smallest polygon encompassing a set of points in a plane and having the property that all internal angles are less than or equal to 180 degrees. We recommend that data be inspected first using the MCP before proceeding to more computationally intensive methods.</p>

<p><img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:unnamed16.png" style="width: 500px; height: 208px; float: right; margin-left:1rem;" />To calculate space use with the MCP, from the &quot;<strong>MCP</strong>&quot; tab:</p>

<ol>
	<li>Choose one or more animals to display by selecting the appropriate row(s) in the summary table (rows will be highlighted in blue)</li>
	<li>Set <strong>Display</strong> to show the polygon and telemetry points or just the telemetry points</li>
	<li>Set <strong>Display zoom</strong>&nbsp;which specifies&nbsp;the buffer of the outer extent of the display. For example, a value of 100 m will place a 100 m buffer around the outermost extent of the MCP home ranges.</li>
	<li>Clicking the &ldquo;<strong>Plot</strong>&rdquo; button.</li>
</ol>

<p>The area of the display is set to the smallest rectangle containing the data for the selected animals, plus a buffer that is applied at all four boundaries. &nbsp;The resolution of the map is set automatically based on the area of the display. This allows for sufficient level of detail for animals that travel over small distances, while avoiding the import of excessive amounts of map data for animals with large spatial extents. Note that the GIS capabilities of the SEG are limited and we make no attempt to fully replicate advanced GIS systems.</p>

<h5>Brownian Bridge Movement Model (BBMM)&nbsp;</h5>

<p><img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:unnamed49.png" style="width: 500px; height: 395px; float: right; margin-left:1rem;" />The BBMM can be used to estimate 2D home ranges. 2.5D (for terrestrial animals that occupy mountainous terrain) and 3D (for aerial animals) home range capabilities is planned to be added in the future. The BBMM input parameters are described below.</p>

<ul>
	<li>
	<p><b>Dimensions</b>: dimensionality of the home range calculation; currently limited to 2D, with 2.5D and 3D to be implemented later (default: 2D)</p>
	</li>
	<li><b>Variance</b>: location error variance in the xy-dimensions (default: 25 meters)</li>
	<li><b>Max time</b>: maximum time&nbsp;allowed between successive locations if the movement step is to be used in computing the density. &nbsp;If the time between successive telemetry locations is greater than this value, then the BBMM will not estimate space use between those two locations, and will begin estimating the BBMM with the next pair of locations that are below this threshold. Note that all successive locations less than the threshold are used in estimating the overall utilization distribution. &nbsp;The app will automatically calculate a default value.</li>
	<li><b>Cell size</b>: size of grid cells (default: 0 meters). &nbsp;<b>The choice of cell size is critical!</b> The calculations can be very time consuming, so we recommend choosing a large value to start and gradually reducing the cell size until the desired resolution is attained. A typical starting value might be 50-100 m for terrestrial animals and 1000-2000 m for avian species. To help with the selection of the cell size, the summary table shows the grid dimensions that would result from cells of size 30, 60, 100 and 300 m.</li>
	<li><b>Buffer</b>: amount of space added to the grid in each direction beyond the rectangle encompassing all the data for the selected animal (default: 1000 meters)</li>
	<li><b>Cumulative probabilities</b>: comma separated list of probabilities for displaying the&nbsp;image contours (default: 0.99, 0.95, 0.90, 0.75, 0.5, 0.0). &nbsp;The values can appear in any order and are automatically sorted by the app before rendering display.</li>
	<li><b>Show map background</b>: if checked, BBMM results are displayed on a map; otherwise, the &ldquo;classic&rdquo; defaults are used (UTM coordinates, red-green scale, and white background)</li>
</ul>

<p>To generate the home range, select an animal from the summary listing (row will be highlighted in blue) and click the &ldquo;<strong>Plot</strong>&rdquo; button. Unlike the MCP, calculations are limited to one animal at a time. &nbsp;After a plot is generated, you can save the output by checking the <strong>Save output files</strong> box. &nbsp;Then you can choose to save the raster and/or shape files for either the current animal or all animals for which the home range had been calculated. &nbsp;The file naming convention is [basename]-[animal-id].[ext], with the basename derived from the input file name and the standard extensions used for the raster (asc) and shapefiles (cpg, dbf, prj, shp, shx).</p>

<p>BBMM calculation and display notes:&nbsp;<img alt="bad BBMM plot" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:unnamed60.png" style="width: 300px; height: 293px; float: right;" /></p>

<ul>
	<li>Results of the calculations are cached. Therefore, toggling the &ldquo;<strong>Show map background</strong>&rdquo; option or modifying the &ldquo;<strong>Cumulative probabilities</strong>&rdquo; only affects the data display and does not trigger a new calculation.</li>
	<li>If you change any of the following parameters: Variance, Max time, Cell size, and/or Buffer, you will need to click on the &quot;<strong>Plot</strong>&quot; button again to get new calculation</li>
	<li>Plotting errors will occur if not all contours, lines connecting points of constant density, fit on the display (see example on right). If this happens, either reduce the outermost cumulative probability density or increase the buffer.</li>
</ul>

<p style="clear:right;">&nbsp;</p>

<h3><a id="quitting_app" name="quitting_app"></a>QUITTING&nbsp;APP (<a href="#toc">TOC</a>)&nbsp;</h3>

<p dir="ltr"><img alt="" src="https://uccommunityhub.hubzero.org/groups/spaceuseecology/File:Screenshot_2025-02-04_at_1.52.40_PM.png" style="width: 52px; height: 54px; float: right;" />You should quit your application session when done so that the shared compute resource can be freed up for other users. &nbsp;You can also use this option to stop analyses from running. &nbsp;To quit, click&nbsp;on the power icon on the upper right corner.&nbsp; When your session ends, you will be taken to your account dashboard.&nbsp;&nbsp;</p>

<hr />
<h3><a id="appendix" name="appendix"></a>APPENDICES</h3>

<h3><a id="data_format" name="data_format"></a>Data format&nbsp;(<a href="#toc">TOC</a>)</h3>

<p>The variation in data formats presents one of the biggest challenges in the implementation of the SEG. This section describes how the SEG handles custom data formats. We suggest that you try loading your data first and refer to this section if you encounter errors since we put considerable effort into making the SEG as accommodating as possible.</p>

<p dir="ltr">The basic information that <strong>should</strong> be included in the input file are:</p>

<ol>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">id &ndash; this column provides a unique number for each individual animal in the dataset. &nbsp;</p>

	<p>If an animal identifier column is not provided, the assumption is made that all data in the file is for a single animal. In this case, an identifier field will be automatically created and populated with a value of &lsquo;1&rsquo;. The SEG accepts both integer and string identifiers and a single file can mix the two. For example, the set of identifiers &ldquo;124, 125a, 125b, 126&rdquo; would be valid.</p>

	<p>The animal identifier column must have one of the following names:</p>

	<ul>
		<li>id, Id, ID, identifier, Identifier, IDENTIFIER</li>
		<li>individual-local-identifier, individual_local_identifier, individual.local.identifier</li>
		<li>local-identifier, local_identifier, local.identifier</li>
	</ul>
	</li>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">time &ndash; this <strong>required</strong> column provides the time between sequential telemetry locations.</p>

	<p>While simple tools such as the MCP only need spatial coordinates, we assume that the app will be used primarily for home range calculations and therefore require that time data be provided. The times can be either be timestamps or cumulative time (in minutes). If the latter, the first time point does not need to be zero.</p>

	<p>For timestamp data, we currently handle the standard POSIX time format (e.g., &ldquo;2006-12-30 08:00:00.000&rdquo;) and month/day/year hours:minutes (e.g., &ldquo;7/11/2009 6:01&rdquo;). We assume that the time zone is UTC since other time zones that involve daylight savings time can be problematic &ndash; times between 2:00 am and 3:00 am during the transitions to or from daylight savings time cannot be unambiguously converted to standard Linux time (seconds since midnight 1/1/1970).</p>

	<p>The time column must have one of the following names:</p>

	<ul>
		<li>t, T, time, Time, TIME</li>
		<li>timestamp, Timestamp, TIMESTAMP, date, Date, DATE</li>
		<li>datetime, Datetime, DATETIME</li>
		<li>date_time, Date_Time, DATE_TIME</li>
		<li>CummulTime, CUMMULTIME</li>
	</ul>

	<p>If multiple columns matching one of these names is present, the cumulative time (CummulTime or CUMMULTIME) takes precedence</p>
	</li>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">x &ndash; <strong>required</strong> column of spatial x locations or longitudes</p>
	</li>
	<li aria-level="1" dir="ltr">
	<p dir="ltr" role="presentation">y &ndash; <strong>required</strong> column of spatial y locations or latitudes</p>
	</li>
</ol>

<p>There is flexibility in how these data columns can be labeled in the input file.&nbsp;Additional fields are ignored;&nbsp;this means that you can safely include other information in your data file (annotation, notes, GPS device, etc.)</p>

<p>Input data must be plain text, with fields separated by commas (.csv) or whitespace (.txt). Column headers must be provided but can appear in any order. For example, &ldquo;x,y,t,id&rdquo;, &ldquo;id,t,x,y&rdquo; and &ldquo;t,x,id,y&rdquo; are all acceptable.</p>

<p>Home range calculation require that the data set contain animal locations and some type of timestamp information. If the file contains information for multiple animals, an animal id is needed to distinguish the animals. The time and id fields are described in more detail below.&nbsp;</p>

<p>(<a href="#toc">TOC</a>)</p>

<h3><a id="projects" name="projects"></a>Projects&nbsp;(<a href="#toc">TOC</a>)</h3>

<p dir="ltr">SEG provides the ability to create projects so you can group files together and optionally share them with other users.&nbsp; You can also save your uploaded and Movebank data to your project workspace.</p>

<p dir="ltr">For instructions on how to create your projects and manage sharing, see <a href="https://help.hubzero.org/documentation/22/users/projects">documentation</a> on the Hubzero help page.</p>
