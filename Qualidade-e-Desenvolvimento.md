# Qualidade e Desenvolvimento

## Fluxo oficial de verificacao

```bash
python -m rede_neural_do_zero verify --build-package
```

Esse comando roda:

- `ruff`
- `mypy`
- `pytest`
- validacao de notebooks
- exportacao de notebooks para docs
- build da documentacao
- build do pacote
- `twine check`

## Suite de testes

Os testes principais ficam em:

- `tests/test_funcoes.py`
- `tests/test_rede_neural.py`
- `tests/test_avancado.py`
- `tests/test_cli_regressao.py`

## Automacao

O repositorio tambem inclui:

- CI no GitHub Actions
- workflow de docs
- workflow de publicacao
- templates de issue e pull request
- `pre-commit`
