# Lantern Relay

A cozy path puzzle. Move one tile at a time, light numbered lanterns in order, and reach the gate without crossing your trail. There are six levels. Tap or click an adjacent tile, or focus the board and use the arrow keys. Undo backs up one move. Completed levels are saved.

## Publish on your website

Open `website/index.html` in a browser to play. Upload that file to a folder such as `/games/lantern-relay/` on your website, then open that folder's URL. The game is self-contained and works on static hosting. The website version stores completed levels in the player's browser.

## Submit to YouTube Playables

1. Host the website version and use its public URL as your playable demo when filling in the [Playables interest form](https://docs.google.com/forms/d/e/1FAIpQLSdvdQ0lgIq2369aemj1O6w8R8FwGn9O5ARRGODDDUbVINCRJQ/viewform).
2. After your channel is invited, upload `lantern-relay-youtube.zip` in the [Developer Portal](https://developers.google.com/youtube/gaming/playables/developer_portal). Set its entry point to `index.html`. The ZIP includes the SDK integration for readiness, pause and resume, audio settings, and cloud saves. This build uses the platform's default pre-roll behavior and does not request ads during the game.
3. Add the thumbnails and listing details. Use your own publisher and developer names. Use the portal preview and [Playables Test Suite](https://developers.google.com/youtube/gaming/playables/test_suite) to check playback, then complete the age-rating questionnaire and submit for review.

### Suggested listing

- Title: Lantern Relay
- Genre: Puzzle
- Language: English
- Description: Light the lanterns in order and find your way to the gate without crossing your trail. Plan a route through six puzzles, and undo a step anytime you need to backtrack.

YouTube manages portal access, certification, and participation in its separate [revenue sharing pilot](https://developers.google.com/youtube/gaming/playables/reference/monetization).
