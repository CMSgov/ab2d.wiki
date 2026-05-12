⚠️ **Draft Notice — AB2D v3 Migration Guide** 

This page is a work in progress and is currently under active construction.

Version 3 (v3) of the AB2D API is currently under development. The information on this page is draft content, subject to change, and should not be considered official until AB2D v3 is formally announced.

Please disregard any instructions or guidance on this page until that time.

## Making requests to AB2D v3

AB2D v3 uses similar endpoints and workflows to AB2D v2. You can follow the same steps as you did in v2 to access v3 data, with the addition of the typeFIlter parameter.

You’ll still need a bearer token to call the API. Use the production identity provider (idm.cms.gov), production URL (api.ab2d.cms.gov), and credentials issued by the AB2D team to access production data.

### Export

Create a job to request sandbox data. You should receive a response with the job ID (job_uuid).
```
GET /api/v3/fhir/Patient/$export
```

If it takes more than 30 hours to retrieve and download the data, the request will time out and fail. Try using “since” and “until” parameters when running a job to filter the claims data returned and reduce file size.

### Status
Once a job has been created, get a status update using the job ID from the first step. If the job is complete, the request will return a 200 response code. If it is in progress, it will return a 202 code.
```
GET /api/v3/fhir/Job/{job_uuid}/$status
```
Too many status requests can result in a “Retry-After” response in the header. Wait a short period of time before making any more requests.

### Download
Once the job is complete, the response will return a list of file URLs. In each file URL, you can identify the job ID (job_uuid) and file name:
```
https://sandbox.ab2d.cms.gov/api/v3/fhir/Job/{job_uuid}/file/{file_name}
```

Download the file using the job ID and file name. Large files may take significantly longer to download. Files and job IDs expire and are removed after 72 hours.
```
GET /api/v3/fhir/Job/{job_uuid}/file/{file_name}
```

You can speed up download times by requesting compressed files in gzip format with the optional `Accept-Encoding: gzip` header in your command. Afterward, decompress (unzip) the gzip files into NDJSON format.

### Cancellation
You can cancel a job, but only if it hasn’t been completed.
```
DELETE /api/v3/fhir/Job/{job_uuid}/$status
```


