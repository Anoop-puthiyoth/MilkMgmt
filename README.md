# MilkMgmt

## S3 deployment

The app loads `MilkTracker.xlsx` from S3, but a static S3 website cannot write
objects back to the bucket from browser JavaScript. Configure an API Gateway /
Lambda endpoint that returns a presigned S3 PUT URL, then define these values
before loading `MilkTracker.html`:

```html
<script>
  window.MILK_TRACKER_FILE_URL =
    'https://your-bucket.s3.amazonaws.com/MilkTracker.xlsx';
  window.MILK_TRACKER_UPLOAD_URL =
    'https://your-api.example.com/milk-tracker/upload';
</script>
```

The upload endpoint receives:

```json
{
  "key": "MilkTracker.xlsx",
  "contentType": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
}
```

It must return JSON containing an `uploadUrl` field. The browser then uploads
the generated workbook with `PUT` to that URL. Enable CORS on both the API
Gateway endpoint and the presigned S3 URL, and ensure the S3 object is readable
by the app (or expose a signed download URL instead of the public S3 URL).