micropg_lite is available on GitHub and [PyPi.org](https://pypi.org/project/micropg-lite/).

Every new version must be published on pypi.org. This can only be done by contributors who have access to PyPi.org.

# Instructions for publishing
## 1. Download a copy of the current repository
The publication on PyPi.org must be done locally using a script. This requires some adjustments to the files, which will not be published in the GitHub repository.

## 2. Customise the README.md file
The README.md file is used for the project description on PyPi.org. However, this must be slightly adapted, as further links to GitHub are necessary and some characters must be replaced, as PyPi cannot display them properly.

### All necessary changes to the README.md file
#### Section: Installation
````
1. Download the `micropg_lite.py` file from this repository to your local computer.
````
Replace with:
````
1. Download the `micropg_lite.py` file from [github.com](https://github.com/TimonW-Dev/micropg_lite) or [pypi.org](https://pypi.org/project/micropg-lite/#files) to your local computer.
````

---

````
**Hint** for the Thonny IDE:
    
    Open in the top bar the "View" menu and make sure that the entry "Files" has a "✓", if not then click on "Files". Now you can directly download and upload files from your computer to the microcontroller. You also can create folders on the microcontroller.
````
Replace with:
````
    **Hint** for the Thonny IDE:
    
    Open in the top bar the "View" menu and make sure that the entry "Files" has a "+", if not then click on "Files". Now you can directly download and upload files from your computer to the microcontroller. You also can create folders on the microcontroller.
````
***

#### Section: microcontroller file tree
````
├─ example.py
└─ lib/
    └─ micropg_lite.py
````
Replace with:
````
|- example.py
|- lib/
    |- micropg_lite.py
````
***

#### Section: examples/ folder
````
### examples/ folder
````
Replace with:
````
### examples/ folder on [github.com](https://github.com/TimonW-Dev/micropg_lite/tree/main/examples)
````

## 3. Create the setup.py file
Now a file must be created with the name ‘setup.py’ with the following content.

**IMPORTANT**: The version must be changed each time.


````Python
from setuptools import setup, find_packages

with open("README.md", "r", encoding="utf-8") as fh:
    long_description = fh.read()

setup(
    name="micropg_lite", 
    version="X.X.X", # To Do: Replace this string with the current version
    author="TimonW-Dev",
    author_email="timon.github@outlook.com",
    description=(
        "A lightweight PostgreSQL database driver for MicroPython, designed for microcontrollers (e.g., ESP8266) with limited RAM."
    ),
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/TimonW-Dev/micropg_lite",
    packages=find_packages(where="."),
    py_modules=["micropg_lite"],
    package_dir={"": "."},
    classifiers=[
        "Programming Language :: Python :: Implementation :: MicroPython",
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: Other OS",
        "Topic :: Software Development :: Embedded Systems",
        "Topic :: Database",
    ],
    python_requires=">=3.4",
    keywords="micropython postgresql esp8266 database",
    project_urls={
        "Bug Tracker": "https://github.com/TimonW-Dev/micropg_lite/issues",
        "Documentation": "https://github.com/TimonW-Dev/micropg_lite/wiki",
        "Source Code": "https://github.com/TimonW-Dev/micropg_lite",
    },
)
````

## 4. Publish the package
The package can now be packaged and published with the following commands.

````powershell
cd [local repo path]

# Install packaging tools
pip install setuptools wheel twine

# Create package
python setup.py sdist bdist_wheel

# Upload to pypi.org
twine upload dist/*
````
Then enter an API token from the website and press enter. Now everything will be uploaded and published.

## 5. Finalisation
Finally, you have to check on PyPi.org whether everything worked and whether the display is good. If everything is ok, the local copy of the repository can be deleted.