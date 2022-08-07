HTML block template example:

```html
<template id="example">
    <span>I am an example</span>

    <settings>
        <span>I'm a setting?</span>
        <input type="checkbox" onchange="setBlockSetting(getBlockByChild(this), 'settingId', this.checked)">
        <img src="/img/transparent.png" onload="this.previousElementSibling.checked = getBlockSetting(getBlockByChild(this), 'showMS')" alt="" tabindex="-1">
    </settings>
</template>
```

In this case, when the template is placed as a **block**, we will render the text "I am an example".


The `<settings>`-section won't be rendered inside the block, but will be hidden, or moved into the block settings menu.  

Then, if in **edit mode**, the block has, in addition to the settings every block has, a custom setting. The setting is defined by `settingId` and describes itself to the user by `I'm a setting?` 
- The description is handled by `<span>`
- The value / value saving is handled by `<input>`
- The value display is handled by `<img>`

In this case, the setting doesn't do anything besides being an example.