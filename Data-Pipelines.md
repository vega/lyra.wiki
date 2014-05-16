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

* [Data Transformations](Data-Transformations#data-transformations)
  * [Filter](Data-Transformations#filter)
  * [Sort](Data-Transformations#sort)
  * [Formula](Data-Transformations#formula)
  * [Group By](Data-Transformations#group-by)
  * [Statistics](Data-Transformations#statistics)
* [Scales](Scales#scales)
  * [Types](Scales#type)
  * [Domain](Scales#domain)
  * [Range](Scales#range)