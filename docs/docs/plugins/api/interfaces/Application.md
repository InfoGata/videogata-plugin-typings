# Interface: Application

## Properties

### networkRequest

> **networkRequest**: (`input`, `init?`) => `Promise`\<`Response`\>

Make a networkRequest from parent VideoGata frame rather from plugin frame.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/fetch)

#### Parameters

##### input

`RequestInfo` \| `URL`

##### init?

`RequestInit`

#### Returns

`Promise`\<`Response`\>

## Methods

### addPlaylists()

> **addPlaylists**(`playlists`): `Promise`\<`void`\>

Adds or updates playlists. Playlists with the same id are updated.

#### Parameters

##### playlists

[`Playlist`](Playlist.md)[]

#### Returns

`Promise`\<`void`\>

***

### addVideosToPlaylist()

> **addVideosToPlaylist**(`playlistId`, `videos`): `Promise`\<`void`\>

Adds videos to a playlist

#### Parameters

##### playlistId

`string`

id of playlist

##### videos

[`Video`](Video.md)[]

Videos being added to playlist

#### Returns

`Promise`\<`void`\>

***

### createNotification()

> **createNotification**(`notification`): `Promise`\<`void`\>

Show user a notification on the bottom left of the screen

#### Parameters

##### notification

[`NotificationMessage`](NotificationMessage.md)

#### Returns

`Promise`\<`void`\>

***

### endVideo()

> **endVideo**(): `Promise`\<`void`\>

Used to signal that current video embedded in player has ended.

#### Returns

`Promise`\<`void`\>

#### Remarks

This method must be called in order for VideoGata to determine when to go to the next video in a playlist.

***

### getAuthHeaders()

> **getAuthHeaders**(`host`): `Promise`\<`Record`\<`string`, `string`\>\>

Request headers captured during this plugin's login for the domain that
`host` falls under, as declared in `authentication.domainHeadersToFind`
in `manifest.json`.

#### Parameters

##### host

`string`

A hostname, e.g. `www.youtube.com`. It is matched against the
declared domain suffixes (`.youtube.com`) the same way the app decides
which requests are allowed to carry credentials.

#### Returns

`Promise`\<`Record`\<`string`, `string`\>\>

#### Remarks

Returns an empty object when the user isn't logged in, when the
platform has no login support, or when `host` falls under no domain this
plugin declared.

***

### getCorsProxy()

> **getCorsProxy**(): `Promise`\<`string` \| `undefined`\>

Get cors proxy configured in settings.

#### Returns

`Promise`\<`string` \| `undefined`\>

***

### getLocale()

> **getLocale**(): `Promise`\<`string`\>

Get locale configured in settings.

#### Returns

`Promise`\<`string`\>

***

### getPlaylists()

> **getPlaylists**(): `Promise`\<[`Playlist`](Playlist.md)[]\>

Get the user's current playlists.

#### Returns

`Promise`\<[`Playlist`](Playlist.md)[]\>

***

### getPlaylistsInfo()

> **getPlaylistsInfo**(): `Promise`\<[`PlaylistInfo`](PlaylistInfo.md)[]\>

Get the users's current playlists metadata without tracks.

#### Returns

`Promise`\<[`PlaylistInfo`](PlaylistInfo.md)[]\>

***

### getPluginId()

> **getPluginId**(): `Promise`\<`string`\>

Get the current plugin's id.

#### Returns

`Promise`\<`string`\>

***

### getPlugins()

> **getPlugins**(): `Promise`\<[`PluginInfo`](PluginInfo.md)[]\>

Get user's currently installed plugins.

#### Returns

`Promise`\<[`PluginInfo`](PluginInfo.md)[]\>

***

### getTheme()

> **getTheme**(): `Promise`\<[`Theme`](../type-aliases/Theme.md)\>

Returns the user's current theme

#### Returns

`Promise`\<[`Theme`](../type-aliases/Theme.md)\>

***

### installPlugins()

> **installPlugins**(`plugins`): `Promise`\<`void`\>

Open user dialog for user to optionally install plugins

#### Parameters

