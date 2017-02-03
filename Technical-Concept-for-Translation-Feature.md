This document goes along with [#1](https://github.com/haxpor/fkit/issues/1)

It goes like this

* User send in url via WeChat bot
* Fkit accepts and knows the intention of user to translate the url.
* Fkit makes a request to grab content from url, then save it into file <sub>owned by URL Content Grabber</sub>
* Fkit finds a list of all `textNode` from HTML file, then makes multiple requests to Baidu using [Baidut](https://github.com/haxpor/baidut) to translate all nodes, swap in translated values back to those nodes, then write a 24-hours-til-expire HTML on server. <sub>owned by in-place translation</sub>
* Fkit sends back URL to generated HTML file on server to user on WeChat.
* Auto-delete NodeJS script is executed by `crontab` to check periodically to delete expired HTML file.

Sending URL on WeChat will take user to a modal window within the chat session which is fine. We have no need to do anything on that.