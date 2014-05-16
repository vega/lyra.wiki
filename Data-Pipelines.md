![Lyra's Data Pipelines](http://idl.cs.washington.edu/static/images/projects/lyra/tutorials/pipelines.png)

Lyra's left hand panel lists data pipelines. A data pipeline allows you to import a raw data set _(B)_, apply a series of data transformations _(C)_, and construct scale functions _(F)_ that map data values to visual values. Pipelines are listed in the order they were created. To create a new pipeline, hit the `New Pipeline` button at the bottom of the panel _(G)_. Clicking a pipeline's name expands or contracts its inspector. Hovering over the pipeline name reveals two icons _(A)_: the pencil renames the pipeline, the minus deletes it. 

## Import a Raw Dataset

<table>
  <tr>
    <td width="33%">[[imgs/datasource.png]]</td>
    <td><p>Use the <code>From Source</code> dropdown menu to select a raw dataset to work with. Lyra comes pre-loaded with a number of example datasets to help you get started. To import a custom dataset, select <code>New Data Source</code>. </p>

    <p>In the popover, give your dataset a name. If you wish to input your data directly, select <code>Raw Values</code> and enter your data into the textbox. Otherwise, Lyra can load your raw dataset from a URL. Lyra currently supports tabular data (i.e. data organized into rows of records with named properties/columns) in either <code>json</code>, <code>csv</code>, or <code>tsv</code> formats.</p>

    <p>Lyra will load your raw data and prompt you to verify that the data types it inferred for each field are correct. Currently, Lyra supports <code>string</code>, <code>number</code>, <code>boolean</code> (<code>true/false</code>), and <code>date</code> data types.</p>
      </ul>
    </td>
  </tr>
</table>

## Data Table

The current output of the pipeline is always shown in the data table _(D)_. We transpose rows and columns, and paginate data, to make it easier to scan. Green fields are those found in the raw data set while yellow fields are those added subsequently (for example, through data transformations). By default, Lyra adds an `index` field that counts off data records, beginning with `0`. 

Fields can be dragged off the table and dropped over various elements in Lyra to establish data mappings. Viable drop targets include the cyan drop zones that appear on the visualization canvas when you begin dragging, or fields in property inspectors that are marked with a pale dot. 

## Data Transformations

To add a new data transformation to the pipeline, click the `New Transform` button _(E)_ and choose a transformation from the list. After filling out the transformation's properties, click `Add To Pipeline.` The transformation will now appear above the data table, which will have updated to reflect new data fields and values. 

<table>
  <tr>
    <td width="33%">[[imgs/filter.png]]</td>
    <td>
      <h3>Filter</h3>

      <p>This transformation removes unwanted items from the pipeline. Drag data fields into the <code>For</code> field to specify the filter conditions; items that meet this condition remain in the pipeline, items that do not are filtered out.</p>

      <p>The <code>For</code> field must contain an expression (using JavaScript syntax) that evaluates to <code>true</code> or <code>false</code>. All  JavaScript <code>Math</code> functions and constants are available (no prefix required), for example <code>PI</code> or <code>abs</code>.</p>

      <p><b>Note:</b> You cannot simply type the name of a data field into the <code>For</code> field. You must drag and drop it from the data table.</p> 
    </td>
  </tr>

  <tr>
    <td width="33%">[[imgs/sort.png]]</td>

    <td>
      <h3>Sort</h3>

      <p>Sort the data according to the field dragged to the `By` property in the specified `Order`.</p>
    </td>
  </tr>

  <tr>
    <td width="33%">[[imgs/formula.png]]</td>

    <td>
      <h3>Formula</h3>

      <p>The formula transform extends the dataset according to a calculation formula.</p>

      <p>Data fields can be dragged to <code>Formula</code> field to construct an expression for the formula (using JavaScript syntax). All  JavaScript <code>Math</code> functions and constants are available (no prefix required), for example <code>PI</code> or <code>abs</code>.</p>

      <p><b>Note:</b> You cannot simply type the name of a data field into the <code>Formula</code> field. You must drag and drop it from the data table.</p> 

      <p>In the <code>As</code> field, enter the name of the new field that will be populated using the calculated formula.</p>
    </td>
  </tr>

  <tr>
    <td width="33%">[[imgs/group_by.png]]<br /><br /><br />[[imgs/group_mark.png]]</td>

    <td>
      <h3>Group By</h3>

      <p>This transform organizes a dataset into "groups" or "facets".</p>

      <p>Multiple data fields can be dragged to the transform's <code>Fields</code> property. Once the transform is added to the pipeline, the data table is split into a tabbed view, one tab per group <i>(left)</i>.</p>

      <p>These data groups correspond to visual groups <i>(right)</i>, which are automatically generated by Lyra when a mark is set to use a grouped pipeline. A visual group's <code>Layout</code> property controls how it is spaced:  either uniformly across the canvas (<code>horizontally</code> or <code>vertically</code>), or using a custom layout (<code>overlap</code>).</p>

      <p>We get one visual group per data group and then, for marks within the visual group, one mark per data element within the data group. As a result, the group by transformation is an effective way for automatically generating <b>small multiple</b> displays.</p>
      <p>

      <p>Groups laid out horizontally or vertically can also be created more quickly by dragging a data field over the <i>group dropzones</i> which hug the edge of the current layer.</p>

      [[imgs/group_dropzone.png]]
    </td>
  </tr>

  <tr>
    <td width="33%">[[imgs/stats.png]]</td>

    <td>
      <h3>Statistics</h3>

      <p>Once a <i>group by</i> transformation is applied to a pipeline, a number of aggregate statistics can be calculated for numeric fields over each group separately.</p>

      <p>Once a data field is dragged to a property, hover over it and click the arrow. This displays a popover from which a statistic can be chosen. Lyra currently supports <code>count</code>, <code>min</code>, <code>max</code>, <code>sum</code>, <code>mean</code>, <code>median</code>, <code>variance</code>, and <code>stdev</code>.</p>
    </td>
  </tr>
</table>

## Scales

<table>
  <tr>
    <td width="33%">[[imgs/scale.png]]</td>

    <td>
      <p>Scales are a crucial building block in visualization design: they transform a <i>domain</i> of data values into a <i>range</i> of visual values (pixels, colors, sizes, shapes, etc.). </p>

      <p>When a data field is dropped over a mark property, Lyra tries to automatically infer a scale:</p>

      <ol>
        <li>If a related property already uses a scale, Lyra reuses it. For example, if a rect mark's X <code>Start</code> property uses a scale named <code>A</code>, dropping a field over the mark's <code>Width</code> property will reuse the <code>A</code> scale.</li>

        <li>Otherwise, Lyra looks to find an existing scale in the data pipeline with the dragged data field as its domain and a range that corresponds to the property type. For example, if field <code>B</code> was dropped over a mark's <code>Fill Color</code> property, Lyra will look to see if there's a color scale in the current pipeline whose domain is <code>B</code>. </li>

        <li>If it's not able to find an existing scale to reuse, Lyra creates a new scale automatically. The dragged field is set to the scale's domain, and the range uses a preset value dependent on the mark property the field was dropped over. This new scale will be listed under the <code>Scales</code> header of the pipeline. </li>
      </ol>

      <p>Scales can also be created manually by clicking the <code>+</code> button under the data pipeline's <code>Scales</code> header, and any scales listed can be dragged and dropped to mark properties. </p>
    </td>
  </tr>
</table>

### Type

A scale's type is dependent on the type of its domain. Ordinal scales have a discrete domain (such as names or categories), time scales have time domains, and the remaining types (called quantitative scales for example linear, log, etc.) have continuous domains (e.g. numbers).

A number of different options are available based on the scale type.

#### Ordinal Scales

* **Uniform**: When checked, the scale distributes the range values at uniformly spaced points. This is most useful for point-based marks (symbol, line, area, text). The spacing of the points can be adjusted using the _padding_ property. When unchecked, the scale instead constructs evenly-spaced bands, rather than points. This is most useful for setting the width or height of rect marks. 

* **Padding**: Applies spacing among the uniform points/bands of the scale's range. 

#### Quantitative Scales

Quantitative scales include `linear`, `log`, `pow`, `sqrt`, `quantile`, and `quantize` and have these additional properties:

* **Clamp**: if checked, data values that lie outside the specified domain are clamped to either the minimum or maximum range value. 

* **Nice**: if checked, Lyra rounds values in the domain to use more human-friendly number range (e.g. 7 instead of 6.96).

* **Zero**: if checked, ensures that a zero baseline value is included in the scale domain. 

#### Time Scales

Time scales include `time` and `utc` and have these additional properties:

* **Clamp**: if checked, data values that lie outside the specified domain are clamped to either the minimum or maximum range value. 

* **Nice**: If a value is chosen from the dropdown, Lyra rounds values in the data domain to the particular time interval for a more human-friendly range value.

### Domain

A scale's domain may either be drawn automatically from a data field (simply drag a field from the table, and drop it over the `Field` property), or may be specified manually. Set the `From` property to `values` and then enter domain values into the texboxes. For ordinal scales, enumerate all the necessary values of the domain. For quantitative scales, it's sufficient to just enter the minimum and maximum values. Lyra will automatically evaluate continuous values between these two. 

### Range

A scale's range can be either set manually (set `From` to `values`) or set to a built-in preset range. These built-in ranges are available for `spatial`, `colors`, `shapes` ranges. Simply select the appropriate range type, and drag the built-in range type. 
