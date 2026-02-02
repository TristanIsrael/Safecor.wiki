Prerequisites: 
- Install the dependencies by running `$ pip install -r requirements-doc.txt` in the folder `python/lib/src/safecor`.

Procedure:
- Go to the root of the library: `$ cd python/lib`
- Install poetry: `$ poetry install`
- Make the documentation: `$ poetry run sphinx-autogen -o docs/source/api/generated docs/source/api/safecor.rst && poetry run sphinx-build -b html docs/source docs/build/html`
- Clean the documentation: `$ rm -rf docs/build docs/source/api/generated`