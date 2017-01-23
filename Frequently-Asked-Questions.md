1. [Can't Connect With Redis install/configure it!](#cant-connect-with-redis-installconfigure-it)
1. [I have read the wiki, but ... I still confused ...](#i-have-read-the-wiki-but--i-still-confused-)

***

#### Can't Connect With Redis install/configure it!

`tdcliBot` uses [redis](http://redis.io/) as a simple database.  

`Can't Connect With Redis install/configure it!` means that the bot unable to connect to redis server.  
Make sure you've installed it, if you didn't, just do: `sudo apt install redis-server`.  
If `redis-server` is already installed, then the problem caused by its service is not started yet. Start the redis server by doing `sudo service redis-server start`, or if on systemd, `sudo systemctl start redis-server`.

***

#### Where is merbot discussion group?

I prefer you to raise a github issue if you've encountered a problem with `tdcliBot`.  
But, if that's not your 'thing', then please head to [`tdcliBot` Discussion Group](https://t.me/joinchat/AAAAAD9poeUnAKaTGkhVLA) to ask your question there.