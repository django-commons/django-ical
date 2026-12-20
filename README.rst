django-ical
===========

.. image:: https://img.shields.io/badge/Django%20Commons-Project-blue.svg
   :target: https://github.com/django-commons/
   :alt: Django Commons

.. image:: https://img.shields.io/github/stars/django-commons/django-ical.svg?label=Stars&style=social
   :target: https://github.com/django-commons/django-ical
   :alt: GitHub stars

.. image:: https://img.shields.io/pypi/v/django-ical.svg
   :target: https://pypi.org/project/django-ical/
   :alt: PyPI release

.. image:: https://img.shields.io/pypi/pyversions/django-ical.svg
   :target: https://pypi.org/project/django-ical/
   :alt: Supported Python versions

.. image:: https://img.shields.io/pypi/frameworkversions/django/django-ical.svg
   :target: https://pypi.org/project/django-ical/
   :alt: Supported Django versions

.. image:: https://img.shields.io/readthedocs/django-ical.svg
   :target: https://django-ical.readthedocs.io/
   :alt: Documentation

.. image:: https://github.com/django-commons/django-ical/actions/workflows/test.yml/badge.svg
   :target: https://github.com/django-commons/django-ical/actions/workflows/test.yml
   :alt: Test

django-ical is a simple library/framework for creating
`iCal <https://www.rfc-editor.org/rfc/rfc2445.txt>`_
feeds based in Django's
`syndication feed framework <https://docs.djangoproject.com/en/stable/ref/contrib/syndication/>`_.

This documentation is modeled after the documentation for the syndication feed
framework so you can think of it as a simple extension.

If you are familiar with the Django syndication feed framework you should be
able to be able to use django-ical fairly quickly. It works the same way as
the Django syndication framework but adds a few extension properties to
support iCalendar feeds.

django-ical uses the `icalendar <https://pypi.org/project/icalendar/>`_ library
under the hood to generate iCalendar feeds.

Documentation
-------------

Documentation is hosted on Read the Docs:

https://django-ical.readthedocs.io/en/latest/
