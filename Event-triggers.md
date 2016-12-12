# Babel

Since 3.0.0-pl Babel brings some [event triggers](https://github.com/mikrobi/babel/pull/134) into MODX:
* **OnBabelDuplicate**: invoked on duplicating the resource in a new language context
* **OnBabelLink**: invoked on link the resource with a target resource
* **OnBabelUnlink**: invoked on unlink the resource from a target resource

A generic plugin for the events could be found on GitHub: https://github.com/Jako/BabelEvents

You could use the plugins for i.e. an automatic translation of the resource via a webservice.