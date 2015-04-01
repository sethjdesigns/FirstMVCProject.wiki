## Which HTTP verb is used to load the Edit form?
HTTPGet. HTTPGet is the appropriate verb when requesting data from the server. 

## Which HTTP verb is used to store updates?
HTTPPost. HTTPPost is the appropriate verb when making changes to persistent data.

## Name 4 Razor directives that can help build a form to edit and item in your model. What does each do?
 
Html.BeginForm() - creates a <form> element and fills in the right attr's

@Html.LabelFor - creates a label for the corresponding input field

@Html.EditorFor - creates an input field

@Html.ValidationMessageFor - creates a message that display when there is a data validation error

The @Html helper function fills in the appropriate name, id, and action fields that correspond to the id that is being edited. 