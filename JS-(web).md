# Delete entire page of reddit comments
```javascript
for (index = 0; index < 25; index++) {
    $($("a.edit-usertext")[index]).trigger("click");
	$($(".usertext-edit textarea")[index]).text("🤡");
	$($(".usertext-buttons button.save")[index]).click();
	await new Promise(resolve => setTimeout(resolve, 600));
	$($(".del-button .togglebutton")[0]).trigger("click");
	$($(".del-button .yes")[0]).trigger("click");
	await new Promise(resolve => setTimeout(resolve, 600));
}
location.reload();
```