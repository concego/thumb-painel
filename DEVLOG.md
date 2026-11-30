# Devlog — Thumb Painel

Este arquivo registra o histórico e o estado do desenvolvimento. Não é o README público nem parte do produto distribuído.

## 2026-11-30 — Início e definições do projeto

### Objetivo inicial

Criar uma ferramenta inclusiva de edição e composição de thumbnails, com suporte a leitores de tela. O foco descrito por Anderson é combinar imagens, adicionar texto e uma imagem de fundo e definir o posicionamento dos elementos no resultado final. A proposta não é apostar em geração de imagens.

### Plataforma

Um PWA foi considerado viável para esse tipo de edição. A escolha final de plataforma e tecnologia ainda precisa de confirmação explícita antes de orientar a implementação.

### Acessibilidade

A acessibilidade para leitores de tela é um objetivo do projeto. Os detalhes da interface e os critérios de validação ainda precisam ser definidos. Sugestões discutidas — como edição por teclado, lista acessível de elementos/camadas e alternativas a arrastar elementos — permanecem propostas, não decisões aprovadas.

### Repositório e documentação

- Repositório público: https://github.com/concego/thumb-painel
- O README é destinado a apresentar o projeto ao público; não deve conter instruções internas para o harness.
- Devlog, log de erros e harness podem permanecer públicos e versionados no repositório, mas não devem fazer parte do produto final distribuído.
- Exceção: a release de backup deve conter todo o material do repositório, inclusive o harness.
- Foram definidas três categorias de release: backup de segurança, versão para conduzir testes e versão oficial de distribuição. Os processos e critérios detalhados de cada uma ainda precisam ser definidos.

### Estado atual

Nenhuma implementação do produto foi iniciada. Tecnologia, escopo da primeira versão, critérios completos de acessibilidade, fluxo do harness e processo de releases continuam pendentes. Nenhum passo adicional deve ser tomado sem concordância explícita de Anderson.


## 2026-11-30 — Suporte bilíngue

Anderson definiu que a ferramenta deve oferecer português do Brasil (pt-BR) e inglês, começando pela tela de seleção de idioma. Não há idioma inicial ou padrão; o usuário escolhe antes de entrar na ferramenta. Detalhes de implementação da localização ainda não foram definidos.


## 2026-11-30 — Escopo funcional inicial

Anderson definiu que a ferramenta permitirá montar thumbnails combinando elementos como fundo, texto e imagens posicionadas na composição geral. O usuário carregará as fotos necessárias para cada etapa, e poderá inserir texto por meio de uma caixa de edição. Os detalhes de cada etapa e dos controles ainda não foram definidos.


## 2026-11-30 — Controles de posicionamento

Anderson definiu que o posicionamento dos elementos será ajustável por caixas deslizantes (sliders) de 0 a 100. Para um controle esquerda/direita, valores próximos de 0 colocam o elemento mais à esquerda; 100 o coloca mais à direita, permitindo ajustes finos ao longo do intervalo. Outros ajustes, como tamanho ou rotação, não foram definidos nesta decisão.


## 2026-11-30 — Posicionamento vertical

Anderson confirmou que o slider vertical segue a mesma escala: valores próximos de 0 posicionam o elemento mais para cima, e 100 mais para baixo.


## 2026-11-30 — Seleção do alvo de edição e rotação

Anderson definiu que haverá botões de seleção dos elementos/áreas a editar. A seleção determina o alvo das alterações seguintes: enquanto **Fundo** estiver selecionado, tudo que for alterado ou adicionado, incluindo imagens carregadas e texto escrito, altera o fundo. Também foi aprovada a inclusão de botões específicos para rotacionar a imagem em edição; ângulos e incrementos ainda não foram especificados.


## 2026-11-30 — Incrementos de rotação

Anderson definiu botões para rotacionar a imagem à direita e à esquerda em incrementos amplos de 45°, além de botões para refinamento em incrementos de 5°.


## 2026-11-30 — Organização dos elementos e molduras

Anderson aprovou organizar a interface por ações de adicionar, selecionar e editar elementos. A adição permite categorias como imagem principal, elemento secundário, texto e forma; cada elemento pode ser selecionado e editado independentemente, com controles adequados ao tipo. O alvo **Fundo** permanece separado e recebe as alterações feitas enquanto estiver selecionado.

Foi levantada como possibilidade a oferta de molduras pré-prontas em templates que se ajustem à thumbnail. Como foi apresentada como hipótese, permanece pendente de confirmação.
