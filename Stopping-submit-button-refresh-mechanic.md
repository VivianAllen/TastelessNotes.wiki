When your `form` tag doesn't specify an action attribute, by default, your browser will submit the form to the current URL - which tends to look like refreshing (explaining the issue we had where the text entered flickered for a split second before vanishing once again).

To remedy this, we can use `return` to *terminate* the refreshing part so that the `onClick` is the last piece of code executed.

This can be done like so:
```
<form "main_form" onsubmit="showFormResult(); return false;">
```

I believe using
```
<form action="#" method="get" onsubmit="return showFormResult();">
```

Can also work, but I am not :100: on that.