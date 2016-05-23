# VPI - Visão e Processamento de Imagens

VPI é um conjunto de modulos de Python desenvolvido como apoio as atividades práticas da disciplina MAC0471/MAC5768 - Visão e Processamento de Imagens (https://uspdigital.usp.br/janus/componente/catalogoDisciplinasInicial.jsf?action=3&sgldis=MAC5768). A VPI utiliza as bibliotecas Numpy (http://www.numpy.org/), Scipy (https://www.scipy.org/) e Pillow (https://pypi.python.org/pypi/Pillow) para fornecer as funcionalidades básicas de processamento de imagens. Varias funcionalidades da biblioteca VPI foram baseadas na implementação das funcionalidades do curso adessowiki (http://adessowiki.fee.unicamp.br/).

## Modulo binary_morphology

O Modulo binary_morphology possuí funções de morfologia matématica para imagens binárias, geramente os parâmetros que representam imagens (sempre binária) são chamados "f", e o elemento estruturante "b", o modulo binary_morphology consiste das seguites biblioteca.

* Criação de elementos estruturante:
    * **create_structure_element_disk(r=3)**: Função que cria um elemento estruturante em formato de disco com raio "r" (com uma    aproximação discreta do disco euclidiano).
    * **create_structure_element_cross(r=1)**: Função que cria um elemento estruturante em formato de com cruz de tamanho "r" (cruz dilatado por uma cruz "r" vezes).
    * **create_structure_element_box(r=1)**: Função que cria um elemento estruturante em formato de caixa (quadrado) de lado 2.

* Funções úteis na criação de operadores morfologia
    * **sub_with_saturation(f1, f2)**: subtração de imagens binárias com saturação (mantém resultado entre 1 e 0).
    * **calculate_connected_components_area(f, conectivity=None)**: Calcula a área dos componentes conexos da imagem binária "f" utilizando a conexidade "conectivity". Quando a conectivity é None os componentes conexos são 4-conexos (conectivity = np.array([[0,1,0],[1,1,1],[0,1,0]])).
    * **neighbourhood_lut(s, offset)**: Função que calcula os vizinhos de todos os pixels de uma imagem com shape "s" por meio do "offset" (deslocamento em relação ao pixel, por exemplo, para 4-conexos offset consiste do vetor: [(-1,0), (0,-1), (1,0), (0,1)] e retorna uma lista onde cada linha representa um pixel e cada coluna a coordenada de um vizinho  de do pixel representado pela linha.


