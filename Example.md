## 1. tic-tac-toe

https://www.lobeliasecurity.com/BlueFox-Examples/tic-tac-toe

![image](https://user-images.githubusercontent.com/31212444/215308820-0aafbf43-c609-42eb-8025-e55586845d56.png)

### 1.1 Make X player win and record the win/loss result message and take a screenshot
#### 1.1.1 input (drag-and-drop) JSON
```JSON
{
    "version": 0,
    "sleep": 0,
    "dispatchEvents": [
        "change"
    ],
    "actions": [
        {
            "comment": "X",
            "type": "eval",
            "target": "#_1-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "O",
            "type": "eval",
            "target": "#_1-2",
            "property": {
                "click": null
            }
        },
        {
            "comment": "X",
            "type": "eval",
            "target": "#_2-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "O",
            "type": "eval",
            "target": "#_2-2",
            "property": {
                "click": null
            }
        },
        {
            "comment": "X",
            "type": "eval",
            "target": "#_3-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "take result message",
            "type": "take",
            "target": ".display.announcer",
            "property": {
                "textContent": null
            }
        },
        {
            "comment": "save result message",
            "type": "save",
            "fileName": "result"
        },
        {
            "comment": "capture screen when debugger has active",
            "type": "capture",
            "target": "body",
            "fileName": "result",
            "format": "png"
        }
    ]
}
```

#### 1.1.2 Result
result.png:  
![image](https://user-images.githubusercontent.com/31212444/215309686-a6ca4865-e683-443f-8375-c4228d8bef6e.png)

result.json:  
```JSON
{
    "version": 0,
    "sleep": 0,
    "dispatchEvents": [
        "change"
    ],
    "actions": [
        {
            "comment": "X",
            "type": "eval",
            "target": "#_1-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "O",
            "type": "eval",
            "target": "#_1-2",
            "property": {
                "click": null
            }
        },
        {
            "comment": "X",
            "type": "eval",
            "target": "#_2-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "O",
            "type": "eval",
            "target": "#_2-2",
            "property": {
                "click": null
            }
        },
        {
            "comment": "X",
            "type": "eval",
            "target": "#_3-1",
            "property": {
                "click": null
            }
        },
        {
            "comment": "take result message",
            "type": "take",
            "target": ".display.announcer",
            "property": {
                "textContent": null
            }
        },
        {
            "comment": "save result message",
            "type": "save",
            "fileName": "result"
        },
        {
            "comment": "capture screen when debugger has active",
            "type": "capture",
            "target": "body",
            "fileName": "result",
            "format": "png"
        }
    ],
    "takes": [
        {
            "type": "take",
            "target": ".display.announcer",
            "property": {
                "textContent": "Player X Won"
            }
        }
    ]
}
```