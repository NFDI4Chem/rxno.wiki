# Context
In the context of the [NFDI4CHem project](nfdi4chem.de) we have identified several issues for improvement in RXNO, like importing MOP properly, resolving version IRIs having a well documented rational for the intended axiomatization etc. 

One main aspect when trying to fix/work on these issues is the need to have a proper working environment. When RXNO was first developed there where few tools for the managment of an ontology repository. Luckily the OBO Foundry has improved their tooling so that we now have the Ontology dDevelopment Kit, which should be used to maintain an OBO ontology in order to be compliant with the OBO foundary principles. 

So RXNO and MOP have to be updated accordingly. THis Wiki page exists to document this update process.

# ODK prerequisits
First of all we need an wokring environment setup with ODK. As, at the moment, ODK depends on Dockerm, we need an operating system that has Docker installed. Unfortunately, not all contribnutors might not have the prerequisites for such a setup (e.g. corporate Windows PC/Laptop with no permission to install Docker). Thus it is best to have a Virtual Maschine in which all needed software is installed and which can be used solely for the ontology maintanance/edit work.
## Setting up ODK VM
1. Choice of VM --> [Lubuntu](https://lubuntu.me/), because it is Ubuntu based but small and fast thus perfect for running in VM
2. Choise of VM environtment --> on windows 10 and above it might be better to use the Hyper-V environment instead of Oracle's Virtual Box
3. after having a Lubuntu VM set up the follwoing apps need to be intalled in it
   - installing [Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
   - installing [ODK](https://github.com/INCATools/ontology-development-kit/blob/master/docs/CreatingRepo.md#1-install-requirements)
   - installing GitHub Desktop for GUI based working with GIT
   - installing Protegé for the manual edits in RXNO
   - installing ROBOT for automatic ontology work