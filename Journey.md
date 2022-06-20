Welcome to the my-question-list-app wiki!

18 June - I thought of creating signup today but it needs a working create-list fucntionality to create first list, so I'll add create list, but before that I'm thinking to create get-lists.
Added fetchPrivateList functionality and Component to show private lists, need to convert it into a select button.

19 June - Converted it to Select button and select fucntionality is working. All user lists are shown as options and when selected, that list is fetched. Logic to fetch private lists and selected list questions can be moved to SelectList and List respectively. 
Need to add listId to CRUD operations on questions.

20 June - Used catch all route to handle selectedList. Updated and Moved question add, update and delete queries to question/[…params] and passed selectedList to api calls as params.

