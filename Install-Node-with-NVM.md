### Install Node with NVM

For this instructions I am using 12.16.2 that was the TLS on April 2020, make sure use the latest TLS, you can find it at https://nodejs.org/en/

- Install NVM from their Github (https://github.com/nvm-sh/nvm)

- Install Node
Run the following command 
```
nvm install 12.16.2  
```

- Setup the installed version as the default
```
$ nvm use 12.16.2 
$ nvm alias default 12.16.2
```

- Check the node version
```
$ node -v
```

- Optionally, `npm` can be upgraded
```
$ npm install -g npm
```