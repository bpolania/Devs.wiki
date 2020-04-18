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

- Remove aliases and confirm pyenv is managing Python 3 version
```
$ exec $0
$ which python
/Users/xxxxxx/.pyenv/shims/python
$ python -V
Python 3.x.x
$ pip -V
pip xx.x.x from /Users/xxxx/.pyenv/versions/x.x.x/lib/python3.x/site-packages/pip (python 3.x)
```
