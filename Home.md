# Welcome to the Event Hub wiki!

## Useful Documentation on tools and technologies

### Testing with Thunder VSCode Extension

Thunder is a REST API client extension for Visual Studio Code. It is a lightweight and easy-to-use extension for sending HTTP requests to test your REST API. it is a good alternative to Postman. I've been using it for most of my tests. You'll find the collections of requests here. You can import them in your thunder extension. So you now, there is a free plan limiting the number of requests per day.

**In the futur I will finish writing the tests for the API which will replace this collection.**

link to extension : https://marketplace.visualstudio.com/items?itemName=rongwong.thunder-client

Files to use: 

* [thunder-environment_(Local Env).json](https://github.com/vifeng/TicketToTheMoon/files/14559967/thunder-environment_.Local.Env.json)
* [thunder-collection_eventHub_1.json](https://github.com/vifeng/TicketToTheMoon/files/14559965/thunder-collection_eventHub_1.json)
* [thunder-collection_eventhub_2.json](https://github.com/vifeng/TicketToTheMoon/files/14559966/thunder-collection_eventhub_2.json)


### Todo Tree VSCode Extension

I use Todo Tree, a vscode extension that allows you to see all the TODOs in your code. It is very useful to keep track of what remains to be done. You will find the Tags that I use, and my configuration herewith. You can copy this in the settings.json file of the .vscode folder of your project or via the command palette menu.
<details>
  <summary>Todo config</summary>
```json
   // TODO TREE TAGS CONFIG
    "todo-tree.general.tags": [
        "BUG",
        "HACK",
        "FIXME",
        "TODO_LOW",
        "TODO",
        "TODO_HIGH",
        "TODO_END",
        "XXX",
        "[ ]",
        "[x]",
        "DEBUG",
        "REVIEW",
        "TOTEST",
        "TO_UPDATE",
        "TOCONFIG",
        "FIXME",
        "TOASK",
        "TODISCUSS",
        "NOTE",
        "TONOTE",
        "TOCHECK",
        "IMPORTANT",
        "WIP",
        "TOFINISH",
        "REFACTOR"
    ],
    // https://microsoft.github.io/vscode-codicons/dist/codicon.html
    // https://en.wikipedia.org/wiki/Web_colors
    "todo-tree.highlights.customHighlight": {
        "TOTEST": {
            "icon": "beaker",
            "iconColour": "lime",
        },
        "TODO": {
            "icon": "code",
            "iconColour": "RoyalBlue",
            "type": "line"
        },
        "TODO_HIGH": {
            "foreground": "white",
            "background": "red",
            "icon": "flame",
            "iconColour": "red",
            "gutterIcon": true
        },
        "TODO_LOW": {
            "icon": "fold-down",
            "iconColour": "LightSkyBlue"
        },
        "TODO_END": {
            "icon": "fold-down",
            "iconColour": "DodgerBlue"
        },
        "FIXME": {
            "foreground": "white",
            "background": "red",
            "icon": "flame",
            "iconColour": "red",
            "gutterIcon": true
        },
        "IMPORTANT": {
            "foreground": "white",
            "background": "red",
            "icon": "alert",
            "iconColour": "white",
            "gutterIcon": true
        },
        "TONOTE": {
            "icon": "note"
        },
        "TOASK": {
            "icon": "comment",
        },
        "TODISCUSS": {
            "icon": "comment-discussion",
            "iconColour": "HotPink",
            "foreground": "black",
            "background": "LightPink",
        },
        "TOCHECK": {
            "icon": "unverified",
            "iconColour": "Goldenrod",
            "foreground": "black",
            "background": "Goldenrod",
            "gutterIcon": true
        }
    },
    "todo-tree.highlights.useColourScheme": true,
    "todo-tree.tree.buttons.groupBySubTag": true,
    // END OF TODO TREE TAGS CONFIG
```

</details>


### LiveReload

extension for chrome that reloads the page when a change is made in the code. You need to install the extension and activate it in the browser. You may allow only specific website.
https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei

