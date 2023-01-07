There should be a **self.json** under the root of the package with content like belows:

```json
{
    "format_version": 0,
    "identifier": "liteloaderbds",
    "version": "2.9.0",
    "applicable_game_version": [
        "==1.19.50",
        "==1.19.51"
    ],
    "dependencies": {
        "libopenssl": ["==1.1.0", "==1.1.1"],
        "libopenssl3": [
            [">=3.0.5", "<=3.0.7"],
            "==3.0.9"
        ],
        "libsqlite3": ["3.0.x"],
        "preloader": ["==2.9.0"]
    },
    "information": {
        "name": "LiteLoaderBDS",
        "author": "LiteLDev",
        "license": "Modified LGPL-3.0",
        "homepage": "www.litebds.com",
        "description": "Epoch-making and cross-language Bedrock Dedicated Server plugin loader."
    }
}
```

## Version Parsing

Version parsing works in applicable_game_version and dependencies. Parsing rules are listed below:

- ==1.2.0 Must match 1.2.0 exactly
- >1.2.0 Must be greater than 1.2.0
- >=v1.2.0 etc.
- <1.2.0
- <=1.2.0
- !=1.2.0 Must not be 1.2.0
- 1.2.x 1.2.0, 1.2.1, etc., but not 1.3.0
- 1.x.x 1.0.0, 1.1.0, etc., but not 2.0.0

Note that specific version number should not follow unspecific version number, e.g. 1.x.1 is not allowed. And the major version number cannot be x, e.g. x.x.x is not allowed.

All rules in the outermost list will be calculated with OR, and rules in nested lists will be calculated with AND. In the example above, libopenssl3 can match version 3.0.5, 3.0.6, 3.0.7 and 3.0.9 but not 3.0.8.