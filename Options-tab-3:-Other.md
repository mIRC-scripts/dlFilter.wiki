The other tab contains all the options that relate to functions other than filtering:
* @find (/ @locator) windows
* dlFilter statistics
* Colouring server nicks
* Controlling users sending you files with DCC Send
* Private messages from users not in a common channel.
* Other security options

![options-other](https://user-images.githubusercontent.com/3001893/30784447-24fd0be6-a14d-11e7-9bf4-bab1f01560e5.png)

## @find / @locator results
Without dlFilter, @find results end up spread amongst several query windows (and sometimes also the active window).

With dlFilter enabled but the `Collect @find / @locator results into a single window` unchecked, the @find results should be displayed in common channels in the order they are received.

With both dlFilter and `Collect @find / @locator results into a single window` enabled, the @find results are collected into a custom window, sorted by filename. (Note: If multiple servers are hosting the exact same filename, they will appear together, but in many cases the file names are slightly different and (currently at least) dlFilter is not clever enough to place them together.)

You can double click, or select one or more lines and right click, in order to send the trigger string to the appropriate channel.