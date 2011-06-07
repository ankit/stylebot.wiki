## Indentation
Use 4 Spaces, Soft Tabs.

## Comments
For JSDoc comments, *always* use `/* */`. For example:

```javascript
/**
 * Retrieves all the global rules
 * @return {Object} The rules of the global stylesheet.
 */
```

Use `//` for inline comments and comments that are only a few lines long.

## Blank Lines
Blank lines should have **no spaces**. If you use TextMate, use [this bundle](https://github.com/glennr/uber-glory-tmbundle). 

## Line Length Limit
There is no hard set limit for this. Just make sure it is readable.

## JSDoc Documentation
Visit the official [jsdoc-toolkit reference](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference) for a detailed list of all the tags used in our JSDoc documentation.

## Everything else
For everything else, follow the rules in the Google JavaScript Style Guide:
http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml
Also, we also use the [Closure Linter](http://code.google.com/closure/utilities/) utility to check our files to avoid common issues.
