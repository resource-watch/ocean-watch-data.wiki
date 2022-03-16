## On Resource Watch
You can view published datasets on the explore page using the dataset ID
```
https://resourcewatch.org/data/explore/<dataset_id>
```
![image](https://user-images.githubusercontent.com/48990320/158685180-1ad64c25-d3e6-4c03-a946-b9d436a726b6.png)

Unpublished datasets on Ocean Watch usually do not have layers or metadata - so their explore page is not useful.

## On Carto
You can view published and unpublished tabular datasets on Carto. If the dataset is static, it is stored on the [`WRI-RW`](https://resourcewatch.carto.com/u/wri-rw/dashboard/) Carto account. If it is a near-real-time dataset, it is stored on the ['RW-NRT` account](https://resourcewatch.carto.com/u/rw-nrt). Search under "data" using the WRI id (ie com_030). You can also consult the `table/asset_name on server` and `Server Location` columns in the [RW Dataset Tracking Sheet](https://docs.google.com/spreadsheets/d/1A3RbymgsB5bwljFsL20Brj-M29as0m2yPCAoAK25N6k/edit#gid=0) if you are having trouble locating a table. 

## On Google Earth Engine
You can view published and unpublished raster data on the [Resource Watch Google Earth Engine (GEE) Account](https://code.earthengine.google.com/?accept_repo=users/resourcewatch/default) under the assets tab. They will be listed under their WRI ID.You can also consult the `table/asset_name on server` and `Server Location` columns in the [RW Dataset Tracking Sheet](https://docs.google.com/spreadsheets/d/1A3RbymgsB5bwljFsL20Brj-M29as0m2yPCAoAK25N6k/edit#gid=0) if you are having trouble locating an asset. Only Resource Watch and Ocean Watch Data Team members have access to these shared assets on GEE. 

## On the API
You can view dataset level information on the API using the following query: 
```
https://api.resourcewatch.org/v1/dataset/<dataset_id>
```
