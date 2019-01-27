[[https://raw.githubusercontent.com/aiidalab/aiidalab-home/develop/aiidalab_logo_v4.svg | aiidalab logo]]

In essence, AiiDA lab is a [Jupyter](https://jupyter.org/) interface to [AiiDA](http://www.aiida.net/). The latter by itself is quite a powerful scientific tool that allows to run high-throughput calculations, automates interaction with supercomputers and automatically and tracks the data provenance. However, it still lacks some of the key features that would (a) allow it to be used by someone doesn't know unix, bash and/or python, (b) provide an infrastructure to transfer scientific insights & expertise in an easy way, (c) allows to create user-friendly applications using Python solely (programming language that is quite widely adopted in the scientific community).

AiiDA lab is created exactly to solve those issues. Thanks to the [App Mode](https://github.com/oschuett/appmode) extension enabled by default user sees only the output produced by the app written fully in python

[[/appmode.png | app mode]]

A computational scientist who knows python can embed his or her scientific knowledge in such an app and make it available in the [aiidalab registry](https://github.com/aiidalab/aiidalab-registry). Once the app is registered there -- it will automatically appear in the App Store and can be downloaded by anyone who is using the AiiDA lab

[[/appstore.png | App Store]]

Once installed the app will appear on the home page of the AiiDA lab where user can access it. Every application has a default set of information that will be automatically displayed by the AiiDA lab:
- name of the application
- whether updates are available
- up/down arrows to move it up or down in the list
- Manage button that will redirect a user to the App ''home'' page
- Git URL button that will redirect a user to the App git repository

[[/homepage.png | Home page ]]