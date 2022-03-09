## The Ocean Watch JSON
The configuration of resources on the Ocean Watch pages is stored in a [JSON file](https://github.com/resource-watch/resource-watch/blob/develop/public/static/data/ocean-watch.json). 

### Resources
Resource Watch API Resources: The majority of the resources on Ocean Watch are managed in the Resource Watch API, including [datasets](https://resource-watch.github.io/doc-api/concepts.html#dataset) and their assets - [layers](https://resource-watch.github.io/doc-api/concepts.html#layer) and [widgets](https://resource-watch.github.io/doc-api/concepts.html#widget). These resources are referenced using a unique API identifier. 

Non-API Resources: The JSON also directly stores additional resources not managed by the Resource Watch API, including `text`, `indicators`, and `mini-explore` maps.

### Configuration
The JSON file has a `staging` property and a `production` property. The properties and values in these two sections should be the same. These properties have the following format:
``` js
{
  "intro": {
    "indicators": [...],
    "steps": [...]
  },
  "country-profile": [
    [
      {
        "content": [...]
      }
    ],
    [
      {
        "title": "How is land based pollution generated?",
        "anchor": "how-is-land-based-pollution-generated",
        "anchorTitle": "Land-Based Pollution",
        "content": [...]
      }
    ],
    [
      {
        "title": "How do pollutants travel to the ocean?",
        "anchor": "how-do-pollutants-travel-to-the-ocean",
        "anchorTitle": "Movement of Ocean Pollutants",
        "content": [...]
      }
    ],
    [
      {
        "title": "How does pollution damage coastal ecosystems?",
        "anchor": "how-does-pollution-damage-coastal-ecosystems",
        "anchorTitle": "Effects of Coastal Pollution",
        "content": [...]
      }
    ],
    [
      {
        "title": "Why is the ocean so valuable?",
        "anchor": "why-is-the-ocean-so-valuable",
        "anchorTitle": "Value of Coastal Ecosystems",
        "content": [...]
      }
    ]
  ]
}

```
There is a configuration for the `intro` and `country-profile`. The `intro` page has global data while the `country-profile` page has country specific data. Country level data is loaded through "parameterization" (see below). Each page contains sections with a `content` property. The `content` includes a list of "blocks." Each block contains properties that describe the text and resources that will be loaded. 

### Updating the Ocean Watch JSON 
To update content on Ocean Watch. Changes will be made to the resources themselves, the JSON file, or both. Changes to the properties of a resources, such as updating a layer or editing a widget configuration can be made through the backoffice or the API, and do not require updating the JSON file. Changes to which resources are loaded on the page are "top-level" changes that require updating the JSON. Examples include editing text, adding a layer to a mini-explore map, or switching one chart widget for another.

The JSON file is managed by the Vizzuality development team. The Ocean Watch data team can edit the JSON by creating a fork, making the necessary edits to the file, committing changes, and submitting a pull request. It is recommended to make any initial updates in the `staging` property first. Then review these changes in the [staging site](https://staging.resourcewatch.org/dashboards/ocean-watch). If the updates pass in `staging`, make the corresponding changes in the production property and submit a second pull request.