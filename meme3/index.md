# Meme 3 (Beta)

a web3 inspired meme sharing platform.

## Open The App

[meme3.viktigsau.net](https://meme3.viktigsau.net/)

## How it works

a meme is available as long as there is atleast one user online that is hosting it.
if a user hosting the meme returns the meme will be avalible again.
no memes are stored on the server (if we ignore the cache), they are only stored in the clients.
when a user wants to view a meme the server asks one of the clients hosting it to send it to the server so the user can view it.
the server is more or less just a proxy. because we route all traffic through the server all users are anonymous.