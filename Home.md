# Endpoints

| URL | Status | Info |
|------|---|---|
| `http://artspots.ru/api/` | ![](http://eu.ehub.im/service-status/status-badge/artspots.api) | Production endpoint |
| `http://test.artspots.ru/api/` | ![](http://eu.ehub.im/service-status/status-badge/artspots.test2) | Development endpoint |

# Methods

All methods should send parameters in accordance with `Content-Type: application/json` format. API reponds with the same `application/json` format.

**Common form of response**

    {
        meta: {
            code: <Integer response code. It mainly corresponds to HTTP codes>,
            text: <String representation of response code>
        },
        <Data which depends on request/response type>
    }


## Artworks

### GET /artworks

Method returns list of artworks.

**REQUEST**

| Parameter | Note | Description |
|------|---|---|
| none |  |  |

**RESPONSE**

Response comes in common form, with `artworks` array in following format:

| Parameter | Note | Description |
|------|---|---|
| id | String | Unique identity of the artwork |
| name | String | Title of the artwork |
| description | String | Artwork description |
| location | Object | Artwork location information |
| _location.lat_ | Float | Geo latitude |
| _location.lng_ | Float | Geo longitude |
| _location.address_ | String, optional | Postal address information |
| status | Object | Artwork status |
| _status.code_ | Integer | Code of artwork status. 0 – artwork is available, 1 – artwork is stolen, 2 – artwork is destroyed |
| artists | Array, optional | Artists that performed the artwork (may be empty) |
| _artist.id_ | String | Unique identity of the artist |
| _artist.name_ | String | Artist name |
| _artist.photo_ | String | Artists picture, URL |
| photos | Array | Photos of the artwork |
| _photo.title_ | String | Title of the photo |
| _photo.thmb_ | String | Thumbnail, small preview, URL |
| _photo.big_ | String | Full resolution photo, URL |
