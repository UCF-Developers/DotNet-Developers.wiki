We had an issue when we tried to pre-populate an input field in the grid during inline editing and pre-populated the input field.  The problem we had was the input field was being populated but the value was not being passed back to the controller so we had to add some code to take care of the issue.   

The line of code we added was this:

```javascript
   e.model.OwnerNid = loggedInUserNid;
```

Here is the entire function from the js file:

```javascript
function onEdit(e) {
    resizeUpdateAndCancel();
    
    if (e.model.isNew()) {
        //default the MigrationStateId value
        e.model.MigrationStateId = 1;
        //Hide dropdown on MigrationGroup create
        e.container.find("span.k-dropdown").css({ display: "none" });

        //load the OwnerNid with the LoggedInUserNid
        var loggedInUserNid = $("#LoggedInUserNid").val();
        e.container.find("input[name=OwnerNid]").focus();
        e.model.OwnerNid = loggedInUserNid;
        e.container.find("input[name=OwnerNid]").val(loggedInUserNid);
    }

    e.container.find("input[name=MigrationGroupId]").attr("type", "hidden");
    e.container.find("input[name=OwnerNid]").focus();

    $(".k-button.k-button-icontext.k-grid-update").attr("title", "Update Group");
    $(".k-button.k-button-icontext.k-grid-cancel").attr("title", "Cancel");
}
```

Gist Link
<script src="https://gist.github.com/UCF-Developers/00498c48274880e8dfa0.js"></script>
