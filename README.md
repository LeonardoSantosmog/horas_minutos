# ⏱️ Conversor de Horas para Minutos

Este é um simples programa em Python que converte valores de **horas** para **minutos**.

## 📜 Como funciona
O programa:
1. Solicita ao usuário a quantidade de horas.
2. Converte para minutos usando a fórmula: `minutos = horas × 60`.
3. Exibe o resultado formatado.

## 📂 Código
```python
horas = float(input("Digite o número de horas: "))
minutos = horas * 60

print(f"{horas} horas equivalem a {minutos} minutos")
