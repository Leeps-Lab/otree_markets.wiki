# Installing oTree Markets

oTree markets is developed and tested for the older, Django-based version of oTree. That is, not oTree lite. Any oTree with a version number of 3.x should work, version numbers of 5.x or greater will not work. The instructions below show how to install an appropriate version of oTree.

oTree Markets is tested with Python 3.8. It may work with other versions as well but that's the one I use. Before starting installation, ensure you have a recent version of Python 3 installed. You can check with `python3 --version`.

1. (Optional) Create and activate a python virtual environment to manage oTree's python dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
```

Virtual environments allow you to isolate your project's dependencies from your main python installation. Read more about virtual environments [here](https://docs.python.org/3/library/venv.html)

2. Use pip to install otree and otree-redwood:

```bash
pip install 'otree<5' otree-redwood
```

3. Start a new oTree project:

```bash
otree startproject oTree
cd oTree
```

4. Save current versions of all dependencies in a requirements file so they can be quickly installed later:

```bash
pip freeze > requirements_base.txt
```

You can reinstall these dependencies later with

```bash
pip install -r requirements_base.txt
```

5. Clone this repo into your project folder:

```bash
git clone https://github.com/Leeps-Lab/otree_markets.git
```

6. Add an entry `EXTENSION_APPS` in `settings.py`:

```python
...
EXTENSION_APPS = ['otree_redwood', 'otree_markets']
...
```

That's it! Once you've created an oTree project and installed oTree markets, you can begin writing your market experiment. For an introduction to that, visit the [Getting Started](./getting-started) page.