The security model of Sandstorm is pretty different from the web in general. Browser developers target the latter, and try to strike the right balance between usability and security, but this is often suboptimal for sandstorm. Here are some examples.

## Iframe related
1. Iframe cannot request site-based permissions (e.g. camera, microphone, notifications).
1. Iframe cannot be whitelisted for security exceptions. 
## Mobile specific
1. [No non-persistent notifications](https://stackoverflow.com/questions/31512504/html5-notification-not-working-in-mobile-chrome)
## Brainstorming
1. Broader support of webkeys in urls (maybe similar to text fragment links?)