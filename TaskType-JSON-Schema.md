# Spec
Purpose: To create schema in task-json-store that represent task type metadata and filter metadata. Task type metadata would include target varbits and filters. Filter metadata would include type, and filter properties on tasks.

## Proposed Task Type Metadata JSON
```JSONC
{
    "name": "League III: Shattered Relics",
    "varbits": [ 123,456,789 ],
    "common-filters": ["Skill"],
    "unique-filters": [
        {
            "name": "Tier",
            "type": "ordinal", // types TBD
            "options": {} // additional properties pertaining to rendering the 'type' control
            "values": [
                {
                    "name": "Easy",
                    "spriteId": 1234,
                    "value": 0 // can be whatever the plugin requires; i.e. skills could be the enum ordinal value, or text... tier will have to be text
                },
                {
                    "name": "Medium",
                    "spriteId": 1235,
                    "value": 1
                }
            ]
        }
    ]
}
```

## Proposed Filter Metadata JSON
```JSONC
{
    "common-filters": [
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