## Methods

Add item:

`POST /cycle/new`

Payload: `item`

-----

Do the head item:

`POST /cycle/do`

-----

Get the head item:

`GET /cycle`

Response: `item`

## Types

Item

```
{
  "name": string,
  "frequency": float
}
```