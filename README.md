# Content Factory OAuth redirect

Static page used as the OAuth redirect URI for Instagram and TikTok. Both
platforms require an https redirect, while Content Factory runs on
`http://localhost`. The page forwards `code`, `state` and error parameters to
`http://localhost:<port>/api/oauth/callback`; the port is taken from the end
of the state. It contains no secrets.
