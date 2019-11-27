## What Localhost Blocking does?
In certain cases, when a remotely deployed Wilma application is in use, and the original target of the request message is _localhost_ - as Wilma hosted on another machine from where the request is coming - Wilma is unable to determine the real target host. In this case forwarding to _localhost_ would not have meaning, and it is unknown where the request should be forwarded exactly. To avoid such a bad environment setup, it is possible to ask Wilma not to handle requests coming from _localhost_.
  
In case the localhost blocking functionality is enabled, it stops proxied requests directed to _127.0.0.1_ or _localhost_. If it is disabled, no such restriction applied.

#### Configuring at startup
In the config file of Wilma find the **block.localhost.usage** key and write either _off_ (disabled - don't block) or _on_ (enabled - block localhost) as the key.

This key is an optional one. If it does not exist, Wilma will act as if this feature would be disabled (i.e. don't block localhost usage).

#### Set it via UI
On the main Wilma page it can be toggled by the following button.
![set localhost via UI](http://epam.github.io/Wilma/wikiimages/localhost_blocking.png)

#### Set via URLs
  Call `http://wilmahost:wilmaport/config/admin/localhost/on` for enabling localhost blocking

  Call `http://wilmahost:wilmaport/config/admin/localhost/off` for disabling localhost blocking

  Call `http://wilmahost:wilmaport/config/public/localhost/status` for checking the status of localhost blocking. A JSON answer will be given ( `{"localhostMode":false}` if disabled, `{"localhostMode":true}` otherwise).