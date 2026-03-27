

# WebhookCreated

Returned only at creation time (includes the signing secret)

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  [optional] |
|**url** | **URI** |  |  [optional] |
|**events** | **List&lt;WebhookEventType&gt;** |  |  [optional] |
|**isActive** | **Boolean** |  |  [optional] |
|**secret** | **String** | HMAC-SHA256 signing secret. Only shown once at creation. |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |



