# Datasets e Exemplos

## Datasets sinteticos

- `xor`
- `binario`
- `multiclasse`
- `regressao`

## Datasets reais empacotados

- `iris`
- `wine`
- `diabetes`

Esses datasets ja acompanham o pacote, entao voce nao precisa baixar nada externamente para estudar.

## Exemplos incluidos

- `examples/xor_exemplo.py`
- `examples/classificacao.py`
- `examples/multiclasse.py`
- `examples/regressao_exemplo.py`
- `examples/iris_exemplo.py`
- `examples/wine_exemplo.py`
- `examples/exemplo.py`

## Sugestao de ordem para estudar

1. XOR
2. classificacao binaria
3. multiclasse com `softmax`
4. regressao com saida linear
5. datasets reais
6. benchmark

## Comandos uteis

```bash
python examples/xor_exemplo.py
python examples/classificacao.py
python examples/multiclasse.py --no-plots
python examples/regressao_exemplo.py --no-plots
python -m rede_neural_do_zero example --config configs/example/wine.json
```
