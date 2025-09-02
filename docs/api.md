## Routes for backend

1. List Files & Folders

GET /list?prefix=<path>

### Query Parameters

| Name | Type     | Description             |
|------|----------|-------------------------|
| key  | `string` | Full S3 object key.     |

### Behavior
- The `key` must be the **exact S3 object key** (e.g., `"root/docs/file1.txt"`).  
- If the object exists:
  - `/presigned-url` → generates a temporary **download/preview URL** (valid for 600 seconds).  
  - `/delete` → permanently **deletes the file** from S3.  
- If the object does not exist, S3 will raise a `ClientError` → API returns `500 Internal Server Error`.  


Response
```bash
{
  "files": [
    {
      "key": "root/docs/file1.txt",
      "name": "file1.txt",
      "size": 1234,
      "lastModified": "2025-09-02T15:30:00",
      "contentType": "text/plain"
    }
  ],
  "folders": [
    {
      "key": "root/docs/",
      "name": "docs"
    }
  ],
  "totalStorage": 1234
}
```

2 . Get Presigned URL

GET /presigned-url?key=<fileKey>

### Query Parameters

| Name | Type     | Description             |
|------|----------|-------------------------|
| key  | `string` | Full S3 object key.     |

### Behavior
- The `key` must be the **exact S3 object key** (e.g., `"root/docs/file1.txt"`).  
- If the object exists:
  - `/presigned-url` → generates a temporary **download/preview URL** (valid for 600 seconds).  
  - `/delete` → permanently **deletes the file** from S3.  
- If the object does not exist, S3 will raise a `ClientError` → API returns `500 Internal Server Error`.  

Response
{
  "url": "https://s3.amazonaws.com/...signed_url..."
}

3 . Create Folder

POST /create-folder

Request Body
{
  "path": "root/newFolder/"
}

### Behavior

- Ensures path ends with /.
- Uploads an empty object with that key to simulate a "folder".

Response
{ "message": "Folder 'root/newFolder/' created successfully" }

4 . Upload Files
POST /upload

Request Body (multipart/form-data)
- path: folder path (e.g., "root/docs/")
- files: one or more uploaded files

Example:

path = root/docs/
files = file1.txt, file2.png

### Behavior

Saves each file at path + filename.

Preserves MIME type using ExtraArgs={"ContentType": ...}.
    
Response
```bash

{
  "upload_responses": [
    { "filename": "file1.txt", "status": "success" },
    { "filename": "file2.png", "status": "success" }
  ]
}
```

6. Delete File
DELETE /delete?key=<fileKey>

### Query Parameters

| Name | Type     | Description                     |
|------|----------|---------------------------------|
| key  | `string` | Full S3 object key to delete.   |

### Behavior
- The `key` must exactly match the file’s S3 object key (e.g., `"root/images/photo.png"`).  
- If the object exists:
  - It is **permanently removed** from the S3 bucket.  
  - API responds with a success message:  
    ```json
    { "message": "File 'root/images/photo.png' deleted successfully" }
    ```
- If the object does not exist:
  - S3 will still return a success (S3 `delete_object` is idempotent).  
  - No error is thrown, but nothing is actually deleted.  
- If S3 client fails (e.g., bad credentials, bucket issues), the API returns `500 Internal Server Error`.  