##### plugins

[`PluginInfo`](PluginInfo.md)[]

#### Returns

`Promise`\<`void`\>

***

### isLoggedIn()

> **isLoggedIn**(): `Promise`\<`boolean`\>

Returns true if thec user has been to logged in based in what is in
authentication in the manifest

#### Returns

`Promise`\<`boolean`\>

***

### isNetworkRequestCorsDisabled()

> **isNetworkRequestCorsDisabled**(): `Promise`\<`boolean`\>

Used to determine whether requests from networkRequest are restricted by CORs.

#### Returns

`Promise`\<`boolean`\>

***

### onCanParseUrl()?

> `optional` **onCanParseUrl**(`url`, `type`): `Promise`\<`boolean`\>

Callback method that checks to see if url can be parsed by plugin
so that onLookupPlaylistUrl returns results

#### Parameters

##### url

`string`

##### type

[`ParseUrlType`](../type-aliases/ParseUrlType.md)

#### Returns

`Promise`\<`boolean`\>

***

### onChangeTheme()

> **onChangeTheme**(`theme`): `Promise`\<`void`\>

Callback method that is called after a users changes theme

#### Parameters

##### theme

[`Theme`](../type-aliases/Theme.md)

#### Returns

`Promise`\<`void`\>

***

### onGetChannelVideos()?

> `optional` **onGetChannelVideos**(`request`): `Promise`\<[`ChannelVideosResult`](ChannelVideosResult.md)\>

Callback method that gets a channel's videos.  Used on `/plugins/:pluginId/channels/:apiId`

#### Parameters

##### request

[`ChannelVideosRequest`](ChannelVideosRequest.md)

#### Returns

`Promise`\<[`ChannelVideosResult`](ChannelVideosResult.md)\>

#### Remarks

Return `tabs` to split the channel page into tabs; the app then
passes the chosen one back as `request.tab`.

***

### onGetCommentReplies()?

> `optional` **onGetCommentReplies**(`request`): `Promise`\<[`VideoCommentsResult`](VideoCommentsResult.md)\>

Callback method to return replies to a VideoComment.

#### Parameters

##### request

[`CommentReplyRequest`](CommentReplyRequest.md)

#### Returns

`Promise`\<[`VideoCommentsResult`](VideoCommentsResult.md)\>

***

### onGetLiveVideo()?

> `optional` **onGetLiveVideo**(`requeset`): `Promise`\<[`Video`](Video.md) \| `undefined`\>

Callback method to get live video information. Used on `/plugins/:pluginId/channels/:apiId/live`

#### Parameters

##### requeset

[`GetLiveVideoRequest`](GetLiveVideoRequest.md)

#### Returns

`Promise`\<[`Video`](Video.md) \| `undefined`\>

***

### onGetPlaylistVideos()?

> `optional` **onGetPlaylistVideos**(`request`): `Promise`\<[`PlaylistVideosResult`](PlaylistVideosResult.md)\>

Callback method that gets a playlist's videos.  Used on `/plugins/:pluginId/playlists/:apiId`

#### Parameters

##### request

[`PlaylistVideoRequest`](PlaylistVideoRequest.md)

#### Returns

`Promise`\<[`PlaylistVideosResult`](PlaylistVideosResult.md)\>

***

### onGetSearchSuggestions()?

> `optional` **onGetSearchSuggestions**(`request`): `Promise`\<`string`[]\>

Callback method that takes a query and returns search suggestions

#### Parameters

##### request

[`GetSearchSuggestionsRequest`](GetSearchSuggestionsRequest.md)

#### Returns

`Promise`\<`string`[]\>

***

### onGetTopItems()?

> `optional` **onGetTopItems**(): `Promise`\<[`SearchAllResult`](SearchAllResult.md)\>

Callback method to return items to display on Home page.

#### Returns

`Promise`\<[`SearchAllResult`](SearchAllResult.md)\>

***

### onGetUserChannels()?

> `optional` **onGetUserChannels**(`request`): `Promise`\<[`SearchChannelResult`](SearchChannelResult.md)\>

