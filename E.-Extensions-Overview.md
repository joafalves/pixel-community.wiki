### What are extensions?

Extensions serve to expand the Pixel array of capabilities by providing additional features. They are typically more specific than the core modules (aren't generic enough to be included in all projects) and so they are separated into standalone dependencies.

### How to import extensions?

First of all, you can check the available extensions [here](https://github.com/joafalves/pixel-community/tree/devel/extensions). 

You can import an extension similarly to a core module, the main difference is that they include a "ext-" prefix before its name. For example (gradle):

```groovy
// importing the Pixel ECS extension:
implementation 'io.github.joafalves:pixel-ext-ecs:latest.release'
``` 

