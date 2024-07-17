# Step 1: Overview of the module

See the current state of this step by checking out the tag ``checkpoint-1``

The module to be documented is an example module to analyze Cable-Driven Parallel Robots. All implementations are dummy implementation to not distract from the focus of this guide.

![cdpr_analysis_class_diagram](https://github.com/user-attachments/assets/319cbb87-c5ab-4f25-ae58-15700e451c9d)

The sub-package 'model' is meant to model a Cable-Driven Parallel Robot. It can be saved and loaded into a file with .xml format. Using this mode, the forward and inverse kinematics can be calculated.

# Step 2: Installing sphinx

Logically in order to use sphinx you will have to install it. [This](https://www.sphinx-doc.org/en/master/usage/installation.html) official guide will instruct you how to proceed.

# Step 3: Writing documentation

After sphinx has been installed, create the document sources by running

    sphinx-quickstart doc

This sets up the necessary files interactively for your documentation in the subfolder ``doc/``.

Build your current state of the documentation by running

    sphinx-build doc/source doc/build

You can now open ``doc/build/index.html`` to view your documentation. 

Checkout the tag ``checkpoint-2`` to see how the project should look like at this point.

## Customizing the theme

The standard theme of the generated sphinx documentation might not be everybody's taste. This guide will utilize the ``sphinx-rtd-theme``.
First, install it by running

    pip install sphinx-rtd-theme

And edit the ``html-theme`` setting in ``doc/source/conf.py``:

    html_theme = 'sphinx_rtd_theme'

Compare with the tag ``checkpoint-3`` if problems arise.

## Writing content

Now onto actually writing some documentation. The first step shall be to write an installation guide. Create the file ``doc/source/usage.rst`` with the content

    Usage
    =====

    Installation
    ------------

    Clone this repo and install the module by running

    .. code-block:: console

        pip install .

Every created file will need to be referenced in the ``toctree`` of ``doc/source/index.rst``. Edit ``doc/source/index.rst``:

    cdpr_analysis documentation
    ===========================

    .. toctree::
       :maxdepth: 2
       :caption: Contents:

       usage

A common pitfall is the alignment of ``usage``: Make sure that the ``u`` aligns exactly under the ``:`` of ``:caption:``.

Build the documentation by running the ``sphinx-build`` command from above

    sphinx-build doc/source doc/build

The procedure to add more chapters stays the same:

1. Create a file
2. Reference this file in ``docs/source/index.rst`` by adding its filename without extension
to the ``toctree``