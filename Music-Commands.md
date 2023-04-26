Aqukin supports Youtube searching, videos, streams and playlists!

# Play
## play queue
### Options
- query: your query includes youtube video/stream/playlist URL or keywords for search
### Description
Enqueue the given track/playlist/search result into the back of the queue

## play insert
### Options
- index (optional):  the index position you wish to insert to, `next` by default
- query: your query includes youtube video/stream/playlist URL or keywords for search
### Description
- Add the given track/playlist/search result into the specified position or at the next position to be played by default

---

# Remove
## remove track
### Options
- index (optional):  the index position of the track you wish to remove, default to the latest enqueued track
### Description
- Remove the specified track from the queue, default to the latest enqueued track

## remove range
### Options
- start (optional):  the starting index position of the range of tracks you wish to remove, default to the `next` track
- end (optional): the ending index position of the range of tracks you wish to remove, default to the `next` track
### Description
- Remove the specified range of tracks from the queue, default to the `next` track

## remove all
### Description
- Remove `all upcoming tracks` from the queue, excluding the currently playing track 

## remove duplicate
### Description
- Remove any `duplicated` tracks from the queue

---

# Loop
- Can not loop both simultaneously.

## loop track
### Options
- times (optional): the number of times you wish Aqukin to loop, default to `indefinitely` or until turned off
### Description
- Toggle looping the currently playing track

## loop queue
### Options
- times (optional): the number of times you wish Aqukin to loop, default to `indefinitely` or until turned off
### Description
- Toggle looping the current queue, including any future tracks

---

## skip
### Description
- Skip the currently playing track and proceed to the next one, if any

---

## shuffle
### Description
- Shuffling the queue

---

## volume
### Options
- type: can either be `player` (every tracks) or `track` (only the currently playing), default to track
- value: volume percentage, e.g. 1.5 means 150% of the default volume, `maximum 10`, default to 1
### Description
- Change the volume of the currently playing track or the music player

---

## pause
### Description
- Pause the music player

## resume
### Description
- Resume the music player

---

## seek
### Options
- timestamp: the time location to be sought to, in `hh:mm:ss` format
### Description
- Move the current track to the specified timestamp (hh:mm:ss) location

---

## connect
### Description
- Establish/re-establish Aqukin's voice connection to the current voice chat

## disconnect
### Description
- Disconnect Aqukin from the current voice chat
- Aqukin can be reconnected to a voice chat without losing the queue data via the `connect` command within `20 seconds` since disconnecting