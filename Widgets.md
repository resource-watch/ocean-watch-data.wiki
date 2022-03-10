# Ocean Watch Widgets
The most common front facing resource on Ocean Watch are widgets. Widgets are built off of Ocean Watch [datasets](../wiki/datasets). 

## What is a widget?
A widget is a visual specification of how to style and render the data of a dataset (think of a map, or a pie, bar or line chart). Each widget is associated with a single dataset on the Resource Watch API. You can represent the same data in different ways by creating different widgets for the same dataset. [Widgets](https://resource-watch.github.io/doc-api/concepts.html#widget) are well documented in the RW API documentation. 

## Types of widgets
There are three types of widgets on Ocean Watch
1. Map widgets (standard)
2. Chart widgets (standard)
3. Indicator widgets (custom)

## Catalog of widgets
A [catalog of standard widgets](https://onewri.sharepoint.com/sites/WRI_ocean/Shared%20Documents/Ocean%20Watch/Development/Data/Widget%20Tracking%20Sheet.xlsx) (charts and maps) and a [catalog of indicators](https://onewri.sharepoint.com/sites/WRI_ocean/Shared%20Documents/Ocean%20Watch/Development/Data/Indicator%20Tracking%20Sheet.xlsx) can be found ins the Ocean Watch Data directory in SharePoint (see `Sustainable Ocean Initiative\Documents\Ocean Watch\Development\Data\`)

## Viewing a widget
### In the Front End
It is often useful to view a widget in the Resource Watch front end to check its display. __Standard widgets__ can be viewed using 
```
https://resourcewatch.org/data/widget/<widget_id>
```
###### Example: [Coral Tourism Expenditure in RSGA](https://resourcewatch.org/data/widget/fab87435-28f0-4269-bbe8-9ea553477d71)
__Parametrized widgets__ can be viewed at
```
https://resourcewatch.org/data/widget/<widget_id>?geostore_env=geostore_prod&geostore_id=<geostore_id>
```
###### Example: [Desertification in Mozambique, 2015-2019](https://resourcewatch.org/data/widget/feddec38-7b28-4be6-881a-0c4761598ed8?geostore_env=geostore_prod&geostore_id=e45e521ee067992fdbe3f776da75cb30)
### In the API
It is also useful to view the raw JSON specification that is stored in the API. There are separate API endpoints for the widget and its metadata.
__Widgets__ can be viewed at
```
https://api.resourcewatch.org/v1/widget/<id>
```
###### Example: [Coral Tourism Expenditure in RSGA](https://api.resourcewatch.org/v1/widget/fab87435-28f0-4269-bbe8-9ea553477d71)_
__Metadata__ can be viewed at
```
https://api.resourcewatch.org/v1/dataset/<id>/widget/<id>/metadata
```
###### Example: [Coral Tourism Expenditure in RSGA](https://api.resourcewatch.org/v1/dataset/deb6af7d-bf58-4320-b7cb-80403acfcef1/widget/fab87435-28f0-4269-bbe8-9ea553477d71/metadata)

## Components of a widget

<img src="https://user-images.githubusercontent.com/48990320/157715146-68bab3de-77d5-4d51-a1a1-55c8d10f3578.png"  width="500">
<img src="https://user-images.githubusercontent.com/48990320/157715070-6f285c66-c39a-4df1-ac3a-0f6bbd5338bc.png"  width="495">

Widgets have 5 key attributes. These can be viewed from the API. <br>
1. __Widget configuration__<br>
The `widgetConfig` property of the `widget` `[attributes]` property corresponds to the widget configuration. The configuration controls the rendering of the widget. It is a JSON object and its organization is free form. For more information on how to create the `widgetConfig` for different widget types, navigate to their respective pages in the wiki using the sidebar.
```js
{
  "id": "feddec38-7b28-4be6-881a-0c4761598ed8",
  "type": "widget",
  "attributes": {
    "widgetConfig": {...}
  }
}
```

2. __Title__<br>
The `name` property of the `widget` `[attributes]` property corresponds to the title of above the rendered display. On Ocean Watch, many titles are parameterized with country or territory names using `{{geostore_country_name}}` as a placeholder.
```js
{
  "id": "feddec38-7b28-4be6-881a-0c4761598ed8",
  "type": "widget",
  "attributes": {
    "name": "Desertification in {{geostore_country_name}}, 2015-2019",
  }
}
```
3. __Description__<br>
The `description` property of the `widget` `[attributes]` corresponds to the "Description" section on the backside of the widget (click the "i"). On Ocean Watch this descriptive text describes
```js
{
  "id": "feddec38-7b28-4be6-881a-0c4761598ed8",
  "type": "widget",
  "attributes": {
    "description": "The desertification of soils makes them more vulnerable to erosion by wind or rainfall. Widespread desertification increases the amount of sediment that enters water bodies and the coastal zone where it can smother ecosystems and limit photosynthesis at the sea-floor. The loss of ecosystems such as shrubland and grassland, forests, wetlands, and croplands increases desertification risks due to the loss of root networks and decline in soil biodiversity. This chart highlights the major biome conversions that are contributing to the country's total desertified areas."
  }
}
```
4. __Caption__<br>
The `caption` property of the `metadata` `[attributes][info]` property corresponds to the italicized text below the rendered display. On Ocean Watch, widgets usually do not have captions so this property is blank.

```js
[
  {
    "id": "618e94096cd78b001acc1b7e",
    "type": "metadata",
    "attributes": {
      "info": {
        "caption": "Data from research led by The Nature Conservancy as part of the Mapping Ocean Wealth Initiative."
      }
  }
]
```
5. __Links__<br>
The `links` property of the `metadata` `[attributes][info]` property corresponds to the hyperlinks on the backside of the widget (click the "i"). These links direct users to the source(s), the underlying dataset(s), and any processing documentation.
```js
[
  {
    "id": "618e94096cd78b001acc1b7e",
    "type": "metadata",
    "attributes": {
      "info": {
        "widgetLinks": [
          {
            "link": "https://resourcewatch.org/data/explore/ocn013-Coral-Reef-Tourism-Value",
            "name": "View on Resource Watch"
          },
          {
            "link": "https://www.sciencedirect.com/science/article/pii/S0308597X17300635",
            "name": "\"Mapping the global value and distribution of coral reef tourism\" in Marine Policy"
          },
          {
            "link": "http://maps.oceanwealth.org/",
            "name": "Mapping Ocean Wealth Explorer"
          },
          {
            "link": "https://wttc.org/",
            "name": "World Travel and Tourism Council"
          }
        ]
      }
    }
  }
]
```
## Creating a widget on the API
How you create a widget will depend on the type of widget you are creating. It can be easier to create simple chart and map widgets in the back office. For embed maps with multiple layers, slide maps, and advanced chart widgets, it is more reliable to use the API. 

### Creating the widget 
The Ocean/Resource Watch data team use the [`advanced-widget-writer`](../../data-team-tools/advanced_widget_writer/) to create and edit widgets and their metadata using the API. Refer to the [creating a widget](https://resource-watch.github.io/doc-api/reference.html#creating-a-widget) section of the RW API documentation for information on the `POST` request. [Reference information](https://resource-watch.github.io/doc-api/reference.html#widget-reference) about each of the supported body fields is also available in the API documentation. To create a new widget, use the [`advanced_chart_widget_create` script](../../data-team-tools/advanced_widget_writer/advanced_chart_widget_create.py). Fill in the fields, including the `widgetConfig`, the `title`, and the `description`. 

Titles appear at the top of the widget and the description appears on the back (when a user clicks the `i` button). Titles and description are written by the Ocean Watch Data team and reviewed by the WRI Communications team. Titles of widgets on Ocean Watch can be parameterized by adding the placeholder `{{geostore_country_name}}`. For example, 
```python
name = 'Contribution of blue food to protein supply in {{geostore_country_name}}'
``` 
After you run the script, it will return the id of the newly created widget.

### Creating the widget metadata 
After you have created the widget, you can use the [`advanced_chart_widget_metadata_create` script](../../data-team-tools/advanced_widget_writer/advanced_chart_widget_metadata_create.py) to create metadata for the widget. Metadata fields inlcude `links` and a `caption`. 

The content of the `links` property depends on the type of underlying datasets. Always include a link to the source(s) website(s). Include a link to the Resource Watch explore page for any published datasets. Include a link to the dataset folder in github is the dataset is unpublished. If the widget is a chart widget, include a link to the widget folder in github. Use the below as an example.

``` js
"widgetLinks": [
        {"link":"https://land.copernicus.eu/global/products/lc","name":"Copernicus Land Cover"},
        {"link":"https://resourcewatch.org/data/explore/Global-Land-Cover-UN-FAO-LCCS-Classification","name":"Explore the underlying Land Cover data on Resource Watch",
        {"link":"https://github.com/resource-watch/ocean-watch-data/tree/main/datasets/ocn_calcs_016_land_cover_change","name":"Learn more about the dataset"},
        {"link":"https://github.com/resource-watch/ocean-watch-data/tree/main/widgets/soc_104_w3_urbanization","name":"How the data team created this widget"}
        ]
```

## Editing Widgets on the API
To edit an existing widget or its metadata, the Ocean Watch data team uses the [`advanced_chart_widget_edit` script](../../data-team-tools/advanced_widget_writer/advanced_chart_widget_edit.py) and the [`advanced_chart_widget_metadata_edit` script](../../data-team-tools/advanced_widget_writer/advanced_chart_widget_metadata_edit.py) respectively. If making minor changes, it can be helpful to first make an API call to the widget endpoint, copy the properties you wish to edit, and edit them in a text editor before copying them into the script.

