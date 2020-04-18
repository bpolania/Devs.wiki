### Install Python in MacOS Using pyenv

- Install pyenv
Run the following command
```
$ brew install pyenv
```

- Install latest version of Python 3
Run the following command
```
$ pyenv install 3.x.x
```

- Verify installation
Run the following command and it should return the version you installed 
```
$ pyenv version
```

- Add to configuration file (.zshrc or .bash_profile)
Add the following line to the configuration file
```
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> 
```


