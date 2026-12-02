# ActivityAPI
A placeholder API for a list of Activities for a PEGA application

## Activity files

Each activity has an individual JSON file in `API/`, named after its `ActivityName`
property. The aggregate response for a list operation is available in
`API/ActivityList.json`.

## Populating `D_ListActivityInfo` in Pega

Use `D_ListActivityInfo` as a list-mode data page backed by a REST connector:

1. Create or reuse a data type, for example `ActivityInfo`, with fields matching the
   JSON properties.
2. Create a REST integration that sends `GET` to the hosted URL for
   `ActivityList.json`, for example `https://your-host.example/API/ActivityList.json`.
3. Configure the REST response mapping to map the `Activities` array to the
   connector's page-list property.
4. Create `D_ListActivityInfo` with **Mode: List** and **Structure: Page list**.
5. Set the data-page source to the REST connector and add a post-processing data
   transform if needed to copy each mapped activity into the data page's page list.
6. Cache the data page using **Thread** or **Requestor** scope. Use a longer refresh
   policy or an explicit cache clear if the source is static.

The expected JSON shape is:

```json
{
  "Activities": [
    {
      "ActivityDescription": "Example description",
      "ActivityName": "Example activity",
      "ActivityPrice": 89.50,
      "AgeRestriction": 12,
      "CancellationPolicy": "Example policy",
      "CapacityLimit": 10,
      "pyGUID": "unique-guid",
      "Location": "Example location",
      "Provider": "Example provider"
    }
  ]
}
```
