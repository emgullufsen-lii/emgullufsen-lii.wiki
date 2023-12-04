Install Pyenv, Install Interp., Use...

* Install pyenv: `curl https://pyenv.run | bash`
* Add the following to your `~/.bash_profile` (create file if necessary)
```
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```
* Evaluate the new `~/.bash_profile`: `source ~/.bash_profile`
* Check you can execute `pyenv`: `which pyenv` (should output path to pyenv binary)
* Run `eval "$(pyenv virtualenv-init -)"`
* Use pyenv to install desired interpreter: `pyenv install 3.10` (this will take a few minutes, you may get two warnings about bz2 library and sqlite3 library, ignore these). `env PYTHON_CONFIGURE_OPTS="--enable-loadable-sqlite-extensions --enable-shared" pyenv install <python-version>`
* Create a _pyenv virtualenv_: `pyenv virtualenv 3.10 pyenv_virtualenv_0` (last arg is just a name, can be anything)
* Activate pyenv virtualenv: `pyenv activate pyenv_virtualenv_0`
* Test you are using the new interpreter: `python --version` (should output `3.10.x`, where x is probably 12)
* Go to the repo you are working on (`lii-webapp-generators` or other).
* Create a _venv_ virtualenvironment: `python -m venv venv2` (last arg is just a name, can be anything, but probably `venv` is already in use, so we use `venv2)
* Deactivate the _pyenv_ virtualenv: `pyenv deactivate pyenv_virtualenv_0`
* Activate the _venv virtualenvironment_: `source venv2/bin/activate`
* Make sure you are using the correct interpreter: `python --version`

