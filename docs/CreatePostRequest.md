

# CreatePostRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**connectedAccountId** | **UUID** | Connected account that owns this post |  |
|**content** | **String** | Post text content |  |
|**mediaItems** | [**List&lt;MediaItem&gt;**](MediaItem.md) | Media attachments (upload via /v1/media first) |  [optional] |
|**socialAccountIds** | **List&lt;UUID&gt;** | Social accounts to publish to |  |
|**scheduledFor** | **OffsetDateTime** | ISO 8601 datetime to schedule publishing. Omit for draft. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** |  |  [optional] |



