# Python Packages

## Checks
- Make sure they are already present in the [Git Repo](https://github.com/msys2/mingw-packages/).
- Check whether there is a `_pyname` or `_realname` in `PKGBUILD`, which corresponds to PyPI package name. For example, [mingw-w64-python-jinja](https://packages.msys2.org/base/mingw-w64-python-jinja) is [`Jinja2`](https://pypi.org/project/Jinja2/), and it has a [`_pyname`](https://github.com/msys2/MINGW-packages/blob/bfc5f470229dec7a3e6a1c66fdace10f5e5ac786/mingw-w64-python-jinja/PKGBUILD#L3).

## Adding?

1. Create a JSON file, like below
```json
{
    "type": "pypi",
    "repo": "MINGW",
    "project": "<PyPI project name>",
    "name": "mingw-w64-<package name>",
    "vendored": false
}
```
Here are the list of supported keys and explanation of what it is
- `type` - should be PyPI for looking into PyPI api for latest version
- `repo` - should be `MINGW` for https://github.com/msys2/MINGW-packages. No other values are allowed currently.
- `project` - The project name in PyPI for example [`Jinja2`](https://pypi.org/project/Jinja2/), case sensitive
- `name` - Base name of the package, something like `mingw-w64-python-jinja`, usually this will be folder name where the `PKGBUILD` lies.
- `vendored` - `true` or `false` - Is there are any extra dependency that should be added to the `PKGBUILD`? For example, something that comes with an extras parameter with pip. In that case set it to `true` else it is `false`.
- `vendored_deps` - If `vendored` is true one then it is read. This must be a list of dependencies that must added other than found in PyPI. For example, [`python-build`](https://github.com/naveen521kk/msys2-updator/blob/main/packages/mingw-w64-python-build.json) has `virtualenv` in this place.
You may need to edit the JSON file as per the details above.
2. Name the json file as `<base-name>.json`.
3. Make a fork of this Repository and add the JSON file you created to [packages folder](https://github.com/naveen521kk/msys2-updator/tree/main/packages).
4. Make a PR and hope it will be merged.