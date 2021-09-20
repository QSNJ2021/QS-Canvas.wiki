## Research: Canvas Extension

Canvas plugins use the ["Learning Tools Interoperability" (LTI)](https://www.imsglobal.org/activity/learning-tools-interoperability) standard.

### Importing Extensions

Extensions are XML files (or manually added) that redirect to a specific domain containing your extension. This is basically another website.

### Accessing Canvas Data using an extension

To acccess data from a person's courses requires your extension to perform an OAuth 2 flow, otherwise it's not directly possible. Once this is completed you will have an API key where you can call an API as that user to retrieve information.

### Full Extensions

Full extensions require them to be approved and integrated into Canvas's codebase. (Or school's if they host it themselves).
