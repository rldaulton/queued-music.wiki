For the app's core functionality — a votable music queue — we use the Spotify SDK to grab and play music. You will need a premium account to _actually play_ music through the app (per Spotify terms), and there are a few places you'll need to include your Spotify Developer info.

### Spotify SDK
1. After you create a [Spotify Developer account](https://developer.spotify.com/), take a look at [the SDK](https://developer.spotify.com/documentation/ios-sdk/). 
2. Find your developer keys and credentials by creating a new Spotify app [from your dashboard](https://developer.spotify.com/dashboard/).
3. Using your client credentials, fill in your Spotify information for the following files:
  * [spotifyAuthorization](https://github.com/rldaulton/queued-music/blob/b6e8e9838608db39ae7df49f0388d94a979f86cd/Microservices/spotifyAuthorization/index.js#L43) cloud function
  * iPhone app, in [`SpotifyManager.swift`](https://github.com/rldaulton/queued-music/blob/b6e8e9838608db39ae7df49f0388d94a979f86cd/QueuedMusic/QueuedMusic/Manager/SpotifyManager.swift#L18)
  * iPad Admin app, in [`SpotifyManager.swift`](https://github.com/rldaulton/queued-music/blob/b6e8e9838608db39ae7df49f0388d94a979f86cd/QueuedMusic-iPadAdmin/QueuedMusic-iPadAdmin/Manager/SpotifyManager.swift#L18)

### Creating a Token Swap Service

This app was built using the `0.25.0` Spotify SDK. I've found their docs and SDK to be poorly documented, and often unreliable. This may have changed since this code was written, but nonetheless, a token exchange service is required to run the Spotify Authorization for the app. 

Spotify provides a rather poor tutorial you can check out [here](https://developer.spotify.com/technologies/spotify-ios-sdk/tutorial/). However, I found it more useful watching a helpful videos like the one by [Noobs2Ninjas](https://www.youtube.com/watch?v=YHV0WXZErrM) or [Jared Davidson](https://www.youtube.com/watch?v=dqad3XuMwHI). There is even an older video by [Brian Advent](https://www.youtube.com/watch?v=GeO00YdJ3cE) that talks about setting up the token exchange service. 

There is a [README](https://github.com/rldaulton/queued-music/tree/master/Token-Swap-Service) for the token swap services that should also help you get it up and running. Personally, I used [Heroku](https://dashboard.heroku.com/) to get mine up and running. 