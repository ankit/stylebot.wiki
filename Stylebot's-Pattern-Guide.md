# Stylebot Pattern Syntax

Stylebot only runs for urls with the **http** or **https** protocol for now.

## Basic Patterns
This is simply a partial string of the URL we want to match.

### Examples
* `docs.google.com`: Matches any URL with **docs.google.com** in it.
   Examples:
  * https://docs.google.com
  * http://docs.google.com/?pli=1#home
  * http://stylebot.me/search?q=docs.google.com

* If we need to apply a style to multiple sites, we write down patterns for both and combine them using a ','.
  * `docs.google.com, spreadsheets.google.com`. Matches any URL with **docs.google.com** or **spreadsheets.google.com** in it.

## Advanced Patterns
Advanced mode is turned on an per style basis, by using either `*`or `**` wildcards in its pattern. The pattern starts matching from the beginning of the url.
For example, `docs**` matches any url beginning with **docs** followed by any character sequence, if we want to imitate the basic pattern `docs` we should use the `**docs**` pattern.

### Advanced Wildcards
* `*`: Matches any character sequence, until a `/` character is found. Commonly used to fill up either the url's domain or a certain part of it.
* `**`: Matches any character sequence.
* `,`: Separates a list of advanced patterns. Matches a URL if any sub-pattern matches it.

### Examples
* `docs*.google.com`: This will match `http://docs.google.com`, `http://docs1.google.com`, `http://docs2.google.com` and so on.

If we want to match http://docs.google.com, http://docs1.google.com, http://docs2.google.com and http://docs3.google.com we should use the pattern `docs*.google.com`, as `docs**.google.com` could match http://docs.com/search?q=google.com and any url beginning with **docs** containing **.google.com** in it.