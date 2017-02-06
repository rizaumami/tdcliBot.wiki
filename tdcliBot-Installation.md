- Latest `telegram-cli` only available as a pre-build binary that compiled against 64 bit architecture. Make sure your system is 64 bit to deploy `tdcliBot`.
- The latest [Telegram-cli need a recent gcc](https://valtman.name/telegram-cli/faq) (>= v4.9), so you must have it installed on your system.  
If you're on Ubuntu, see [this page](http://askubuntu.com/questions/466651/how-do-i-use-the-latest-gcc-on-ubuntu). It's roughly like this:

    ```bash
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.9
    ```

- `tdcliBot` uses bot API for some tasks. Ask for a token to [@BotFather](https://t.me/BotFather). See [this page](https://github.com/rizaumami/tdcliBot/wiki/Get-a-bot-API).

[![tdcliBot installation cast](https://asciinema.org/a/102085.png)](https://asciinema.org/a/102085)

- Clone `tdcliBot` repo and then install its requirements.

    ```bash
    git clone https://github.com/rizaumami/tdcliBot
    cd tdcliBot
    ./tdcliBot install
    ```
    If you're on a non Debian based systems, the installation process will paused to inform you about dependencies that you may need to manually install. Write down the packages name, and then press `ENTER` key to continue.

- tdcliBot installation is finished at this stage. If on previous step you've informed to install dependency packages, do it now.  

- tdcliBot uses `redis` as a one of its data storage. Start `redis-server` before start `tdcliBot`, either by issuing:

    ```bash
    sudo service redis-server start
    ```
    
    Or if you're on a systemd system:
    
    ```bash
    sudo systemctl start redis-server
    ```
    
- Start `tdcliBot`.

    ```bash
    ./tdcliBot start
    ```

- You'll be asked for an api bot token. Just paste it here.

- Login to your account. Input phone number and then Telegram code when asked, and password if you use 2 factor authentication.

- `tdcliBot` is ready to use.