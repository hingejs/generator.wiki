## Longevity

Frameworks will create a non-standard process that you have to learn and follow to hook you in.  Web components are part of the official spec.  Whats so great about that?  What you build is part of the standard and will work as long as browsers continue to follow the spec.  If the `<font>` tag to this day works, it's likely that components built will last just as long.  It's harder to support a framework or library for long term support as the spec continues to be improved and those frameworks become obsolete.

## Semantic

Custom html tags built allow you to create tags and functionality that makes sense.  You will know they are custom elements because the tag will have a dash(-) in the name.

## Follows a Spec

In order to create a custom element you are limited to following the official spec.  There is a learning curve as with any new technology, but once learned it will be around for a long time.  If you have to review another custom element there are standards the developer will have to follow and you should be able to understand how it works. This is the web based universal standard that will work on all modern browsers.

## Use Existing HTML/CSS/JS

Use vanilla JS solutions that have been around for many years to now combine them in one reusable HTML tag.  This makes it much easier to share and reuse in projects without having to copy and paste all the parts needed.

## Not hard to Unit Test

Testing custom elements would follow the same process to unit test an `<input />` tag or `<p>` tag.

## More on Longevity

From the beginning the `<input>` tag has been a staple on HTML development.  It has allowed developers to accept user input but was limited to button, checkbox, file, hidden, image, password, radio, submit, text.  There had been no updates to this feature that was used from the 20th century. This tag had not been updated until November of 2016 when HTML5 was first introduced.  What happened, more types were added; color, date, email, month, number, range, search, tel, and time.  This 15+ year old tag had been updated with some new features without removing old ones that were being used by billions of websites.

Before `<input type="date" />` was introduced, developers had to create date pickers using CSS/HTML/JS and saving the results into a hidden input field to then have the form be saved to the server.  It just made more sense to update the native feature than to continue to try to improve the hundreds of date picker options.

What does this have to do with web-components?  A tag you create natively to the browser/spec is likely to have long term support than a framework or process that is not native to the browser/spec.  Not only that but upgrades can be made to these components in the future to support the next trend or updates to the spec.  It can be as simple as a attribute change to implement a needed feature.  Once built it technically should work for a very long time and can be implemented in any project or framework you choose.
