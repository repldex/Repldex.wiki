This is a file that lives in the config folder, it handles a lot of config to make setup easier

The keys you can have are:
```
host
port
dotenv
prefix
roles (coming soon)
```

## different keys

host: host is the host this is normally localhost or 127.0.0.1, or 0.0.0.0 on repl

port: any port you want (port 80 needs sudo), on repl all ports will work, but on local hosting you probably want 8080 so the user doesn't have to specify the port

dotenv: wether you want to load from the .env, this can be set to False on repl sonce it is done automatically, or if you set the env vars a different way you can leave this at False

prefix: the bot prefix

### coming soon
roles (coming soon): wether to use local config files (in config/) for user roles or to store them on the db, this will take some extra setup time
