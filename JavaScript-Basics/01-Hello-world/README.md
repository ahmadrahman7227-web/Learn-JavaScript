## The “script” tag

JavaScript programs can be inserted almost anywhere into an HTML document using the `<script>` tag.

For instance:

```html
<!DOCTYPE HTML>
<html>

<body>

  <p>Before the script...</p>

  <script>
    alert( 'Hello, world!' );
  </script>

  <p>...After the script.</p>

</body>

</html>
```

## Comments before and after scripts.

In really ancient books and guides, you may find comments inside `<script>` tags, like this:

```html
    <script type="text/javascript"><!--
        ...
    //--></script>
```

## External scripts

If we have a lot of JavaScript code, we can put it into a separate file.

- Script files are attached to HTML with the src attribute:

```html
<script src="/path/to/script.js"></script>
```

Here, /path/to/script.js is an absolute path to the script from the site root. One can also provide a relative path from the current page. For instance, src="script.js", just like src="./script.js", would mean a file `"script.js"` in the current folder.

- We can give a full URL as well. For instance:

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.11/lodash.js"></script>
```
- To attach several scripts, use multiple tags:

```html
<script src="/js/script1.js"></script>
<script src="/js/script2.js"></script>
…
```

## Summary

- We can use a `<script>` tag to add JavaScript code to a page.
- The type and language attributes are not required.
- A script in an external file can be inserted with `<script src="path/to/script.js"></script>`.



