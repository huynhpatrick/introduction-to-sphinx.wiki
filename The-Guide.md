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

Refer to the tag ``checkpoint-4`` if problems arise.

The procedure to add more chapters stays the same:

1. Create a file
2. Reference this file in ``doc/source/index.rst`` by adding its filename without extension
to the ``toctree``

## Documenting the API

With Sphinx you are able to automatically generate the API documentation from docstrings. But they have to be written in the proper format in order to be parsed properly. A good reference for docstrings can be found [here](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html) which illustrates the format

    """[Summary]

    :param [ParamName]: [ParamDescription], defaults to [DefaultParamVal]
    :type [ParamName]: [ParamType](, optional)
    ...
    :raises [ErrorType]: [ErrorDescription]
    ...
    :return: [ReturnDescription]
    :rtype: [ReturnType]
    """

Feel free to write your own documentation for the example module. Otherwise checkout the tag ``checkpoint-5``.

Make sure that you install the python module before building the documentation when you have updated a docstring.

The Extension ``sphinx.ext.autosummary`` is able to automatically create the api documentation. Add ``sphinx.ext.autosummary`` by editing ``doc/source/conf.py``

    extensions = [
        'sphinx.ext.autosummary'
    ]

Now create ``doc/source/api.rst`` with the content

    API
    ===

    .. autosummary::
        :toctree: generated
        :recursive:

        cdpr_analysis

You might need to run the ``sphinx-build`` command twice to make warnings disappear.
Don't forget to reference ``doc/source/api.rst`` in the ``toctree`` of ``doc/source/index.rst`` by appending ``api`` as described in the previous section.

Refer to the tag ``checkpoint-6`` if problems arise.

The default behavior of ``sphinx.ext.autosummary`` does not include the fields and methods of a class into the API documentation. But it is possible to add this through templates.
Add a file ``doc/source/_templates/class.rst`` with the content

    {{ fullname | escape | underline}}

    .. currentmodule:: {{ module }}

    .. autoclass:: {{ objname }}
        :members:
        :show-inheritance:  
        :inherited-members: 

        {% block methods %}
        .. automethod:: __init__

        {% if methods %}
        .. rubric:: {{ _('Methods') }}

        .. autosummary::
        {% for item in methods %}
            ~{{ name }}.{{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

        {% block attributes %}
        {% if attributes %}
        .. rubric:: {{ _('Attributes') }}

        .. autosummary::
        {% for item in attributes %}
            ~{{ name }}.{{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

and a file ``doc/source/_templates/modules.rst`` with the content

    {{ fullname | escape | underline}}

    .. automodule:: {{ fullname }}
        
        {% block attributes %}
        {% if attributes %}
        .. rubric:: Module Attributes

        .. autosummary::
            :toctree:
        {% for item in attributes %}
            {{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

        {% block functions %}
        {% if functions %}
        .. rubric:: {{ _('Functions') }}

        .. autosummary::
            :toctree:
        {% for item in functions %}
            {{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

        {% block classes %}
        {% if classes %}
        .. rubric:: {{ _('Classes') }}

        .. autosummary::
            :toctree: 
            :template: class.rst 
        {% for item in classes %}
            {{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

        {% block exceptions %}
        {% if exceptions %}
        .. rubric:: {{ _('Exceptions') }}

        .. autosummary::
            :toctree: 
        {% for item in exceptions %}
            {{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

        {% block modules %}
        {% if modules %}
        .. rubric:: Modules

    .. autosummary::
        :toctree:
        :template: module.rst 
        :recursive:
        {% for item in modules %}
        {{ item }}
        {%- endfor %}
        {% endif %}
        {% endblock %}

To apply these templates, you will need to edit ``doc/source/api.rst``:

    API
    ===

    .. autosummary::
        :toctree: generated
        :template: module.rst
        :recursive:

        cdpr_analysis

To see the current state of the project, checkout tag ``checkpoint-7``.

# Step 4: What's next?

Now we have written an installation guide and the API documentation. This guide should have covered the introduction into writing documentation for a python module using sphinx. The next steps would be to deploy generated html documentation somewhere and add usage examples.

You can view the created documentation of this project [here](https://huynhpatrick.github.io/introduction-to-sphinx/)
