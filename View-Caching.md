## Criteria

* is the user logged in?
* is there view content that depends on user permissions? for example, a user has to have certain permissions in order to see buttons/links to change the rank of a list member or remove it from the list

## Issues

* symfony edits don't clear the rails cache for the relevant records (for example the datatable)