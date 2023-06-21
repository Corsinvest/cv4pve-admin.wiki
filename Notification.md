**Notification**

**WebHook**

Configuration for Teams:
- HttpMethod **Post**
- BodyType **Json**
- Model
```json
 {
            "@type": "MessageCard",
            "summary": "{Subject}",
            "themeColor": "{ColorSeverity}",
            "sections": [
            { 
                "activityTitle": "{Subject}",
                "activityImage": "{ImageSeverity}",
                "text": "{Body}",
                "facts": [
                {Data}
                {
                        "name": "Context:",
                        "value": "{Context}"
                }]
            }]
        }
```