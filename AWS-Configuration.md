## AWS configuration: S3 and CloudFront

### S3
Buckets should have this CORS configuration:

```xml
<CORSConfiguration>
	<CORSRule>
		<AllowedOrigin>*</AllowedOrigin>
                <AllowedMethod>GET</AllowedMethod>
                <AllowedMethod>PUT</AllowedMethod>
                <AllowedMethod>POST</AllowedMethod>
                <AllowedMethod>DELETE</AllowedMethod>
                <AllowedMethod>HEAD</AllowedMethod>
		<MaxAgeSeconds>3000</MaxAgeSeconds>
		<AllowedHeader>*</AllowedHeader>
	</CORSRule>
</CORSConfiguration>
```

### CloudFront
Create four S3 Origins, one each for these buckets:
  - `VIDEO_S3_BUCKET`
  - `VIDEO_S3_THUMBNAIL_BUCKET`, 
  - `VIDEO_S3_SUBTITLE_BUCKET`
  - `VIDEO_S3_TRANSCODE_BUCKET`

For each origin:
  - Restrict Bucket Access
  - Origin Access Identity: Use an Existing Identity
  - Your Identities: select an existing CloudFront user (create if necessary)

Create behaviors for each bucket:
  - Allowed HTTP methods: `GET, HEAD, OPTIONS`
  - Whitelist Headers: `Access-Control-Request-Headers`,`Access-Control-Request-Method`, `Origin`
  - Restrict Viewer Access: No

  - `VIDEO_S3_TRANSCODE_BUCKET` bucket:
      - Precedence: 0
      - Path pattern: `transcoded/*`
   - `VIDEO_S3_SUBTITLE_BUCKET` bucket:
       - Precedence: 1
       - Path pattern: `subtitles/*`
  - `VIDEO_S3_THUMBNAIL_BUCKET`
      - Precedence 2:
      - Path pattern: `thumbnails/*`
  - `VIDEO_S3_BUCKET`
      - Precedence 3:
      - Path pattern: `Default(*)`
