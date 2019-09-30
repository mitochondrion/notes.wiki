## Console recipes
Delete entire page of reddit comments:
```javascript
// Uses a basic for loop instead of $.each() in order to delay clicks by awaiting promises 
for (index = 0; index < 25; index++) {
    console.log("Erasing " + index);
    $($("a.edit-usertext")[index]).trigger("click");
    $($(".usertext-edit textarea")[index]).text("🤡");
    $($(".usertext-buttons button.save")[index]).click();
    console.log("Erased " + index);
    await new Promise(resolve => setTimeout(resolve, 800));
    console.log("Deleting " + index);
    $($(".del-button .togglebutton")[0]).trigger("click");
    $($(".del-button .yes")[0]).trigger("click");
    console.log("Deleted " + index);	
    await new Promise(resolve => setTimeout(resolve, 800));
}
location.reload();
```

Download entire NHIS dataset:
```javascript
// Uses a basic for loop instead of $.each() in order to delay clicks by awaiting promises 

buttons = $(".variablesList .checkbox-column .add_variable:visible");
buttonsSize = buttons.size();
console.log("=====> ADD-BUTTONS ON PAGE: " + buttonsSize);

for (index = 0; index < buttonsSize; index++) {
    $(buttons[index]).trigger("click");
    await new Promise(resolve => setTimeout(resolve, 175));
}
await new Promise(resolve => setTimeout(resolve, 1000));
$("a.next_page")[0].click();

// buttons = $(".variablesList .checkbox-column .add_variable:visible"); buttonsSize = buttons.size(); console.log("=====> ADD-BUTTONS PAGE: " + buttonsSize); for (index = 0; index < buttonsSize; index++) { $(buttons[index]).trigger("click"); await new Promise(resolve => setTimeout(resolve, 175)); }; await new Promise(resolve => setTimeout(resolve, 1000)); $("a.next_page")[0].click();
```