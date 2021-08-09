## URI Template

```text
{scheme}://{address}/anime?mal_id={id}&mal_request={request}&page_number={number}
```

## Example

https://myanimelist.net/anime/1/Cowboy_Bebop - `1` is the ID

```text
http://127.0.0.1:8765/anime?mal_id={id}&mal_request={request}
```

```text
http://127.0.0.1:8765/anime?mal_id={id}&mal_request={request}&page_number={number}
```

## Table

|mal_request|page_number
|-|-|
|characters|
|clubs|
|details|
|episodes|required|
|featured|
|moreinfo|
|news|
|pictures|
|recommendations|
|reviews|required|
|staff|
|stats|