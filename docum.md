# Documentation system
We need an automatic documentation system. Python has included such a system, thus it is clear the way to do it. In `Fortran` there is no standard. A very superficial search shows two alternatives:

1. Sphinx
2. Doxygen

## Documentation with Sphinx

[Sphinx](http://sphinx.pocoo.org/) is a system used mainly for `Python`, but may be extended to other languages.

### Pros
- Using **sphinx** we would have (out of the box) a look very similar to the `numpy` and `scipy`.
- There exist extensions for Fortran, [sphinx-fortran](https://github.com/VACUMM/sphinx-fortran.git). [Documentation in readthedocs](https://sphinx-fortran.readthedocs.io/en/latest/).
- It has autodoc features.
- There is a relatively simple example in tutorial form [Example-Fortran](https://github.com/ostueker/Example_Fortran).
- It can be customized, and has great support for code snippets (via pygments)
- Documentations may be written in restructuredText
- Takes equations (in latex)

### Cons
- Fortran extensions are quite new and seems to be still much of a work in progress. 
  - I did not find how to select which routines/members to be documented.
  - Private routines can not be skipped.
  - Has some problems with some features (for instance, interface)

## Documentation with Doxygen
[Doxygen](www.doxygen.nl) is a mature documentation system, that works with several languages, including Fortran.

### Pros
- It is mature, and cross-platform
- Has support for programming languages, and documentation languages
- Output in several formats (html, latex, xml, ebook, man, rtf, ...)
- Takes equations (in latex)
- Documentation may be written in markdown
- Can link docs with the source code, and make graphics of dependencies

### Cons
- It could be argued that the output not always is vissually appealing
- I don't know (yet) how to customize the output

## Alternatives

I did not find other methods at this time that could be used. One possible alternative could be a mixed system, with two steps:
1. Generate XML from code with Doxygen
2. Process the XML files with other tool

In this general spirit are:
- [Breathe](https://github.com/michaeljones/breathe) is an extension to **reStructuredText** and **Sphinx** to read XML files and generate sphinx documentation
-  [Moxygen](https://sourcey.com/articles/generating-beautiful-cpp-markdown-documentation-with-moxygen) post-processing of XML files to generate html
