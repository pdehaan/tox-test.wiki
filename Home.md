Here's some other random nonsense...

If you want to install Node.js and npm into your Docker env, you can use the following:
```sh
$ apt-get -y install nodejs-legacy npm
```

Currently it installs a ridiculously old Node v0.10.29 and npm 1.4.21. Your mileage may vary. Probably better to try and figure out how to easily install [nvm] into Ubuntu.

Once you have Node and npm installed, you can tweak your tox.ini file to also call npm tasks/scripts.
Here's a sample tox.ini file:

```ini
[tox]
envlist = py35

[testenv]

[testenv:flake8]
deps =
    flake8
commands =
    flake8 .

[testenv:eslint]
whitelist_externals =
    npm
commands =
    npm config set spin false
    npm install
    npm run lint

[flake8]
ignore = E121
max-line-length = 160
```

You can then call the `eslint` Tox env using the following `$ tox -e eslint`.

Here's my basic .eslintrc file:
```yaml
extends: eslint:recommended
```

And my sample package.json file:
```json
{
  "name": "tox-test",
  "version": "0.0.0",
  "description": "Testing tox and flake8.",
  "scripts": {
    "lint": "eslint .",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": "pdehaan/tox-test",
  "author": "Peter deHaan",
  "license": "WTFPL",
  "bugs": "https://github.com/pdehaan/tox-test/issues",
  "devDependencies": {
    "eslint": "^1.10.3"
  }
}
```

Running `$ npm install` will install the local ESLint dependency which can be executed using `$ npm run lint` (both of which should be called when running `$ tox -e eslint).
