The [main Jellyfin documentation](https://jellyfin.org/docs/general/clients/jellyfin-vue) is the starting point for deploying your own instance of Jellyfin Vue.

<hr />

> [!CAUTION]
> **There's a reason why this section is hidden by default**. These are documentation for common questions that I
([ferferga](https://github.com/ferferga) - lead developer of Vue)
think it's important to have somewhere, but **it's in no way endorsed or supported by me or anyone at the Jellyfin team**.

<details>
<summary><strong>More deployment options</strong></summary>

<!-- GitHub doesn't support nesting alerts for some reason: https://github.com/orgs/community/discussions/16925#discussioncomment-10195289 -->
<!-- Using emojis and admonitions (https://www.markdownguide.org/hacks/#admonitions) work though-->

## Replacing Jellyfin Web

> :heavy_exclamation_mark: **Caution:** 
>
>Be aware that some clients, like Android (not TV) and Jellyfin Media Player expects that your Jellyfin server
has Jellyfin Web served alongside its API, so they will stop working if you go ahead.

Read first the ["using your own webserver"](https://jellyfin.org/docs/general/clients/jellyfin-vue#using-your-own-webserver) section of the main documentation. In this case, Jellyfin Server
is the webserver and we must point Jellyfin Vue's assets to it. 

However, we can approach this in two different ways:

* Change the directory from where Jellyfin Server hosts the webclient to your own.
  * This approach has the advantage that keeps the rest of your setup intact,making it easy to recover it in case it's needed
  * See [here](https://jellyfin.org/docs/general/administration/configuration#web-directory) to find how its location is determined
  and how to change it

* Replace Jellyfin Web entirely
  1) Go to Server Dashboard > Paths in Jellyfin Web to find the route.
  2) Stop Jellyfin Server.
  3) _**In Debian/Ubuntu**: Uninstall the package with `sudo apt remove jellyfin-web`_
  4) Use the path obtained in the first step as the target of your volume in `docker-compose.yml`

If you ever want to get Jellyfin Web back, revert those changes by putting Jellyfin Web's assets instead of Jellyfin Vue's.
You can get them from our distributed version or build your own from source.

> :information_source: **Info:** 
>
> Even if you follow this procedure correctly, Jellyfin Web might still load, since stale cache might persist in your browser.
Clear your browser's cache or try in private browsing to make sure that you did everything correctly.

> :bulb: **Tip:**
>
> Given not all administrator options are available in Jellyfin Vue, you might need to use Jellyfin Web
at some point to change some settings.
>
> Jellyfin Web has [its own hosted instance](https://jellyfin-web.pages.dev)
([in the same way as Jellyfin Vue](https://jf-vue.pages.dev)) pointing to the
latest commit from its default branch that you can access at any time if you ever need it
again.

</details>
