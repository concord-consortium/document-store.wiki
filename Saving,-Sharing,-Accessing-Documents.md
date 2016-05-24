## Save and load as an owner

As a user logged into the Document Server, we can make a credentialed POST `/document/save`, which will save a new document with ourselves as the owner.

As the owner, we can load the document from `/document/open`. No one else can load the document, *unless* the document contains the property `_permissions: 1` at the top level.

As the owner we can also save diffs to the document, by posting to `/document/patch`.

## Share a document

Sharing a document is as simple as saving a document that contains the property `_permissions: 1` at the top level.

## Save without logging in

We can save a document anonymously simply by making an uncredentialed post to the save url. This document cannot be updated by anyone, **unless** we also provide a runKey, by POSTing to `document/save?runKey=xyz`. Another user can then edit this document by saving (uncredentialed) using the same runKey.

## Cloud File Manager sharing system

The CFM allows a user to create a document, share a snapshot of it, continue to update the original document, and then update the snapshot. This is achieved by

1. Create and save a document under user's own account
2. Create and save a duplicate, anonymously
3. Save the runKey generated for the shared document in the original document
4. Use that runKey to update (or delete) the shared view

## LARA authoring and student running

1. An author can create a shared document in the document store and embeds it in LARA.
2. The student opens LARA and the document server's Launch page is shown.
3. A unique runKey is created for a learner by the document store
4. The user can open the shared document, but not save to it (as they are not the owner)
5. Using the unique runKey, they can save back to the original document, and the document-store will automatically create a new document for them, and pass back the id of the new document.


# Notes

We check user authentication by sending a GET request to http://document-store.herokuapp.com/user/info, which will return something like

`{"valid":true,"sessionToken":"abc123","enableLogging":false,"privileges":0,"useCookie":false,"enableSave":true,"username":"sfentress","name":"Sam Fentress"}`