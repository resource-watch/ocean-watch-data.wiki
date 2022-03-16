# Ocean Watch Datasets
A key type of resource on [Ocean Watch](https://oceanwatchdata.org) are `datasets`. [Datasets](https://resource-watch.github.io/doc-api/concepts.html#dataset) provide access to data. Built on top of datasets are other resources such as `charts`, `maps`, and `indicators`. 

## About Datasets
All datasets on Ocean Watch are stored on [Resource Watch](https://resourcewatch.org/). Some datasets are published in the Resource Watch [data catalog](https://resourcewatch.org/data/explore) and others are not. These two categories of datasets are outlined below.

### Published Datasets
Some of the Ocean Watch datasets are "published" on Resource Watch and are part of Resource Watch's public data catalog. If a dataset is published on Resource Watch, it can be access through the [explore page](https://resourcewatch.org/data/explore?section=All%20data&topics=[%22ocean%22]). These datasets can also be accessed from their data assets on the Ocean Watch pages. Click the "i" button on the upper right hand corner of any of the data resources and find a link to the underlying dataset(s) on Resource Watch (if it is published). 

You can learn more about each dataset on its "Metadata page." <br>
![image](https://user-images.githubusercontent.com/48990320/157704434-8cf368f5-2f92-4ba8-bdba-eb25f0faf1c5.png)
_Example: [Food From the Sea (foo.061)](https://resourcewatch.org/data/explore/9e1b3cad-db6f-44b0-b6fb-048df7b6c680)_

<br>For information on how a published dataset was processed, refer to the [`resource-watch/data-preprocessing`](https://github.com/resource-watch/data-pre-processing) repository (or the [`resource-watch/nrt-script`](https://github.com/resource-watch/nrt-scripts) repository if the dataset is regularly updating). You will also find links to a Github processing folders in the "Visualization" section of a dataset's Metadata page.

### Unpublished Datasets
Other datasets on Ocean Watch are "unpublished" are are not accessible on Resource Watch's public data catalog. They are still accessible through the API and the Resource Watch backoffice. Often these datasets are tabular datasets and are not effectively visualized on the explore map. These datasets lack a "Metadata" page. The metadata is instead stored in the [`ocean-watch-data`](../../) repository in the [dataset directory](../../blob/main/datasets) (`ocean-watch-data/datasets`) along with any scripts or workflows used to process the data. Information on specific datasets can also be accessed via Ocean Watch pages. Click the "i" button on the upper right hand corner of any of the data assets and find a link to the processing folder and metadata in Github. <br>
![image](https://user-images.githubusercontent.com/48990320/157707830-42f42d62-4f44-459c-b2d3-a2043bc42dd5.png)

## Catalog of Datasets
The Ocean Watch Data Team can find a catalog of all datasets on Ocean Watch on Sharepoint
[`Sustainable Ocean Initiative\Documents\Ocean Watch\Development\Data\Dataset Tracking`](https://onewri.sharepoint.com/sites/WRI_ocean/Shared%20Documents/Ocean%20Watch/Development/Data/Dataset%20Tracking%20Sheet.xlsx)

### Generating a catalog of datasets on Ocean Watch 
Run the [`get_datasets.py`](../../blob/main/datasets/get_datasets.py) script to generate a list of all the datasets that are currently used on Ocean Watch.

## Uploading datasets for Ocean Watch
For the data work flow to upload a __published__ Resource Watch dataset, refer to the [Resource Watch Data Workflow Manual](https://docs.google.com/document/d/1DiBLbbQ25L2lx7aopUWJp-6hSaA4aFaWi9yRch_9ub0/edit#). Published datasets must meet all of Resource Watch's data, content, and styling standards. The Resource Watch Data Team should provide any Ocean Watch Data Team members with extensive training. 

It is important to note that __unpublished__ datasets do not need to meet all of Resource Watch's data, content, and styling standards. Read more about the exceptions below. Each section below corresponds to a step in the [Resource Watch Data Workflow Manual](https://docs.google.com/document/d/1DiBLbbQ25L2lx7aopUWJp-6hSaA4aFaWi9yRch_9ub0/edit#).

### Document Data
As stated above, key metadata information for unpublished datasets is documented in this repository, not on Resource Watch. This is due to the lack of an "explore" page for the dataset. To document a new dataset, create a new folder named `unique id_title` within the `datasets` folder. Copy the [`template`](../../datasets/template.md), change the name to `README.MD` and fill in the key information. This repository is configured to run scripts on a server. If a dataset needs to update on the server, include the same components inside the folder as those inside the Resource Watch [`near-real-time`](../../../nrt-scripts) dataset folders (see `resource-watch/nrt-scripts`). 

### Prepare Data
All data workflows should be well documented and reproducible to enable regular updates. Notebooks containing workflows and python scripts are stored in the the dataset folder and described in the folder's `README.md`.
### Visualize Data	
After the dataset has been connected to Resource Watch, the dataset will be visualized as a layer, a widget, or both. This depends on how the dataset fits into the Ocean Watch data narrative. If the dataset will be visualized in a map, create layers according to the [Resource Watch Data Workflow Manual](https://docs.google.com/document/d/1DiBLbbQ25L2lx7aopUWJp-6hSaA4aFaWi9yRch_9ub0/edit#). Since many of the unpublished datasets are tabular, they will not have layers. The visualizing step of the RW data workflow can be skipped.
### Analyze Data
If the dataset will be analyzed in a widget, follow the information in the [`widgets` folder](../../blob/main/widgets/)

## Updating datasets
Datasets on Ocean Watch should be evaluated at least twice a year to ensure the assets are kept up-to-date. Refer to the `Latest Check` and `Last Update` columns of the [RW Data Tracking Spreadsheet](https://docs.google.com/spreadsheets/d/1A3RbymgsB5bwljFsL20Brj-M29as0m2yPCAoAK25N6k/edit#gid=0). Evaluate all datasets with `Ocean Watch` in `Project` column. If you determine a dataset needs to be updated, refer to the `Update Strategy` to determine the type of workflow needed. Consult the [Update data](https://docs.google.com/document/d/1DiBLbbQ25L2lx7aopUWJp-6hSaA4aFaWi9yRch_9ub0/edit#bookmark=id.d2pmbpgadwqw) section of the RW Data Workflow Manual for detailed steps for published datasets. The `Github Link` column should direct you to the appropriate `README.md` with more details on the processing required to update the data.

_note: many of the Ocean Watch datasets have not been updated since the launch of the site in November 2021. The first update will likely uncover bugs in workflows and scripts that were written an run on the author's local machine_