# Filter JSON Schema Specs
Purpose: To create schema in task-json-store that represents filters, their metadata, and filter properties on tasks.

## Proposed Filter Metadata JSON
```JSON
{
    "filters": [
        {
            "name": "Skill",
            "type": "ordinal", // types TBD
            "options": {} // additional properties pertaining to rendering the 'type' control
            "values": [
                {
                    "name": "Attack",
                    "spriteId": 1234,
                    "value": 0 // can be whatever the plugin requires; i.e. skills could be the enum ordinal value, or text... tier will have to be text
                },
                {
                    "name": "Strength",
                    "spriteId": 1235,
                    "value": 1
                }
            ]
        }
    ]
}
```