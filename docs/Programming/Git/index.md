For more in depth information click [here](https://git-scm.com/book/en/v2).

## First-Time Setup
First thing you should do after installing git is set your username and email.
These are stored in a `gitconfig` file. There are multiple levels of configs, `--global` being for the entire system and `--local` only for that repository.
```shell
git config --global user.name "John Doe"
git config --global user.email "john@example.com"
```
To check your settings you can use 
```shell 
git config --list
```

To get help for any command you can use 
```shell 
git <command> --help or git help <command>
```

## Basics