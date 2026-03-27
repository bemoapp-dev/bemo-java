

# Post


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  [optional] |
|**userId** | **UUID** |  |  [optional] |
|**connectedAccountId** | **UUID** |  |  [optional] |
|**content** | **String** | Post text content (max 63,206 characters) |  [optional] |
|**mediaItems** | [**List&lt;MediaItem&gt;**](MediaItem.md) |  |  [optional] |
|**socialAccounts** | [**List&lt;SocialAccountEntry&gt;**](SocialAccountEntry.md) |  |  [optional] |
|**status** | **PostStatus** |  |  [optional] |
|**scheduledFor** | **OffsetDateTime** |  |  [optional] |
|**publishedAt** | **OffsetDateTime** |  |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**publishAttempts** | **Integer** |  |  [optional] |
|**lastError** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |



