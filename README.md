# Proyecto Intermodular

## a) Herramienta y comandos
**pdoc** genera documentación HTML desde los docstrings.
```bash
pip install pdoc
pdoc -o docs/ main.py
```

## b) Ejemplo de código documentado
```python
def hola(nombre: str) -> str:
    """Saluda a una persona.

    Args:
        nombre: Nombre de la persona.

    Returns:
        Cadena de saludo.
    """
```

## c) Documentación en GitHub Pages
🔗 https://TU-USUARIO.github.io/TU-REPO/

## d) Workflow
El workflow en `.github/workflows/docs.yml` se dispara en cada push a `main`.  
Instala pdoc, genera el HTML con `pdoc -o docs/ main.py` y lo publica en la rama `gh-pages` usando `peaceiris/actions-gh-pages@v3`.

## e) Commits
```
Add main module with docstring
Add docs generation workflow
```

## f) Uso local
```bash
git clone https://github.com/TU-USUARIO/TU-REPO.git
pip install pdoc
pdoc -o docs/ main.py
```
