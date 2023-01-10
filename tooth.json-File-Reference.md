Each Lip tooth is defined by a tooth.json file that describes the tooth's properties, including its dependencies on other modules and other information.

These properties include:

- The current tooth's **tooth path**. This should be a location where the tooth can be downloaded by Lip, such as the tooth code's Git repository location. This serves as a unique identifier, when combined with the tooth’s version number.

- The current tooth's **version**.

- **Dependencies** along with there versions required by the current tooth.

- The current tooth's **information**, including the name, the author, the description and so on.

You can generate a tooth.json file by running the lip tooth init command. The following example creates a tooth.json file, setting the tooth's tooth path to example.com/mytooth:

```Shell
lip tooth init example.com/mytooth
```

## Example

A tooth.json includes directives as shown in the following example. These are described elsewhere in this topic.

```JSON
{
    "format_version": 0,
    "tooth": "github.com/liteldev/liteloaderbds",
    "version": "2.9.0",
    "dependencies": {
        "libopenssl": ["1.1.0", "1.1.1"],
        "libopenssl3": [
            [">=3.0.5", "<=3.0.7"],
            "3.0.9"
        ],
        "libsqlite3": ["3.0.x"],
        "preloader": ["2.9.0"]
    },
    "information": {
        "name": "LiteLoaderBDS",
        "description": "Epoch-making and cross-language Bedrock Dedicated Server plugin loader.",
        "author": "LiteLDev",
        "license": "Modified LGPL-3.0",
        "homepage": "www.litebds.com"
    }
}
```

## format version

## tooth

## version

## dependencies

Version parsing works in applicable_game_version and dependencies. Parsing rules are listed below:

- 1.2.0 Must match 1.2.0 exactly
- >1.2.0 Must be greater than 1.2.0 but keeping the major version, e.g. 1.3.0, 1.4.0, etc., but not 2.0.0
- >=1.2.0 etc.
- <1.2.0
- <=1.2.0
- !1.2.0 Must not be 1.2.0
- 1.2.x 1.2.0, 1.2.1, etc., but not 1.3.0
- 1.x.x 1.0.0, 1.1.0, etc., but not 2.0.0

All rules in the outermost list will be calculated with OR, and rules in nested lists will be calculated with AND. In the example above, libopenssl3 can match version 3.0.5, 3.0.6, 3.0.7 and 3.0.9 but not 3.0.8.

## information

Declares necessary information of your tooth, and add any information as you like.

Some fields are customary and might be shown on the search pages of some registries. These fields are listed below:

- name: the name of the tooth
- description: a line of brief description of the tooth
- author: your name
- license: the license of the tooth, left empty if private
- homepage: the homepage of the tooth