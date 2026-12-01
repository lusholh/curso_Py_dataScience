# Entorno virtual fue creado mediante **CONDA**

### Dentro del entorno `py314`
```zsh
conda env export > environment.yml
```
Así tenemos el archivo dentro de este repo.

## Ahora, para cargarlo debes usar 
```zsh
conda env create -f environment.yml
```
Dentro de la carpeta principal del proyecto.

* Sólo después de haber cargado el entorno, podrás operar con el contenido de este repositorio!