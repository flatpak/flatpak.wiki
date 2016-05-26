The document portal is a D-Bus API that provides indirect file access to sandboxed applications. The basic idea of the portal is that sandboxed apps are not allowed to directly open files (outside the filesystem ''playground'' that is part of the sandbox). Instead, the apps are given cookies, with which they can call into the document portal to obtain a fd for reading the file contents, or update the file with new content.

The document portal maintains a database that maps cookies to files. It also stores access permissions per-application.

To open a document, apps call the content portal, which interacts with the user to select the document
to open, then adds it to the document portal, and returns a cookie to the caller.

## org.freedesktop.portal.DocumentPortal

The document portal takes the name org.freedesktop.portal.!DocumentPortal on the session bus.

The interface by the same name is implemented by the portal at the object path /org/freedesktop/portal/document.

### Methods

`Add :: (s) → (s)`

Adds a URI to the database, and returns an ID for it. This call is not available from inside the sandbox, it is used by the content chooser which runs outside the sandbox.

The sole parameter (`s`) is a URI.

The return value is a unique ID for the document. After this call, the document is represented at the object path /org/freedesktop/portal/document/''ID''.

`New :: (ss) → (s)`

This creates a new document in a given location with a given title. The filename is based on the title, but if a file
by that name already exists, a different name is picked.

The first parameter (`s`) is a base URI.

The second parameter (`s`) is the title for the document.

The return value is a unique ID for the document.

## org.freedesktop.portal.Document

Every document that is known to the portal is exported on the bus at the object path /org/freedesktop/portal/document/''ID'', where ''ID'' is the ID for the document, and it implements the org.freedesktop.portal.Document interface.

### Methods

`GrantPermissions :: (sas) → (s)`

Grants access to the document to a sandboxed app. This call is available to applications inside the sandbox, provided they have the grant-permissions privilege for the document. They can only pass on permissions that they have themselves.

The first parameter (`s`) is the application ID of the app to which to grant the permissions.

The second parameter (`as`) is an array of strings naming the permissions to grant. The allowed permissions are 'read', 'write' and 'grant-permissions'.

The return value is a unique ID for the permissions. It can be used with RevokePermissions.

`RevokePermissions :: (s) → ()`

Revokes access to the document granted by a previous !GrantPermissions call. This call is available to applications inside the sandbox, provided they have the grant-permissions privilege for the document.
f
The sole parameter (`s`) is the ID returned by GrantPermissions.

`Read :: () → (h)`

Opens the document for reading. This call is available to applications that have the read privilege for the document.

The return value is a file descriptor that can be used to read the contents of the document.

`PrepareUpdate :: (sas) → (uh)`

Opens a document for writing. The new contents of the document will not be visible to others before the matching !FinishUpdate call. This call is available to applications that have the write privilege for the document.

The first parameter (`s`) is an etag. It is not currently used for anything.

The second parameter (`as`) is an array of strings, to be used as flags. It is not currently used for anything.

The first return value (`u`) is a unique identifier for this update operation. It needs to be passed to the matching !FinishUpdate call.

The second return value (`h`) is a file descriptor that the new contents of the document should be written to.

`FinishUpdate :: (u) → ()`

Completes a document update that was started with a !PrepareUpdate call and replaces the document contents. This call is available to applications that have the write privilege for the document.

The sole parameter (`u`) is the unique identifier for the update operation that was returned by the matching !PrepareUpdate call.

`AbortUpdate :: (u) → ()`

Aborts a document update that was started with a !PrepareUpdate call without replacing the document contents. This call
is available to applications that have the write privilege for the document.

The sole parameter (`u`) is the unique identifier for the update operation that was returned by the matching !PrepareUpdate call.

`GetInfo :: (as) → (a{sv})`

Requests metadata for a document. This call is available to applications that have the read privilege for the document.

The sole parameter (`as`) is a list of attribute names. The names are taken from GIO's !GFileInfo. Only a few attributes
are currently supported.

The return value is a vardict mapping attribute names to their values.

## org.freedesktop.portal.ContentPortal

The content portal takes the name org.freedesktop.portal.!ContentPortal on the session bus.

The interface by the same name is implemented by the portal at the object path /org/freedesktop/portal/content.

### Methods

`Open :: (as) → (s)`

Presents a content chooser UI to the user, adds the selected document to the document portal, grants read, write and grant-permissions permissions to the caller and returns the ID for the selected document.

The sole parameter (`as`) is an array of strings representing the requested types of document. This argument is currently unused.

The return value (`s`) is the unique identifier for the document.

`Create :: (s) → (s)`

Presents a content chooser UI to the user, to choose the name for a new file, adds the new document to the document portal, grants read, write and grant-permissions permissions to the caller and returns the ID for the new document.

The sole parameter (`s`) is the title for the document.

The return value (`s`) is the unique identifier for the new document.
