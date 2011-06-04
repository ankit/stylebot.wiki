# Stylebot Pattern Syntax
Stylebot has two pattern modes: the basic mode stylebot has always had, and a new advanced mode, adding the power of wildcards. Both patterns match urls only if they are under the *http* or *https* protocols.

## Basic Patterns
A basic pattern matches an url if any of its sub-patterns are substrings of the current site's url.

### Basic Wildcards
* `,`: Separates a list of basic patterns. Matches an url if any sub-pattern matches it.

### Basic Patterns Examples
* The pattern `docs.google.com` matches any url with **docs.google.com** in it. Examples of matching urls: 
  * https://docs.google.com
  * http://docs.google.com/?pli=1#home
  * http://stylebot.me/search?q=docs.google.com

* If we need to apply an style to multiple sites, we write down patterns for both and merge them by adding a `,` between them. Example of patterns with sub-patterns:
  * `docs.google.com, spreadsheets.google.com`. Matches any url with **docs.google.com** or **spreadsheets.google.com** in it.

## Advanced Patterns
Advanced mode is turned on an per style basis, by using either `*`or `**` wildcards in its pattern. The pattern starts matching from the beginning of the url.
For example, `docs**` matches any url beginning with **docs** followed by any character sequence, if we want to imitate the basic pattern `docs` we should use the `**docs**` pattern.

### Advanced Wildcards
* `*`: Matches any character sequence, until a `/` character is found. Commonly used to fill up either the url's domain or a certain part of it.
* `**`: Matches any character sequence.
* `,`: Separates a list of advanced patterns. Matches an url if any sub-pattern matches it.

### Advanced Patterns Examples
* If we want to match http://docs.google.com, http://docs1.google.com, http://docs2.google.com and http://docs3.google.com we should use the pattern `docs*.google.com`, as `docs**.google.com` could match http://docs.com/search?q=google.com and any url beginning with **docs** containing **.google.com** in it.