Callback method that gets a user's subscribed channels.

#### Parameters

##### request

[`UserChannelRequest`](UserChannelRequest.md)

#### Returns

`Promise`\<[`SearchChannelResult`](SearchChannelResult.md)\>

***

### onGetUserFeed()?

> `optional` **onGetUserFeed**(`request`): `Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

Callback method that gets the signed-in user's personalized feed, shown
on the Home page in preference to `onGetTopItems`.

#### Parameters

##### request

[`UserFeedRequest`](UserFeedRequest.md)

#### Returns

`Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

#### Remarks

Return an empty `items` array when there is no signed-in feed
to show; the app then falls back to `onGetTopItems`.

***

### onGetUserPlaylists()?

> `optional` **onGetUserPlaylists**(`request`): `Promise`\<[`SearchPlaylistResult`](SearchPlaylistResult.md)\>

Callback method that gets user playlists.  Used on `/plugins/:pluginId/playlists`

#### Parameters

##### request

[`UserPlaylistRequest`](UserPlaylistRequest.md)

#### Returns

`Promise`\<[`SearchPlaylistResult`](SearchPlaylistResult.md)\>

***

### onGetVideo()?

> `optional` **onGetVideo**(`request`): `Promise`\<[`Video`](Video.md)\>

Callback method to get video information. Used on `/plugins/:pluginId/videos/:apiId`

#### Parameters

##### request

[`GetVideoRequest`](GetVideoRequest.md)

#### Returns

`Promise`\<[`Video`](Video.md)\>

***

### onGetVideoComments()?

> `optional` **onGetVideoComments**(`request`): `Promise`\<[`VideoCommentsResult`](VideoCommentsResult.md)\>

Callback method to return video comments.

#### Parameters

##### request

[`VideoCommentsRequest`](VideoCommentsRequest.md)

#### Returns

`Promise`\<[`VideoCommentsResult`](VideoCommentsResult.md)\>

***

### onIsLoggedIn()

> **onIsLoggedIn**(): `Promise`\<`boolean`\>

Callback method to check if currently logged in

#### Returns

`Promise`\<`boolean`\>

***

### onLogin()

> **onLogin**(`request`): `Promise`\<`void` \| [`LoginResponse`](LoginResponse.md)\>

Callback method to handle login from the host.
When popupName is provided, the host has opened a blank popup with that
name. Return `{ url }` to have the host navigate the popup.
Put `state={"pluginId": <id>}` in the OAuth url so the mobile app can
route the callback back to the right plugin.

#### Parameters

##### request

[`LoginRequest`](LoginRequest.md)

#### Returns

`Promise`\<`void` \| [`LoginResponse`](LoginResponse.md)\>

***

### onLoginCallback()

> **onLoginCallback**(`request`): `Promise`\<`void`\>

Callback method to handle the OAuth callback URL relayed by the host.
Called after the popup redirects back with the full callback URL.

#### Parameters

##### request

[`LoginCallbackRequest`](LoginCallbackRequest.md)

#### Returns

`Promise`\<`void`\>

***

### onLogout()

> **onLogout**(): `Promise`\<`void`\>

Callback method to handle logout from the host

#### Returns

`Promise`\<`void`\>

***

### onLookupPlaylistUrl()?

> `optional` **onLookupPlaylistUrl**(`url`): `Promise`\<[`Playlist`](Playlist.md)\>

Callback method that takes a url and returns a playlist.
Used on the `/playlists` page.

#### Parameters

##### url

`string`

#### Returns

`Promise`\<[`Playlist`](Playlist.md)\>

***

### onLookupVideoUrls()?

> `optional` **onLookupVideoUrls**(`urls`): `Promise`\<[`Video`](Video.md)[]\>

Callback method that takes urls and returns videos.

#### Parameters

##### urls

`string`[]

#### Returns

`Promise`\<[`Video`](Video.md)[]\>

***

### onPostLogin()?

> `optional` **onPostLogin**(): `Promise`\<`void`\>

Callback method that is called after the user has logged in

#### Returns

`Promise`\<`void`\>

