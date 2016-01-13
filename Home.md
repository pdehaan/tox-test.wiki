Here's some other random nonsense...

If you want to install Node.js and npm into your Docker env, you can use the following:
```sh
$ apt-get -y install nodejs-legacy npm
```

Currently it installs a ridiculously old Node v0.10.29 and npm 1.4.21. Your mileage may vary.

**NOTE:** [You're probably better off installing nvm into Ubuntu](https://github.com/pdehaan/tox-test/wiki#installing-nvm-in-dockerubuntu)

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

Running `$ npm install` will install the local ESLint dependency which can be executed using `$ npm run lint` (both of which should be called when running `$ tox -e eslint`).

Here's the output from trying to run ESLint against the following test.js file in the tox-test project:
```js
var foo= ''
  var bar =   "s";
```

```sh
$ tox -e eslint
GLOB sdist-make: /home/tox-test/setup.py
eslint inst-nodeps: /home/tox-test/.tox/dist/sample-1.0.0.zip
eslint installed: sample==1.0.0,wheel==0.24.0
eslint runtests: PYTHONHASHSEED='3187021664'
eslint runtests: commands[0] | npm config set spin false
eslint runtests: commands[1] | npm install
eslint runtests: commands[2] | npm run lint

> tox-test@0.0.0 lint /home/tox-test
> eslint .


/home/tox-test/test.js
  1:5  error  "foo" is defined but never used  no-unused-vars
  2:7  error  "bar" is defined but never used  no-unused-vars

✖ 2 problems (2 errors, 0 warnings)


npm ERR! tox-test@0.0.0 lint: `eslint .`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the tox-test@0.0.0 lint script.
npm ERR! This is most likely a problem with the tox-test package,
npm ERR! not with npm itself.
npm ERR! Tell the author that this fails on your system:
npm ERR!     eslint .
npm ERR! You can get their info via:
npm ERR!     npm owner ls tox-test
npm ERR! There is likely additional logging output above.
npm ERR! System Linux 4.0.9-boot2docker
npm ERR! command "/usr/bin/nodejs" "/usr/bin/npm" "run" "lint"
npm ERR! cwd /home/tox-test
npm ERR! node -v v0.10.29
npm ERR! npm -v 1.4.21
npm ERR! code ELIFECYCLE
npm WARN This failure might be due to the use of legacy binary "node"
npm WARN For further explanations, please read
/usr/share/doc/nodejs/README.Debian

npm ERR!
npm ERR! Additional logging details can be found in:
npm ERR!     /home/tox-test/npm-debug.log
npm ERR! not ok code 0
ERROR: InvocationError: '/usr/bin/npm run lint'
__________________________________________________________ summary ___________________________________________________________
ERROR:   eslint: commands failed


$ echo $?
1
```


## Installing nvm in Docker/Ubuntu

Turns out, installing [nvm](https://github.com/creationix/nvm) is really simple (if you don't mind installing cURL and piping random web scripts to bash).

```sh
$ apt-get install -y curl
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.1/install.sh | bash
```

If all goes well, you should see the following message in your Terminal:
> => Close and reopen your terminal to start using nvm

Naturally, we don't want to do that, as closing our Terminal will reset our workspace. So you can simply re-source the ~/.bashrc file and you're good to go.

```sh
$ source ~/.bashrc
$ nvm i 4
# Now using node v4.2.4 (npm v2.14.12)
$ node --version # v4.2.4
$ npm --version # 2.14.12
```

If you re-run `$ tox -e eslint`, you should now see that your script is using the nvm managed version of Node 4 and npm@2.
