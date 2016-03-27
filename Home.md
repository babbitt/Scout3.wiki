#Scout3 Documentation Wiki
###Table of Contents
1. [Setup](https://github.com/josephbabbitt/Scout3/wiki/#--setup-)
2. [Scout3-input](https://github.com/josephbabbitt/Scout3/wiki/#--inputs-scout3-input)
3. [Creating your own Scout3 tags](https://github.com/josephbabbitt/Scout3/wiki/#--creating-your-own-scout3-tags)
- SetUp 
- 
- create all of your tags and make sure that they all have is attributes **EVERY TAG NEEDS AN `IS="SomethingUnique"`**
- Inputs `<Scout3-input>`
- 
- A Scout3-input is a regular input with some added functionality
    - You can create any input from one tag using the `type="xxx"`
        - Types: textarea, checkbox, number, date, email, month, number, password, range, search, submit, tel, text, time, url, week, radio, select
    - A label for the input can be made by passing the `label="xxx"`
    - The values can be read as soon as the user inputs the data using the Scout3 format
- The nitty gritty of the tag:
    - A simple example tag of: `<Scout3-input type="textarea" label="I'm a label" is="TextArea1"` will produce:
        - a label with the value of I'm a label
        - a textarea tag
        - listeners for all of the Scout3 functions
    - How it works:
        - Listeners:
            - Getting value on entry: Uses the click function of x-tags and waits for onblur of element to report value.
- Creating your own `<Scout3>` tags
- 
- Register a new xtag element with the name `Scout3-yourname`
- include within the lifecycle `created: function(){checkid($(this).attr('is'),'Scout3-YOURTAGNAME');}`<sup>1</sup>

##### Footnotes:
1. Refer to the [X-Tag](http://x-tag.github.io/) documentation for more information on creating custom tags