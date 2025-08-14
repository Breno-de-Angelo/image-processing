# Lista 2 - Processamento Digital de Imagens

## Descrição
Este projeto contém a solução completa para a Lista 2 de exercícios de Processamento Digital de Imagens, implementando todos os exercícios computacionais e respondendo às perguntas conceituais.

## Exercícios Implementados

### 1. Conversão RGB-HSI-RGB
- Implementa as equações 6.2-2 a 6.2-15 para conversão entre espaços de cor
- Exibe canais RGB e HSI separadamente
- Reconstrói imagem RGB a partir de HSI
- Calcula erro quadrático médio (MSE) entre original e reconstruída

### 2. Substituição de Cor dos Pimentões
- Identifica e segmenta pimentões vermelhos na imagem `peppers.tiff`
- Substitui automaticamente a cor vermelha por azul
- Utiliza espaço HSV para melhor segmentação de cor
- Aplica operações morfológicas para limpeza da máscara

### 3. Equalização de Histograma
- Implementa dois métodos distintos:
  - Equalização individual dos canais RGB
  - Equalização apenas do canal I no espaço HSI
- Compara resultados entre os métodos

### 4. Esqueleto Morfológico
- Implementa esqueleto usando apenas erosão e dilatação
- Testa três elementos estruturantes diferentes:
  - Quadrado 3x3
  - Cruz 5x5
  - Diamante 5x5
- Compara resultados obtidos

### 5. Segmentação de Regiões
- Segmenta imagens de palitos em diferentes classes
- Gera imagem com cada região representada por tom de cinza diferente
- Adiciona bordas vermelhas aos contornos das regiões
- Testa com diferentes números de classes (3, 5, 7)

## Perguntas Conceituais Respondidas

1. **Equalização de histograma em imagens coloridas**
   - Dificuldades da equalização individual RGB
   - Vantagens do espaço HSI
   - Passos para equalizar canal I

2. **Pseudocores**
   - Definição e aplicações
   - Vantagens no processamento de imagens
   - Exemplo prático com referência

## Instalação e Uso

### 1. Instalar dependências
```bash
pip install -r requirements.txt
```

### 2. Executar o script completo
```bash
python lista2_solucao.py
```

### 3. Executar exercícios individuais
```python
from lista2_solucao import ProcessamentoImagens

# Criar instância
processador = ProcessamentoImagens()

# Executar exercício específico
processador.exercicio_1()  # Conversão RGB-HSI
processador.exercicio_2()  # Substituição de cor
processador.exercicio_3()  # Equalização
processador.exercicio_4()  # Esqueleto
processador.exercicio_5()  # Segmentação
```

## Estrutura de Arquivos

```
lista2/
├── imgs/                          # Diretório com imagens de entrada
│   ├── mistura.tif               # Para exercício 1
│   ├── peppers.tiff              # Para exercício 2
│   ├── colorful-red-blue.png     # Para exercício 3
│   ├── osso.jpg                  # Para exercício 4
│   ├── palitos_separados.jpg     # Para exercício 5
│   └── palitos_juntos.jpg        # Para exercício 5
├── lista2_solucao.py             # Script principal
├── requirements.txt               # Dependências
└── README.md                     # Este arquivo
```

## Saídas Geradas

O script gera automaticamente:
- Gráficos interativos com matplotlib
- Imagens salvas em alta resolução (300 DPI)
- Resultados impressos no console
- Comparações visuais entre métodos

## Características Técnicas

- **Implementação manual**: Não utiliza funções prontas de equalização, filtragem, etc.
- **Código comentado**: Cada função e seção possui explicações detalhadas
- **Tratamento de erros**: Verificações de arquivos e validações
- **Modularidade**: Classe bem estruturada com métodos específicos
- **Compatibilidade**: Funciona com diferentes formatos de imagem

## Notas Importantes

- Todas as imagens devem estar no diretório `imgs/`
- O script salva automaticamente as figuras geradas
- Para uso em notebook, importe a classe `ProcessamentoImagens`
- As operações morfológicas são implementadas manualmente conforme solicitado
