## packages used 

* sphinx 

---

## Steps to create documentation

* **Step 1:** Create a folder to store the documentation (example : ```docs_sphinx```).
* **Step 2:** Install ```sphinx``` package

```
pip install sphinx
```
* **Step 3:** Install the documentation. 
Usually this is done using ```sphinx-quickstart```, which gives an interactive guide to create the documentation.
**Recommendation** is to run it for the basic structure and then to change it according to [brian2](https://github.com/brian-team/brian2/tree/4a0f1ae19b7d09cbaf21bceb15019a7f476fc49a/docs_sphinx) and [brians2genn](https://github.com/brian-team/brian2genn/tree/3fd13ce9e05a8642b7047775352c761ed8836871/docs_sphinx).

---

## Description of the contents of the folder

The minimum files/folder structure inside ```docs_sphinx``` is 

* conf.py
* index.rst

**index.rst** contains the table of content structure for the documentation. 

**conf.py** contains the configurations for creating the documentation. 
We will now discuss some custom changes done in conf.py for our documentation.



---

## Sphinx extension module for brian2cuda

An additional module to handle documentation extension usage. 
This module contains function to generate examples, references etc.






