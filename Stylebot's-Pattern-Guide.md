# Stylebot Pattern Syntax

Stylebot only runs for URLs with the **http** or **https** protocol for now.

## Basic Patterns
This is simply a partial string of the URL we want to match.

### Examples
* `docs.google.com`: Matches any URL with **docs.google.com** in it.   
It will match `https://docs.google.com` and `http://docs.google.com/?pli=1#home`

* `docs.google.com, spreadsheets.google.com`: Matches any URL with **docs.google.com** or **spreadsheets.google.com** in it.

<br>
## Advanced Patterns
The pattern starts matching from the beginning of the url. For example, `docs**` matches any URL beginning with **docs**.

### Wildcards
* `**`: Matches any character sequence.
* `*`: Matches any character sequence, until a `/` is found. Commonly used to fill up either the URL's domain or a certain part of it.
* `,`: Separates a list of advanced patterns. Matches a URL if any sub-pattern matches it.

### Examples
* `docs*.google.com`: This will match `http://docs.google.com`, `http://docs1.google.com`, `http://docs2.google.com` and so on.
* `*.ycombinator.com`: This will match `http://news.ycombinator.com` and `http://apps.ycombinator.com`.