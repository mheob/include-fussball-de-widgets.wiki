### How should I write the shortcode?

> `[fubade api="{32-digit API}" notice="{description}" fullwidth={iframe in fullwidth} devtools={print devtools}]`\
> e.g. like:\
> `[fubade api="020EXXXXXG000000VS54XXXXXSGIXXME" notice="Standings U19" fullwidth=true devtools=false]`

### What is the `api` as `{32-digit API}`?

> Here the 32-digit ID must be entered from the official Fußball.de-Widget.\
> **The API is required.**

### What is the `notice` as `{description}`?

> The description can be entered according to your own wishes.\
> **The NOTICE is optional and can be omitted.**

### What is the `fullwidth` as `{iframe in fullwidth}`?

> The IFRAME WIDTH can be set to the full width of 100% to the parent element.\
> As values are only `true` or `1` possible.\
> The default value ist `false` or rather `0`.\
> **The IFRAME WIDTH is optional and can be omitted.**

### What is the `devtools` as `{print devtools}`?

> The PRINT DEVTOOLS can help the creator to get debugging information.\
> As values are only `true` or `1` possible.\
> The default value ist `false` or rather `0`.\
> **The PRINT DEVTOOLS is optional and can be omitted.**

### Where can I get the official ID?

> You can get the required ID when you are at fussball.de at your widgets (<https://www.fussball.de/account.admin.widgets>). In the overview of your widget you find the point `Website-Schlüssel`. This is the needed string.

### What can I do if the plugin does not work?

> The first clue should always be the [official support forum at wordpress.org](https://wordpress.org/support/plugin/include-fussball-de-widgets) or the [Issues section on Github](https://github.com/ITS-Boehm/include-fussball-de-widgets/issues).\
> \
> Likewise and often the wrong quotes are used. It is essential to use the normal `"` sign.\
> \
> The curly braces from my examples above should only show placeholders. These are also included, which is not correct.