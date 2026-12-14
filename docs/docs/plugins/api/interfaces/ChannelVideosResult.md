# Interface: ChannelVideosResult

## Extends

- [`SearchVideoResult`](SearchVideoResult.md)

## Properties

### channel?

> `optional` **channel?**: [`Channel`](Channel.md)

***

### filterInfo?

> `optional` **filterInfo?**: [`FilterInfo`](FilterInfo.md)

#### Inherited from

[`SearchVideoResult`](SearchVideoResult.md).[`filterInfo`](SearchVideoResult.md#filterinfo)

***

### isLive?

> `optional` **isLive?**: `boolean`

***

### items

> **items**: [`Video`](Video.md)[]

#### Inherited from

[`SearchVideoResult`](SearchVideoResult.md).[`items`](SearchVideoResult.md#items)

***

### pageInfo?

> `optional` **pageInfo?**: [`PageInfo`](PageInfo.md)

#### Inherited from

[`SearchVideoResult`](SearchVideoResult.md).[`pageInfo`](SearchVideoResult.md#pageinfo)

***

### playlists?

> `optional` **playlists?**: [`PlaylistInfo`](PlaylistInfo.md)[]

Playlists on the tab, for tabs that list playlists rather than videos.
Shown after `items`, and paged with them by `pageInfo`.

***

### tab?

> `optional` **tab?**: `string`

Id of the tab these results belong to, so the app can mark it when the
request left `tab` undefined.

***

### tabs?

> `optional` **tabs?**: [`ChannelTab`](ChannelTab.md)[]

The channel's tabs (videos, shorts, live streams, playlists, …). The app
shows them on the channel page when there is more than one.
