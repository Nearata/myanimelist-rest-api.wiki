## URI Template

```text
/search/anime?query={}&type={}&score={}&status={}&producer={}&rated={}&start_day={}&start_month={}&start_year={}&end_day={}&end_month={}&end_year={}&genres={}&genres_exclude={}&columns={}
```

## Example

```text
/search/anime?query=Tokyo Ghoul&type=tv&status=2&genres=0,1,4
```

## Query Parameters

|Parameter|Field Type||
|--|--|--|
|query|str|required, min:3|
|type|int|optional|
|score|int|optional|
|status|int|optional|
|producer|int|optional|
|rated|int|optional|
|start_day|int|optional|
|start_month|int|optional|
|start_year|int|optional|
|end_day|int|optional|
|end_year|int|optional|
|genres|str|optional|
|genres_exclude|int|optional|
|columns|str|optional|

## Type Options

|Option|Value|
|--|--|
|All|0 (default)|
|TV|1|
|OVA|2|
|Movie|3|
|Special|4|
|ONA|5|
|Music|6|

## Score Options

|Option|Value|
|--|--|
|All|0 (default)|
|Appalling|1|
|Horrible|2|
|Very Bad|3|
|Bad|4|
|Average|5|
|Fine|6|
|Good|7|
|Very Good|8|
|Great|9|
|Masterpiece|10|

## Status Options

|Option|Value|
|--|--|
|All|0 (Default)|
|Currently Airing|1
|Finished Airing|2|
|Not Yet Aired|3|

## Producer Options

Default ID: `0`

Open the link below:

```text
https://myanimelist.net/anime/producer
```

Choose a producer you like and click it. The ID is in the URL.

Example:

```text
https://myanimelist.net/anime/producer/56/A-1_Pictures
```

The ID is `56`.

## Rated Options

|Option|Value|
|--|--|
|G - All Ages|1|
|PG - Children|2|
|PG-13 - Teens 13 or older|3|
|R - 17+ (violence & profanity)|4|
|R+ - Mild Nudity|5|
|Rx - Hentai|6|

## Dates Usage

|Option|Description|
|--|--|
|start_year or end_year|4 digits|
|start_month or end_month|Between `1` and `12`|
|start_day or end_day|Between 1 and 31|

## Genres Options

|Option|Value|
|--|--|
|All|0 (Default)|
|Action|1|
|Adventure|2|
|Cars|3
|Comedy|4
|Dementia|5
|Demons|6
|Mystery|7
|Drama|8
|Ecchi|9
|Fantasy|10
|Game|11
|Hentai|12
|Historical|13
|Horror|14|
|Kids|15|
|Magic|16|
|Martial Arts|17|
|Mecha|18|
|Music|19|
|Parody|20|
|Samurai|21|
|Romance|22|
|School|23|
|Sci-Fi|24|
|Shoujo|25|
|Shoujo Ai|26|
|Shounen|27|
|Space|28|
|Sports|29|
|Super Power|30|
|Vampire|31|
|Yaoi|32|
|Yuri|
|33|
|Harem|34|
|Slice of Life|35|
|Supernatural|36|
|Military|37|
|Police|38|
|Psychological|39|
|Thriller|40|
|Seinen|41|
|Josei|42|

## Genre Exclude Options

|Option|Value|
|--|--|
|Include genres selected|0 (default)|
|Exclude genres selected|1|

## Columns Options

|Option|Value|
|--|--|
|Type|a|
|Episodes|b|
|Score|c|
|Start Date|d|
|End Date|e|
|Members|f|
|Rated|g|
