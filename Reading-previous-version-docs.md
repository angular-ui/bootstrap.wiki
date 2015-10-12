First, clone the repository:

```
$ git clone https://github.com/angular-ui/bootstrap
$ cd bootstrap
```

After we clone the repository, we need to go to the commit where we made a release, so if you want to read the doc for `0.13.1` you can do:

```
$ git checkout tags/0.13.1
```

Then we install the dependencies and a server to run it (if we don't have any):

```
$ npm install
$ npm install -g grunt-cli
$ npm install -g http-server
```

The minimum steps to generate a doc are:

```
$ grunt html2js && grunt after-test && http-server
```

You have to run that in the project root (because the server needs to be run there).

After that, you can navigate to `http://localhost:8080/dist`.

If you stop the server and you want to see the docs again, you just need to run `http-server`. The other two commands are used to build new docs.