## Research: Canvas Extension

Canvas plugins use the ["Learning Tools Interoperability" (LTI)](https://www.imsglobal.org/activity/learning-tools-interoperability) standard.
When building a plugin using an LTI integration, you actually build a "Tool Provider" that is being used from a "Tool Consumer". 
* Tool Consumer = [LMS](https://canvas.utwente.nl/doc/api/)(Canvas / Blackboard / etc.)
* Tool Provider = Plugin (External web application)


### Importing Extensions

Extensions are XML files (or manually added) that redirect to a specific domain containing your extension. This is basically another website.

### Accessing Canvas Data using an extension

To access data from a person's courses requires your extension to perform an [OAuth2](https://canvas.utwente.nl/doc/api/file.oauth.html) flow, otherwise, it's not directly possible. Once this is completed you will have an API key where you can call an API as that user to retrieve information.

### Full Extensions

Full extensions require them to be approved and integrated into Canvas's codebase. (Or the [school's](https://utwente-dev.instructure.com/courses/103/pages/2-dot-1-4-request-access?module_item_id=110), if they host it themselves).
