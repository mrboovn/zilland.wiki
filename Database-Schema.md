# Schema
## Users
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id| integer| primary key, not null |
|email| string| indexed, unique, not null|
|password_digest| string| not null|
|session_token| string| indexed, unique, not null|
|created_at| datetime| not null|
|updated_at| datetime| not null|

## Property
| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id| integer| primary key, not null|
|seller_id| integer| foreign key, indexed, not null|
|zipcode| integer| not null|
|address| string| not null|
|city| string| not null|
|state| string| not null|
|description| string| |
|property_type| string| not null|
|price| integer| not null|
|sqft| integer| not null|
|bed_count| integer| not null|
|bath_count| integer| not null|
|created_at| datetime| not null|
|updated_at| datetime| not null|

## Watchlist
| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id| integer| primary key, not null|
|seller_id| integer| foreign key, indexed, not null|
|created_at| datetime| not null|
|updated_at| datetime| not null|