***

### onPostLogout()?

> `optional` **onPostLogout**(): `Promise`\<`void`\>

Callback method that is called after the user has logged out

#### Returns

`Promise`\<`void`\>

***

### onSearchAll()?

> `optional` **onSearchAll**(`request`): `Promise`\<[`SearchAllResult`](SearchAllResult.md)\>

Callback method to return search results on `/search`

#### Parameters

##### request

[`SearchRequest`](SearchRequest.md)

#### Returns

`Promise`\<[`SearchAllResult`](SearchAllResult.md)\>

#### Remarks

This method must be set for the plugin to show on the
`/search` page

***

### onSearchChannels()?

> `optional` **onSearchChannels**(`request`): `Promise`\<[`SearchChannelResult`](SearchChannelResult.md)\>

Callback method to return playlist search channels on `/search`

#### Parameters

##### request

[`SearchRequest`](SearchRequest.md)

#### Returns

`Promise`\<[`SearchChannelResult`](SearchChannelResult.md)\>

#### Remarks

This method must be set for channel pagination to work on the
`/search` page

***

### onSearchChannelVideos()?

> `optional` **onSearchChannelVideos**(`request`): `Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

Callback method that searches within a single channel's videos.
Used on `/plugins/:pluginId/channels/:apiId?q=`

#### Parameters

##### request

[`ChannelSearchRequest`](ChannelSearchRequest.md)

#### Returns

`Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

#### Remarks

When this method is not defined, the app does not show a search
box on the channel page.

***

### onSearchPlaylists()?

> `optional` **onSearchPlaylists**(`request`): `Promise`\<[`SearchPlaylistResult`](SearchPlaylistResult.md)\>

Callback method to return playlist search results on `/search`

#### Parameters

##### request

[`SearchRequest`](SearchRequest.md)

#### Returns

`Promise`\<[`SearchPlaylistResult`](SearchPlaylistResult.md)\>

#### Remarks

This method must be set for playlist pagination to work on the
`/search` page

***

### onSearchVideos()?

> `optional` **onSearchVideos**(`request`): `Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

Callback method to return video search results on `/search`

#### Parameters

##### request

[`SearchRequest`](SearchRequest.md)

#### Returns

`Promise`\<[`SearchVideoResult`](SearchVideoResult.md)\>

#### Remarks

This method must be set for video pagination to work on the
`/search` page

***

### onSyncDownload()

> **onSyncDownload**(`request`): `Promise`\<[`SyncDownloadResponse`](SyncDownloadResponse.md)\>

Callback method to download sync data from cloud storage

#### Parameters

##### request

[`SyncDownloadRequest`](SyncDownloadRequest.md)

#### Returns

`Promise`\<[`SyncDownloadResponse`](SyncDownloadResponse.md)\>

***

### onSyncUpload()

> **onSyncUpload**(`request`): `Promise`\<[`SyncUploadResponse`](SyncUploadResponse.md)\>

Callback method to upload sync data to cloud storage.
Plugins that define both onSyncUpload and onSyncDownload can be chosen
as the cloud sync provider in Settings.

#### Parameters

##### request

[`SyncUploadRequest`](SyncUploadRequest.md)

#### Returns

`Promise`\<[`SyncUploadResponse`](SyncUploadResponse.md)\>

***

### onUiMessage()?

> `optional` **onUiMessage**(`message`): `Promise`\<`void`\>

Callback method that receives parent.postMessage requests from UI frames.

#### Parameters

##### message

`any`

#### Returns

`Promise`\<`void`\>

***

### onUsePlayer()?

> `optional` **onUsePlayer**(): `Promise`\<`boolean`\>

Callback method to determine whether to use video player set in manifest.json.
The player is used by default when it is set in manifest.json, but this method can disable it.

#### Returns

`Promise`\<`boolean`\>

***

### postUiMessage()

> **postUiMessage**(`msg`): `Promise`\<`void`\>

Sends a message to ui frames like `options` and `player` set in `manifest.json`.

#### Parameters

##### msg

`any`

#### Returns

`Promise`\<`void`\>
