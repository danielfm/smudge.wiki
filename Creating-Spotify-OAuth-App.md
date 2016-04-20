For Spotify.el to be able to access and modify your playlists and other data, you first need to create an Oauth2 application that will be used by Spotify.el to interact with the Spotify API.

To do that, first to [Create an Application](https://developer.spotify.com/my-applications/#!/applications/create) and give your application a name and a description:

![Creating a Spotify App 1/2](https://github.com/danielfm/spotify.el/blob/master/img/spotify-app-01.png)

At this point, the client ID and the client secret is already available, so set those values to `spotify-oauth2-client-id` and `spotify-oauth2-client-secret`, respectively:

````elisp
(setq spotify-oauth2-client-secret "<spotify-app-client-secret>")
(setq spotify-oauth2-client-id "<spotify-app-client-id>")
````

Then, scroll down a little bit, type <http://localhost:8591/> as the Redirect URI for the application, and click **Add**:

![Creating a Spotify App 2/2](https://github.com/danielfm/spotify.el/blob/master/img/spotify-app-01.png)

Finally, scroll to the end of the page and hit **Save**.