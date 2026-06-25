# README
Orca Slicer-guia completo de instalação, calibração e configuração
https://blog.3dfila.com.br/guia-de-ajuste-de-parametros-para-filamentos-3d-no-orca-slicer/
https://www.obico.io/blog/orcaslicer-device-tab/
https://www.orcaslicer.com/wiki/calibration/calibration_guide

Meu nível é iniciante, pode explicar os termos básicos?
Seja bem-vindo ao mundo da impressão 3D! Como você está começando agora, entender esses nomes básicos vai facilitar muito sua navegação no Orca Slicer:

*   **Slicer (Fatiador):** É o software que transforma seu modelo 3D (arquivo STL) em instruções que a impressora entende.
*   **STL:** É o formato de arquivo do desenho 3D que você coloca dentro do programa.
*   **Altura de Camada (Layer Height):** Define a espessura de cada "fatia" da peça. Camadas finas como **0,1 mm** dão mais detalhes, enquanto camadas de **0,28 mm** imprimem mais rápido.
*   **Mesa (Bed) e Bico (Nozzle):** A mesa é a superfície onde a peça é construída, e o bico é a ponta aquecida por onde o filamento sai.
*   **Suportes:** São "muletas" que o fatiador cria para segurar partes da peça que ficariam penduradas no ar durante a impressão.
*   **Brim (Borda) e Raft (Jangada):** São técnicas de adesão. O **Brim** cria uma aba ao redor da peça e o **Raft** cria uma base inteira embaixo dela para garantir que nada descole da mesa no meio do processo.

Esses conceitos ficaram claros para você? Se quiser, podemos ver agora como deixar o programa em português para você explorar as configurações com mais facilidade!

Quais são as calibrações essenciais para um iniciante?

Para um iniciante, as calibrações essenciais garantem que o material saia na quantidade e temperatura corretas, evitando impressões feias ou frágeis. A ordem recomendada é:

1.  **Temperatura (Temp Tower):** Identifica o calor ideal para o seu filamento, o que ajuda a evitar fios (*stringing*) e garante que as camadas fiquem bem coladas.
2.  **Fluxo (Flow Rate):** Ajusta a quantidade exata de plástico expelido. Se for muito alto, a peça fica com excesso de material; se for baixo, surgem buracos.
3.  **Pressure Advance (Avanço de Pressão):** Melhora a precisão nos cantos e quinas, evitando acúmulo de material em mudanças rápidas de movimento.
4.  **Retração:** Evita o surgimento de fios entre diferentes partes da peça ao ajustar o "recuo" do filamento durante os deslocamentos.

Resumo
Introdução e Setup: O Orca Slicer é um fatiador de código aberto baseado no Bambu Studio e PrusaSlicer
. Ele transforma modelos 3D (STL/3MF) em comandos G-code para a impressora
. A configuração inicial envolve escolher a impressora, o material (como PLA ou PETG) e ajustar o idioma em "Preferências" para Português Brasil
.
Torre de Temperatura: Define o calor ideal para fusão e adesão
.
Taxa de Fluxo (Flow Rate): Ajusta o volume de plástico expelido para superfícies lisas
.
Pressure Advance (PA): Melhora quinas e transições de velocidade
.
Retração: O passo final para eliminar fios (stringing)
.
 A altura de camada define o equilíbrio entre beleza (0,1 mm) e velocidade (0,28 mm)
. Para peças que não grudam na mesa, utiliza-se o Brim (aba de contorno) ou Raft (base completa)
. Suportes do tipo Árvore são recomendados para economizar material em peças complexas

Glossário

Slicer (Fatiador): É o software que transforma seu modelo 3D (arquivo STL) em instruções que a impressora entende
.
STL: É o formato de arquivo do desenho 3D que você coloca dentro do programa
.
Altura de Camada (Layer Height): Define a espessura de cada "fatia" da peça. Camadas finas como 0,1 mm dão mais detalhes, enquanto camadas de 0,28 mm imprimem mais rápido
.
Mesa (Bed) e Bico (Nozzle): A mesa é a superfície onde a peça é construída, e o bico é a ponta aquecida por onde o filamento sai
.
Suportes: São "muletas" que o fatiador cria para segurar partes da peça que ficariam penduradas no ar durante a impressão
.
Brim (Borda) e Raft (Jangada): São técnicas de adesão. O Brim cria uma aba ao redor da peça e o Raft cria uma base inteira embaixo dela para garantir que nada descole da mesa no meio do processo


Você pode copiar e colar estes comandos para revisarmos temas específicos:
"Como faço o cálculo exato para a nova Taxa de Fluxo após imprimir os blocos de teste?"
"Explique a diferença técnica entre o método de torre e o método pattern para Pressure Advance."
"Meu filamento é [Tipo do Material]. Quais são as temperaturas de bico e mesa recomendadas no Orca Slicer?"
"Quais configurações de suporte (Z-distance e interface) garantem uma remoção fácil sem marcar a peça?"
