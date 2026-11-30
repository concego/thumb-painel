# Decisões de desenvolvimento — Thumb Painel

Este documento registra decisões confirmadas por Anderson e separa claramente propostas de escolhas aprovadas. Uma tecnologia só passa a ser decisão quando Anderson a aprovar explicitamente.

## Decisões confirmadas

### Idiomas

- A ferramenta deve ser bilíngue: português do Brasil (pt-BR) e inglês.
- A primeira tela da ferramenta será a seleção de idioma. Não haverá idioma inicial ou padrão; o usuário escolherá português do Brasil ou inglês antes de entrar na ferramenta.
- Detalhes de implementação da localização e estratégia para ampliar ou revisar traduções ainda não foram definidos.

### Produto

- Criar uma ferramenta inclusiva de edição e composição de thumbnails, com suporte a leitores de tela.
- O escopo inicial descrito é compor imagens, adicionar texto e imagem de fundo e definir o posicionamento dos elementos no resultado final.
- O foco é edição/composição, não geração de imagens.

### Processo de trabalho

- Anderson precisa concordar explicitamente antes de qualquer ação ou mudança de foco no projeto.
- O README serve para apresentar o projeto ao público e não deve conter instruções internas do harness.
- O harness, o devlog e o log de erros podem ser públicos e versionados no repositório, mas não fazem parte do produto final distribuído.

### Releases

- O projeto terá três releases com propósitos distintos: backup de segurança, condução de testes e distribuição oficial.
- A release de backup deve conter todo o material do repositório, incluindo harness e documentação de desenvolvimento.
- O harness e a documentação interna devem ser excluídos dos artefatos de teste e distribuição oficial.
- Os procedimentos, nomes, critérios de atualização e validação de cada release ainda precisam de definição e aprovação.

## Escopo funcional confirmado

- A ferramenta deve permitir montar thumbnails combinando elementos como imagem de fundo, texto e imagens posicionadas na composição geral.
- O usuário deve carregar as fotos necessárias para cada etapa do processo de composição.
- O texto deve poder ser adicionado por meio de uma caixa de edição.
- Deve haver botões específicos para selecionar o elemento ou a área que será editada. A seleção determina o alvo das alterações seguintes.
- Quando **Fundo** estiver selecionado, tudo que for alterado ou adicionado — incluindo imagens carregadas e texto escrito — altera o fundo.
- Deve haver botões para rotacionar a imagem que está sendo editada para a direita e para a esquerda, em dois níveis: incrementos amplos de 45° e ajustes finos de 5°. Outros detalhes do controle de rotação ainda não foram definidos.
- O posicionamento dos elementos será ajustado por caixas deslizantes (sliders) com valores de 0 a 100. Para um controle horizontal, valores próximos de 0 posicionam o elemento mais à esquerda e 100 mais à direita; para um controle vertical, valores próximos de 0 posicionam mais acima e 100 mais abaixo. Os extremos seguem o sentido definido para cada controle.
- Os detalhes de cada etapa e outras opções de composição ainda não foram especificados.

## Organização dos elementos da composição — decisão confirmada

- O fluxo será organizado em ações para adicionar elementos, selecionar um elemento existente e editar o elemento selecionado.
- A ação de adicionar permitirá escolher a categoria do elemento, incluindo imagem principal, elemento secundário, texto ou forma.
- Cada elemento adicionado será tratado separadamente para permitir sua seleção e edição sem alterar os demais.
- Os controles apresentados dependem do tipo de elemento selecionado; por exemplo, rotação se aplica à imagem que está sendo editada.
- A seleção **Fundo** continua sendo um alvo próprio: alterações e adições feitas enquanto ela estiver selecionada compõem o fundo.
- Os itens específicos disponíveis em cada categoria e os controles de acabamento ainda não foram definidos.

## Proposta em aberto

- Molduras poderão ser oferecidas como templates pré-prontos que se ajustam à thumbnail criada. Essa possibilidade ainda não foi confirmada como requisito final.

## Tecnologias e arquitetura

### Estado das decisões

- **PWA:** foi discutido e considerado viável para o tipo de edição planejado. Ainda não há confirmação explícita de que será a plataforma escolhida para implementação.
- **Stack de implementação:** não definida nem aprovada.
- **Biblioteca/framework de interface:** não definido.
- **Tecnologia de composição e renderização:** não definida.
- **Formato de projeto, persistência e salvamento:** não definidos.
- **Exportação final:** formatos e abordagem não definidos.
- **Funcionamento offline:** ainda não decidido.
- **Hospedagem e publicação:** ainda não decididas.
- **Ferramentas de testes e integração contínua:** ainda não definidas.

Nenhuma tecnologia deve ser tratada como escolhida com base em sugestões anteriores ou por inferência. Antes de iniciar a implementação, apresentar as opções relevantes, seus impactos para acessibilidade e manutenção, e obter a aprovação de Anderson.

## Acessibilidade — decisões ainda a especificar

A acessibilidade para leitores de tela é um objetivo confirmado. Os critérios concretos de navegação, edição por teclado, anúncios, alternativas a ações visuais e validação com NVDA/TalkBack ainda precisam ser discutidos e aprovados. Sugestões levantadas anteriormente são propostas, não requisitos já aprovados.

## Histórico

- 2026-11-30: registradas as decisões e pendências iniciais durante a preparação do projeto.

### Atualização — 2026-11-30

- Anderson definiu o suporte bilíngue em português do Brasil (pt-BR) e inglês, com a seleção de idioma como primeira tela da ferramenta e sem idioma inicial/padrão.

### Atualização — 2026-11-30

- Anderson definiu o escopo inicial de composição: combinar fundo, imagens e texto; carregar as fotos necessárias em cada etapa; e inserir texto por uma caixa de edição.

### Atualização — 2026-11-30

- Anderson definiu o posicionamento por sliders de 0 a 100, com valores baixos e altos correspondendo às extremidades da direção especificada (por exemplo, esquerda/direita).

### Atualização — 2026-11-30

- Anderson confirmou o mesmo comportamento de 0 a 100 para o eixo vertical: 0 corresponde a cima e 100 a baixo.

### Atualização — 2026-11-30

- Anderson definiu que a seleção do elemento/área de edição controla o alvo das alterações. Com **Fundo** selecionado, imagens carregadas e texto adicionado ou alterado passam a compor o fundo.
- Confirmada a proposta de botões para selecionar elementos e de botões específicos para rotacionar a imagem em edição; os detalhes do comportamento de rotação ainda não foram definidos.

### Atualização — 2026-11-30

- Anderson definiu controles de rotação para a direita e para a esquerda, com botões de incremento amplo de 45° e botões de ajuste fino de 5°.

### Atualização — 2026-11-30

- Anderson aprovou a organização do fluxo em adicionar, selecionar e editar elementos, com categorias como imagem principal, elemento secundário, texto e forma, e edição independente por elemento.
- Molduras pré-prontas que se ajustam à thumbnail foram levantadas como possibilidade, ainda pendente de confirmação.
