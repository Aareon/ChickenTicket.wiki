# Installing from source

### Windows
* First and foremost, you must clone the repository

`
git clone https://github.com/Aareon/chickenticket
`
* Next run the setup.py script to build `Allium` (hashing algorithm used)

```
cd chickenticket
py -m setup.py build
```
* Locate the `build` folder that can be found in the same directory the command was issued from, and copy the resulting `lib.win-*/allium.cp*.pyd` file and paste it into the `src/allium` folder.
* Install all other project requirements
`py -m pip install -r requirements.txt`