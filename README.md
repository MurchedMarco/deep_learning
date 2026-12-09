# Estudos de Deep Learning

Notebook de estudo sobre redes neurais em Python, usando PyTorch e o conjunto de imagens MNIST.

## Conteúdo

- [Notebook: implementando deep learning](implementando_deep_learning_do_zero.ipynb): carregamento e visualização dos dados, definição de uma rede neural, treino e avaliação.
- Bibliotecas usadas: NumPy, PyTorch, torchvision e Matplotlib.

## Como executar

1. Instale as bibliotecas listadas acima e abra o notebook em um ambiente Jupyter.
2. Execute as células em ordem. Na primeira execução, o MNIST será baixado na pasta local `MNIST_data`.
3. O treino usa 5 épocas por padrão; altere `EPOCHS` na última célula para experimentar outros valores.

O conjunto com `train=False` é o teste oficial do MNIST. Para ajustar o modelo, reserve parte dos dados de treino para validação, deixando o teste para a avaliação final.

## Verificação

Em 09/12/2026, o notebook foi executado em CPU com Python 3.14, PyTorch 2.10 e torchvision 0.25: foram usadas 60.000 imagens de treino, 5 épocas e 10.000 imagens de teste, com acurácia de 93,33%. Os resultados e o tempo podem variar conforme o ambiente.
