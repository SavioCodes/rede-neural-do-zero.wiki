# Releases e Publicacao

## Links oficiais

- Releases: https://github.com/SavioCodes/rede-neural-do-zero/releases
- Tags: https://github.com/SavioCodes/rede-neural-do-zero/tags
- Wiki: https://github.com/SavioCodes/rede-neural-do-zero/wiki

## Build local

```bash
python -m rede_neural_do_zero build-package --check
```

Artefatos esperados:

- `dist/rede_neural_do_zero-<versao>-py3-none-any.whl`
- `dist/rede_neural_do_zero-<versao>.tar.gz`

## Fluxo sugerido

1. atualizar versao em `pyproject.toml`
2. atualizar `src/__init__.py`
3. atualizar `CHANGELOG.md`
4. validar com `python -m rede_neural_do_zero verify --build-package`
5. criar commit
6. criar tag
7. publicar release
