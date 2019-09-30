## Console recipes
Delete entire page of reddit comments:
```javascript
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
$(".variablesList .checkbox-column .add_variable:visible").each(
    function(index, element) {
        element.trigger("click");
        await new Promise(resolve => setTimeout(resolve, 500));
    }
);
```