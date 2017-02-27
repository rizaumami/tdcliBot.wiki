Manage User/Chat [RSS](https://en.wikipedia.org/wiki/RSS) subscriptions.  
If you are in a chat group, the RSS subscriptions will be of that chat.  
If you are in an one-to-one talk with the bot, the RSS subscriptions will be yours.

Command | Description
--------|-----------------
`!rss` | Get your rss (or chat rss) subscriptions.
`!rss subscribe [url]` | Subscribe to that url.
`!rss sub [url]` | Subscribe to that url.
`!rss unsubscribe [id]` | Unsubscribe of that id.
`!rss uns [id]` | Unsubscribe of that id.
`!rss del [id]` | Unsubscribe of that id.
`!rss sync` | Download now the updates and send it. Only sudo users can use this option.

**Example**:

* Subscribe to https://www.cronweekly.com RSS feeds.

  ```sh
  !rss sub https://www.cronweekly.com/feed/
  ```

* Unsubscribe from https://www.reddit.com/r/linux

  ```sh
  !rss del https://www.reddit.com/r/linux/.rss
  ```
* Unsubscribe RSS subscription number 2.

  ```sh
  !rss del 2
  ```

* List RSS subscription.

  ```sh
  !rss
  ```

* Sync RSS subscription.

  ```sh
  !rss sync
  ```