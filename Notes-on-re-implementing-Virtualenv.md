# Some thoughts

Creating a bare virtual environment:

```python
ret = subprocess.run([target_python, '-m', 'venv', '--without_pip', target_location])
if ret.returncode != 0:
    # No venv in the target (probably Python 2)
    make_oldstyle_virtualenv(target_python, target_location)
```

Next step - installing pip into that environment. Target location for pip is:

```python
script = """\
import sys
import sysconfig
# Need to write raw bytes encoded in UTF-8 to ensure a known encoding
sys.stdout.buffer.write(sysconfig.get_path('platlib').encode('utf-8'))
"""

# Binaries are in a platform-specific location
if sys.platform.startswith('win'):
    bin_dir = 'Scripts'
else:
    bin_dir = 'bin'

# Do we have to consider any case where the resulting interpreter
# is *not* in {Scripts,bin}/python?
# Jython? IronPython? Assume not.
# We don't need a '.exe' suffix even on Windows, as subprocess.run adds it
venv_python = os.path.join(target_location, bin_dir, 'python')

# OK, query the venv python for platlib
ret = subprocess.call([str(venv_python), '-c', script],
                      stdout=subprocess.PIPE,
                      encoding="utf-8")
venv_platlib = ret.stdout.strip()
```

Unpack the pip wheel to this location, and from then on we can run `venv_python -m pip`...