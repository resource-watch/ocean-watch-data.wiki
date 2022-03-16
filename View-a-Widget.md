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
