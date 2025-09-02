# Flow Summary

On opening homepage calls /list?prefix=root/ to show root files. State updates keep UI synced with backend.

User can:

- Navigate folders via FolderTree.
- Create new folder → /create-folder.
- Upload files → /upload.
- Click a file → /presigned-url to preview.
- Delete a file → /delete?key=....
- Ask AI about a file → /chat/query.


Frontend calls /list to load files.

Upload sends files via /upload.

New Folder uses /create-folder.

Delete removes via /delete.

Preview/Download fetches a presigned URL with /presigned-url.