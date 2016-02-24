# Endpoints

| URL | Status | Info |
|------|---|---|
| `http://artspots.ru/api/` | ![](http://eu.ehub.im/service-status/status-badge/artspots.api) | Production endpoint |
| `http://test.artspots.ru/api/` | ![](http://eu.ehub.im/service-status/status-badge/artspots.test) | Development endpoint |

# Object formats

This chapter contains format of all the objects that may be returned by the API. We will not describe format of objects inside each particular method, but reference to this chapter will be assumed.

### Photo

This object represents photo.

| Parameter | Note | Description |
|------|---|---|
| id | String | Unique identity of the object |
| title | String, optional | Title of the photo |
| thumbnail | URL | Thmbnail image (150x200) |
| fullres | URL | Full resolution photo |
| blurred | URL, optional | Blurred variant of full resolution photo |

### Artist

This object represents artist.

| Parameter | Note | Description |
|------|---|---|
| id | String | Unique identity of the object |
| name | String | Username of the artist |
| photo | URL | Photo of the artist |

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
