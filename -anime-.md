## URI Template

``
/anime/{mal_id:int}/{request}/{page_number:int}
``

## Example usage

https://myanimelist.net/anime/1/Cowboy_Bebop - ``1`` is the mal_id

``
{{scheme}}://{{address}}/anime/{{mal_id}}/{{request}}
``

``
{{scheme}}://{{address}}/anime/{{mal_id}}/episodes/{{page_number}}
``

## Table

|Request|Parameter
|-|-|
|characters|
|clubs|
|details|
|episodes|page_number (required)|
|featured|
|moreinfo|
|news|
|pictures|
|recommendations|
|reviews|page_number (required)|
|staff|
|stats|