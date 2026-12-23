<!-- Rascunho preparado em 23/12/2026 a partir da prática registrada em 22 e 23/12/2026. Revisar com as anotações de estudo antes de publicar; esta linha é um comentário e não aparece na página do GitHub. -->

# Python — primeiros passos

Notas de estudo de quem está revisando Python desde o começo, com olhar de professor: um passo de cada vez, testando tudo no terminal antes de avançar.

## 1. Conferir a instalação antes de instalar qualquer coisa

Antes de sair instalando, confira o que já existe na máquina. No meu computador com Windows, deixei **uma só versão** do Python (3.15.3), gerenciada pelo Python Install Manager — ambiente limpo, sem versões duplicadas disputando o comando `python`.

Para conferir a versão instalada:

```text
python --version
```

Testei o mesmo comando em três lugares: **CMD**, **PowerShell** e **Ubuntu no WSL**. Saber onde o Python responde — e onde não responde — evita muita confusão depois.

## 2. Primeiro comando

Dá para executar um comando direto, sem abrir o modo interativo:

```text
python -c "print('Olá, Python funcionando')"
```

- `python` chama o interpretador;
- `-c` executa o comando escrito entre aspas;
- `print(...)` mostra o resultado na tela.

## 3. Modo interativo e variáveis

Digitando só `python`, abre o modo interativo, com o prompt `>>>`. É o lugar de testar ideias pequenas, linha a linha:

```python
>>> nome = "Paulo"
>>> valor_condominio = 425.19
>>> unidades = 10
>>> valor_condominio / unidades
42.519
```

Repare: em Python, o número decimal usa **ponto** (`425.19`), não vírgula. E o resultado `42.519` é a conta exata — valor de boleto precisa de formatação, com duas casas decimais.

Para sair do modo interativo:

```python
>>> exit()
```

## 4. Dicas para quem está começando

- **Um Python só.** Várias versões instaladas sem necessidade viram fonte de erro difícil de enxergar.
- **Bibliotecas por projeto.** Em vez de instalar tudo de forma global, cada projeto guarda o que usa no seu próprio ambiente (`venv`). O computador fica limpo e cada projeto, reproduzível.
- **Teste pequeno antes de código grande.** Uma variável e uma conta no modo interativo ensinam mais que copiar um programa inteiro sem entender.
- **Anote o que testou.** Estas notas nasceram assim: cada comando aqui foi executado e conferido antes de virar texto.

## Próximos passos do estudo

- Entrada de dados com `input()` e conversão com `float()` e `int()`;
- Formatar valores em reais com duas casas decimais;
- Decisões com `if/else` (por exemplo: só calcular o rateio se o número de unidades for maior que zero);
- Salvar o código num arquivo `.py` e executar com `python arquivo.py`.
