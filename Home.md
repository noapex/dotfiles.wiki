Clonar de esta manera para obtener los plugins de vim:

    git clone --recursive https://github.com/noapex/dotfiles.git

En versiones muy viejas de vim hay un bug con pathogen, la solución es agregar una línea como la siguiente a ~/.bashrc:

    export VIMBLACKLIST=zzzz

