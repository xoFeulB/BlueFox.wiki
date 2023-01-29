# Overview
```
{
    "version": 0,
    "sleep": 0, ...  sleep millisecond each actions before done.
    "dispatchEvents": [
        "change" ... everything in the array when type:set : new Event("change")
    ],
    "actions": [
        {
            "type": "set",
            "target": "#target", ... selector document.querySelector(target) ... targetElement
            "property"(optional): {
                dot separated property path (like ... style.color) : property value ... targetElement.style.color = property value
            }
            "attribute"(optional): {
                attribute name : attribute value ... targetElement.setAttribute(attribute name, attribute value)
            }
        },
        {
            "type": "take", ... taken values can be download with type:save
            "target": "#target", ... selector document.querySelector(target) ... targetElement
            "property"(optional): {
                dot separated property path (like ... value) : property value ... stack targetElement.value to arrays like this ations array
            }
            "attribute"(optional): {
                attribute name : attribute value ... stack targetElement.getAttribute(attribute name, attribute value) to arrays like this ations array
            }
        },
        {
            "type": "eval",
            "target": "#target", ... selector document.querySelector(target) ... targetElement
            "property"(optional): {
                dot separated property path (like ... click) : property value ... just call targetElement.click(property value)
            }
        },
        {
            "type": "capture",
            "target": "#target", ... selector document.querySelector(target) ... targetElement
            "fileName": "target_capture",
            "format"(optional): "jpeg" | "png" | "webp", ... default:jpeg
            "quality"(optional): 0~100 (jpeg only)       ... default:50
        },
        {
            "type": "sleep",
            "target": 0~ ... sleep millisecond
        },
        {
            "type": "event",
            "target": "#target", ... selector document.querySelector(target) ... targetElement
            "dispatchEvent": "mouseover" ... targetElement.dispatchEvent(new Event(dispatchEvent))
        },
        {
            "type": "save", ... save type:take values to json
            "fileName": "save_taken_values"
        }
    ]
}
```