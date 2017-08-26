## How to use
### What is the `id` as `{DIV-ID}`?
If there is more than one widget on a single page, the respective DIV container must be distinguished. This is done through this value.

**The ID is optional and can be omitted.**

### What is the `api` as `{32-digit API}`?
Here the 32-digit ID must be entered from the official Fußball.de-Widget.

**The API is required.**

### What is the `notice` as `{description}`?
The description can be entered according to your own wishes.
**The NOTICE is optional and can be omitted.**

### Where can I get the official ID?
You can get the required ID when you are at fussball.de at your widgets (<https://www.fussball.de/account.admin.widgets>). There you go to the corresponding widget to `Code anzeigen`.

You find there a code looking similar to this, at the near of the end:

``` html
<div id="widget1"></div>
<script type="text/javascript">
	new fussballdeWidgetAPI().showWidget('widget1', '020EXXXXXG000000VS54XXXXXSGIXXME');
</script>
```

The long (32-digit) number and letter mix at the end is the ID to be used.