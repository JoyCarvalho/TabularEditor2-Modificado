# Guia de uso · Tabular Editor 2 · Edição local 35

Este guia explica como usar cada recurso, organizado por tarefa. O que mudou em cada edição fica nas notas da versão, na página **Releases** do GitHub.

## O que há de novo na edição 35

Vinte melhorias escolhidas a partir de pedidos de usuários do Tabular Editor 3 e de fóruns, mais alguns pedidos de quem já usa esta edição e ajustes feitos durante os testes. Cada uma está explicada na seção da tarefa, mais abaixo.

- **Editor de DAX:**
  - variável declarada e nunca usada aparece em cinza;
  - clicar num nome destaca os outros pontos da fórmula onde ele aparece;
  - **Ctrl+R** renomeia uma variável em todos os usos (para refazer, use **Ctrl+Y**);
  - uma linha pontilhada sugere trechos mais simples, como `CALCULATE` desnecessário e comparações com `||` que ficam mais curtas com `IN`. **Ctrl+.** aplica a sugestão;
  - **vários cursores**, como no VS Code: **Ctrl+Alt+↓** ou **Ctrl+Alt+↑** põe um cursor a mais na linha de baixo ou de cima.
- **Espiar medida (Alt+F12):** a fórmula aparece com as cores do editor, e o botão **Formatada** mostra a fórmula formatada sem mudar a medida.
- **Boas práticas prontas:** as 71 regras da Microsoft vêm em português, e 68 já vêm ligadas. Por isso o número de **Boas práticas** na barra de status aumenta. As três que costumam apontar quase todo o modelo (formato de números inteiros, formato de percentuais e objetos sem descrição) vêm desligadas, e você liga se quiser. Ao clicar num item do Analisador, aparece embaixo o que a regra verifica e por quê. Um clique no título **Gravidade**, **Objeto** ou **Tipo** ordena a lista.
- **Árvore:**
  - marcas nas colunas usadas em relacionamentos e nas medidas com linhas de detalhe (Detail Rows);
  - **Mover para grupo** no botão direito das tabelas;
  - **Favoritos**, na estrela da barra da árvore;
  - as pastas **Papéis** e **Expressões compartilhadas** passam a se chamar **Regras de segurança - RLS** e **Parâmetros do Power Query**;
  - a tabela de datas ganha um ícone novo: a tabela com um calendário laranja no canto.
- **Arquivos recentes:** até 20 modelos, com os fixados no topo.
- **Dependências** mostra também os relacionamentos de uma coluna e as medidas que usam um relacionamento.
- **Relações:** caixa de pesquisa por nome de coluna ou de tabela.
- **Copiar permissões entre regras de segurança:** filtros de linha (RLS) e permissões de tabela e coluna (OLS), com prévia antes de copiar.
- **Grupos de cálculo numa janela só:** ordenar, criar, duplicar e editar os itens.
- **Prévia do script C#:** depois de rodar, o programa mostra o que o script mudou, para manter ou desfazer tudo.
- **Seletor de medidas:** você escolhe as medidas e o programa cria a tabela e a medida que alternam entre elas. Em modelos do Power BI, cria um parâmetro de campo.
- **Consultas no servidor:** janela de **Consulta DAX**, dados de uma tabela, valores de uma coluna, teste de uma medida e tamanho de cada tabela e coluna.
- **Diagrama dos relacionamentos** no estilo do Tabular Editor 3: cada caixa lista as colunas com o tipo, as linhas ligam a coluna de uma tabela à coluna da outra e a setinha do título recolhe a tabela. As caixas podem ser movidas, e o desenho pode ser salvo como imagem ou impresso. Ao trocar de grupo, o desenho já vem organizado.

## Instalação e atualização

1. Extraia o ZIP inteiro numa pasta nova e abra `TabularEditor2-Modificado\TabularEditor.exe`. Não é preciso instalar. Requer Windows com .NET Framework 4.8, que já vem no Windows 10 e 11.
2. Para atualizar, baixe o ZIP da edição nova e extraia por cima da pasta antiga, ou numa pasta nova. As configurações não ficam na pasta do programa, então nada se perde.
3. As configurações ficam em `%LocalAppData%\TabularEditor2-Modificado`. Os favoritos, a posição das caixas no diagrama, o servidor das consultas e as regras de boas práticas desligadas também ficam lá, e não nos arquivos do modelo.

Experimente primeiro numa cópia do modelo e, se o modelo estiver no Git, revise as diferenças antes de publicar.

## Abrir e salvar

- **Abrir pasta**, na barra de atalhos, abre um modelo salvo em pasta (a que contém `database.json`). **Arquivo > Abrir** abre também `.bim`, TMDL e `.pbit`; **Arquivo > Abrir > Do banco de dados…** conecta a um servidor.
- **Arquivo > Arquivos recentes** mostra até 20 modelos. **Fixar o modelo aberto no topo** deixa o modelo sempre no começo da lista. **Gerenciar lista…** fixa ou desafixa (marcando a caixa ao lado do modelo), remove os selecionados e limpa os que não existem mais.
- O título da janela mostra só o nome do modelo (o nome da pasta, para modelos em pasta) e o número da edição.
- Na primeira abertura de uma pasta, o Windows confere cada arquivo antes de liberar a leitura. Os arquivos são lidos em paralelo: num modelo com cerca de 1.100 arquivos, a primeira abertura leva uns 5 segundos.
- **Alterações feitas fora do editor:** o editor acompanha os arquivos do modelo aberto (`database.json` e as pastas `tables`, `relationships`, `perspectives`, `cultures`, `dataSources`, `expressions`, `functions` e `roles`). Se algo mudar no disco, um aviso mostra o que entrou, mudou ou saiu. Antes de salvar, o editor confere de novo. **Manter edição** cancela a gravação quando há conflito, e **Recarregar** descarta as alterações locais depois de confirmar. Não há mesclagem automática. Outros arquivos da pasta, como anotações ou configurações do VS Code, não geram aviso.
- **Relacionamentos:** ao salvar em pasta, os arquivos de `relationships` ficam intactos quando só mudaria a ordem das propriedades ou a formatação. Ao editar um relacionamento, a ordem dos campos existentes é mantida.
- Nomes de arquivo com espaço no fim (inclusive `%20`) mantêm a grafia ao salvar.

## Árvore do modelo

- **Pesquisa:** digite ao lado da lupa ou pressione **Ctrl+Shift+F**. A pesquisa aceita nomes com ou sem acentos, espaços, hífens e sublinhados: `MetaSemana` encontra `Meta Semana` e `Meta_Semana`. O seletor de tipos começa com todos marcados; clique em **Tudo** para desmarcar ou marcar o conjunto e escolha vários tipos sem fechar o menu. **Fórmulas DAX** inclui o texto das expressões; marcada sozinha, pesquisa só o código DAX. **Enter** ou **↓** vai ao primeiro resultado; **×** ou **Esc** limpa. **Ctrl+K** abre a pesquisa em janela, com seleção múltipla.
- **Grupos de tabelas:** com algum grupo definido, a pasta **Tabelas** mostra uma pasta azul por grupo e **Sem grupo** por último. Arraste tabelas para mudar de grupo, ou clique com o botão direito numa ou mais tabelas e use **Mover para grupo**: escolha um grupo, **(Nenhum)** ou **Novo grupo…**. Ctrl+Z desfaz. O botão de pasta azul na barra da árvore e **Exibir > Grupos de tabelas** mostram ou ocultam os grupos. Os grupos usam a anotação `TabularEditor_TableGroup`, a mesma do Tabular Editor 3. A aba **Grupos** permite agrupar as tabelas selecionadas, renomear, desagrupar e revisar sugestões.
- **Colunas:** clique com o botão direito na linha dos títulos (**Ctrl+F1** se estiverem ocultos) e marque **Pai**, **Tipo**, **Formato**, **Tipo de dados**, **Origem** ou **Descrição**. **Restaurar padrão** volta à exibição inicial.
- **Ordenar:** clique num título de coluna. O primeiro clique ordena em ordem crescente, o segundo em decrescente e o terceiro volta à ordem original. A ordem é só visual. Para trocar a ordem padrão entre alfabética e a do modelo, use **Exibir > Ordem alfabética** ou **Ctrl+F2**.
- **Pastas do modelo:** **Regras de segurança - RLS** guarda as regras de segurança do modelo (no Analysis Services, *roles*), com os filtros de linha e os membros. **Parâmetros do Power Query** guarda as expressões compartilhadas (*shared expressions*): os parâmetros e as consultas M usadas por mais de uma partição. Os mesmos nomes aparecem nos menus, na pesquisa e nas opções do deploy.
- **Ícones:** pastas âmbar, tabelas com grade azul, partições em camadas violeta. A tabela de datas (marcada como tabela de datas, com a coluna de data como chave) tem um calendário laranja no canto do ícone, violeta quando a tabela é calculada. O **+ azul** marca medidas, tabelas e relacionamentos novos desde a abertura ou o último salvamento. Um ponto amarelo indica medida alterada, ainda não validada pelo servidor; ele some quando a fórmula volta ao texto salvo. Um ponto vermelho indica erro informado pelo servidor. No canto de baixo do ícone, um ponto verde-azulado marca a coluna usada em relacionamento (cinza quando todos os relacionamentos dela estão inativos), e um quadrado violeta marca a medida com expressão de linhas de detalhe (Detail Rows). Passe o mouse sobre a coluna para ver quais tabelas ela liga.
- **Favoritos:** clique com o botão direito num objeto e escolha **Adicionar aos favoritos**. A estrela na barra da árvore lista os favoritos do modelo aberto, e um clique leva ao objeto. Cada modelo tem a sua lista, guardada neste computador.
- **Expandir tudo** e **Recolher tudo** ficam na barra da árvore, depois dos botões de exibição. **Recolher tudo** para no nível logo abaixo do Model, que fica sempre aberto.
- **Perspectiva** e **Tradução** são dois botões na barra da árvore e só aparecem quando o modelo tem perspectivas ou traduções.
- Quando visível, **Partições** fica logo abaixo do nome da tabela.

## Editar DAX

- **Sugestões:** digite parte do nome de uma medida, com ou sem `[`, ou `'Vendas'[` para procurar na tabela Vendas. Variáveis declaradas com `VAR` aparecem primeiro. **Ctrl+Espaço** abre a lista; setas, **Tab** ou **Enter** inserem; **Esc** fecha. Se a palavra já estiver completa, Enter só quebra a linha. Ao digitar `CALCULATE(`, aparecem os parâmetros e o argumento atual.
- **Formatar DAX:** **F6** e **Ctrl+F6** (linhas curtas) formatam no próprio computador, sem enviar a fórmula para a internet. O estilo segue o do DAX Formatter. Comentários, textos e números ficam como estavam. Se a fórmula tiver erro de sintaxe, ou se a formatação fosse mudar o código, nada é alterado e a barra de status explica o motivo.
- **Verificação local:** sublinha referências que não existem (como `dCalendario[Data]`), expressões vazias, delimitadores errados, operadores incompletos e valores lado a lado sem operador. Clique no alerta da barra para ir ao ponto. Comentários `/* */` dentro de outro comentário são aceitos, como no servidor. A verificação não executa a fórmula: o servidor continua responsável por validar tipos e contexto.
- **Aviso de comparação com coluna:** indica comparações que usam uma coluna direto quando se espera um único valor. Veja se a regra pede `SELECTEDVALUE`, `MAX` ou outra agregação. O aviso não impede o deploy.
- **Variáveis sem uso:** uma `VAR` declarada e nunca usada aparece em cinza e itálico.
- **Destaque:** com o cursor num nome (variável, medida ou coluna), os outros pontos da fórmula onde ele aparece ficam destacados.
- **Renomear variável:** com o cursor numa variável, pressione **Ctrl+R** (ou botão direito > **Renomear variável…**) e digite o novo nome. A declaração e todos os usos mudam juntos. Para refazer, use **Ctrl+Y**.
- **Sugestões de melhoria:** uma linha pontilhada marca trechos que podem ficar mais simples. Passe o mouse para ler a sugestão e pressione **Ctrl+.** (ou botão direito > **Aplicar sugestão**) para aplicar. Por exemplo, `CALCULATE ( [Faturamento] )` sem filtro vira `[Faturamento]`, e `[Cod] = 1 || [Cod] = 2 || [Cod] = 3` vira `[Cod] IN { 1, 2, 3 }`. As sugestões não são erros e não impedem o deploy.
- **Vários cursores:** como no VS Code, **Ctrl+Alt+↓** põe um cursor a mais na linha de baixo, e **Ctrl+Alt+↑** na linha de cima, na mesma coluna. Repita para ter um cursor em cada linha.
  - O que você digita, **Backspace**, **Delete**, **Ctrl+Backspace**, **Ctrl+Delete**, **Enter** e **Tab** valem para todos os cursores.
  - As setas, **Ctrl+←** e **Ctrl+→** (palavra a palavra), **Home** e **End** movem todos os cursores. Com **Shift** junto, cada cursor seleciona a partir de onde está, e o que você digita troca a seleção de todos.
  - **Ctrl+C** copia uma linha por cursor. **Ctrl+V** cola uma linha em cada cursor quando o número de linhas é igual ao de cursores; senão, cola o mesmo texto em todos. **Ctrl+X** recorta.
  - Um **Ctrl+Z** desfaz a mudança em todos os cursores. **Esc** ou um clique voltam a um cursor só. Enquanto há vários cursores, a lista de sugestões não abre.
- **Navegar:** **Ctrl+clique** ou **F12** numa medida abre a definição; **Alt+←** e **Alt+→** percorrem o histórico.
- **Espiar medida:** **Alt+F12**, ou botão direito numa medida > **Espiar medida**, mostra a fórmula numa janela pequena, sem sair de onde você está. A fórmula aparece com as mesmas cores e a mesma fonte do editor. **Formatada** mostra a fórmula formatada como no **F6**, sem mudar a medida, e a escolha fica guardada neste computador. **Ctrl+clique** numa medida dentro da janela espia essa outra medida; **‹ Voltar** retorna à anterior, **Ir até** abre a medida no editor e **Copiar fórmula** copia o texto.
- Arrastar tabelas ou colunas da árvore usa nomes simples, como `fContasRecebidas[valorpago]`. Nomes com espaços ou caracteres especiais continuam entre aspas simples.
- O editor colore também o Power Query (M) das partições e dos parâmetros do Power Query.

## Revisar o modelo

Abaixo do editor ficam as abas:

- **Propriedades**, com pesquisa: digite parte do nome em português ou inglês, como **formato** ou **sort by**.
- **Dependências**, nos dois sentidos. **Fixar** mantém a origem enquanto você navega, **Indiretas** percorre outros níveis e o duplo clique navega até o objeto. Uma coluna mostra também os relacionamentos que usam a coluna. Um relacionamento mostra as duas colunas e as medidas que o usam com USERELATIONSHIP ou CROSSFILTER.
- **Relações**: cardinalidade, direção e situação. **Medidas que usam** procura USERELATIONSHIP e CROSSFILTER com as duas colunas. **Diagrama…** abre o desenho dos relacionamentos.
  - A caixa **Coluna | Tabela** mostra só as relações com esse texto no nome da tabela ou da coluna, na origem ou no destino. Maiúsculas e acentos não importam. Várias palavras se combinam: `fVenda codigofilial` mostra as relações da fVenda pela coluna codigofilial. **Esc** limpa a pesquisa.
  - A pesquisa procura entre as relações do que está selecionado na árvore. Com o modelo selecionado, procura em todas.
- **Alterações**: a lista no alto da aba escolhe com o que comparar.
  - **Desde o último commit (git)** aparece quando o modelo está num repositório git e já foi commitado. É o padrão nesse caso e mostra também o que outra ferramenta gravou nos arquivos antes de abrir. **Atualizar** confere de novo o último commit.
  - **Desde o último salvamento** compara com o modelo como estava ao abrir ou no último salvamento.
  - Um clique numa linha seleciona o objeto na árvore, e a medida abre no editor. O duplo clique mostra o antes e o depois. **Reverter** devolve as propriedades de uma medida à versão comparada. **Revisar ao salvar** pede confirmação ao salvar, sempre em relação ao último salvamento.
- **Problemas DAX**: uma linha por medida com problema. **Ir até a medida**, **Verificar agora** e **Copiar lista** (para colar numa planilha).

No menu **Revisar**:

- **Localizar e substituir** mostra uma prévia por propriedade antes de aplicar. Expressões com alerta e consultas M começam desmarcadas.
- **Diagnóstico do modelo** reúne os alertas DAX, de organização e de relacionamentos, e pode incluir as regras do Analisador de boas práticas.
- **Comparar modelos** compara o modelo aberto com um `.bim` ou uma pasta. Você marca só as linhas que quer trazer. Os arquivos de referência não são alterados, e Ctrl+Z desfaz o lote. A **Matriz de todos** compara vários modelos de uma vez e exporta CSV.
- **Exportar dicionário de medidas (Excel)**, também em **Ferramentas**, gera uma planilha com tabela, medida, pasta, fórmula, formato, descrição, se está oculta, o que cada medida usa e quem a usa. Não precisa ter o Excel instalado.
- Ao **excluir**, o editor mostra as referências diretas e indiretas e explica quando um objeto não pode ser excluído.
- Os outros itens do menu **Revisar** (diagrama, grupos de cálculo, seletor de medidas, consultas no servidor e cópia de permissões) estão nas seções seguintes.

**Analisador de boas práticas** (**Ferramentas > Analisador de boas práticas…**, **F10** ou um clique em **Boas práticas: N**, na barra de status): já vem com 71 regras da Microsoft, em português. 68 vêm ligadas. Três vêm desligadas porque costumam apontar quase todo o modelo:

- **[Formatação] Números inteiros devem ter separador de milhar e nenhuma casa decimal**;
- **[Formatação] Percentuais devem ter separador de milhar e 1 casa decimal**;
- **[Manutenção] Objetos visíveis sem descrição**.

Para ligar uma delas, abra **Gerenciar regras…** e marque a regra na coleção *Regras da Microsoft (embutidas, em português)*. Outro caminho: no Analisador, clique em **Mostrar ignoradas**, selecione a regra (em cinza) e clique no botão do olho fechado, que nessa hora diz **Deixar de ignorar a regra selecionada**. A escolha fica guardada neste computador, não no modelo.

Ao clicar num item, a parte de baixo mostra a regra, a gravidade, a coleção, o objeto e o que a regra verifica e por quê. Um clique no título **Gravidade** mostra primeiro as regras mais graves (3 = erro, 2 = aviso, 1 = informação). O segundo clique inverte a ordem, e o terceiro volta à ordem original. **Objeto** ordena as regras e os objetos pelo nome, e **Tipo** ordena os objetos de cada regra pelo tipo. Em **Gerenciar regras…**, a opção **Usar as regras da Microsoft embutidas** liga ou desliga todas de uma vez. Para desligar só algumas, desmarque-as na coleção *Regras da Microsoft (embutidas, em português)*. Ignorar uma regra da Microsoft para todos os objetos também a desliga só neste computador. Nada disso muda o modelo. As regras vêm do repositório público da Microsoft, com licença MIT (arquivo `license-BPARules.txt`).

## Criar e mover objetos

- **Novo relacionamento** (**Relações** ou **Revisar**): escolha as tabelas e as colunas, confira a cardinalidade e o sentido do filtro e clique em **Criar relacionamento**. O editor avisa sobre tipos diferentes e bloqueia relacionamentos repetidos. Ctrl+Z desfaz.
- **Criar colunas de CREATE TABLE** (**Revisar** ou botão direito numa tabela): cole um comando `CREATE TABLE`, confira nomes, tipos e formatos e clique em **Criar colunas**. Só cria a estrutura; não executa SQL nem carrega dados.
- **Mover medidas:** selecione as medidas com Ctrl ou Shift, use **Mover medidas…** e escolha a tabela. Colisões de nome e referências qualificadas, como `'Vendas'[Lucro]`, são recusadas. Ctrl+Z desfaz o lote.
- **Grupos de cálculo** (**Revisar > Grupos de cálculo…**, ou botão direito num grupo ou item > **Gerenciar grupo de cálculo…**): uma janela com todos os itens do grupo. Arraste ou use **Subir** e **Descer** para mudar a ordem. **Novo item**, **Duplicar** e **Excluir** completam a lista. Para cada item, edite o nome, a expressão e a expressão de formato, que tem modelos prontos (manter o formato da medida, inteiro, duas casas, moeda e percentual). A precedência do grupo também fica ali. **Salvar** aplica tudo de uma vez, e Ctrl+Z desfaz o lote. Se o modelo não tem grupo de cálculo, a janela oferece criar um, desde que o nível de compatibilidade seja 1500 ou maior.
- **Seletor de medidas** (**Revisar > Seletor de medidas (parâmetro de campo)…**, ou selecione medidas na árvore e use o botão direito > **Criar seletor de medidas…**): marque as medidas, ajuste a ordem e os rótulos e clique em **Criar**. O programa cria uma tabela com os rótulos e a medida **Medida selecionada**, que mostra a medida escolhida no filtro do relatório. Funciona em qualquer versão do Analysis Services. Se as medidas têm formatos diferentes, o formato só acompanha a escolha no nível de compatibilidade 1601 ou maior. Abaixo disso, vale o formato da primeira medida, e a janela avisa.
  - Em modelos do Power BI, o programa cria um **parâmetro de campo** completo, que alterna medidas e também colunas. No SQL Server Analysis Services isso não é possível, porque o servidor não aceita esse tipo de tabela. Lá o programa cria o seletor de medidas.
- **Copiar permissões entre regras de segurança** (**Revisar > Copiar permissões entre regras de segurança…**, ou botão direito numa regra de segurança > **Copiar permissões para outras regras de segurança…**): escolha a regra de origem em **De**, marque as regras que vão receber e o que copiar: **Filtros de linha (RLS)** e **Permissões de tabela e coluna (OLS)**. A OLS exige nível de compatibilidade 1400 ou maior. Antes de copiar, a lista mostra cada mudança: regra de segurança, tabela ou coluna, como está hoje e como vai ficar. **Apagar nos destinos o que a origem não tem** também limpa o que sobra nos destinos e pede confirmação. Os membros das regras de segurança não são copiados. Ctrl+Z desfaz o lote.

## Diagrama dos relacionamentos

Abra em **Revisar > Diagrama dos relacionamentos…** ou no botão **Diagrama…** da aba **Relações**. A janela fica aberta ao lado do editor e acompanha as mudanças do modelo.

- Na primeira vez, o programa organiza a estrela sozinho: as tabelas fato (do lado "muitos" de dois ou mais relacionamentos) no meio, as dimensões dos lados e as tabelas sem relacionamento embaixo.
- O desenho segue o estilo do Tabular Editor 3. Cada caixa tem no título o ícone e o nome da tabela; as tabelas fato têm o título azulado. Embaixo vêm as colunas, cada uma com o tipo à esquerda: **abc** texto, **123** número inteiro, **1.2** número decimal, um calendário para data, uma nota de dinheiro para moeda e um tique para verdadeiro/falso. As colunas que ligam tabelas ficam em negrito, e as ocultas em cinza. Passe o mouse sobre uma coluna para ver a tabela, o tipo e se ela está oculta.
- Cada linha é um relacionamento e liga a coluna de uma tabela à coluna da outra. A bolinha fica no lado que filtra (o lado **1**), e a seta chega na tabela filtrada (o lado **\***). Quando o filtro vai nos dois sentidos, as duas pontas têm seta. A linha tracejada é um relacionamento inativo. Passe o mouse sobre uma linha para ver as colunas, a cardinalidade e o sentido do filtro.
- A setinha no título recolhe a tabela até o título, e as linhas passam a chegar no título. Outro clique abre de novo. A tabela fica recolhida enquanto a janela estiver aberta.
- Arraste as caixas para mudar de lugar, arraste o fundo para mover o desenho e use a roda do mouse para aproximar ou afastar. A posição das caixas fica guardada neste computador, para cada modelo e para cada opção de **Mostrar**. **Reorganizar** volta à organização automática da opção mostrada, e **Ajustar à janela** enquadra tudo.
- Ao trocar a opção de **Mostrar**, como outro grupo de tabelas, o desenho já vem organizado e enquadrado na janela. Se você arrastou caixas naquele grupo antes, elas voltam onde você deixou. Mexer num grupo não muda as posições de outro grupo nem da visão com todas as tabelas.
- **Mostrar** escolhe entre todas as tabelas, a tabela selecionada e as vizinhas, ou um grupo de tabelas. Com **Todas as colunas** marcada, as caixas mostram todas as colunas, como no Tabular Editor 3. Sem marcar, aparecem só as colunas que ligam tabelas. A escolha fica guardada neste computador.
- Duplo clique no título de uma caixa leva à tabela na árvore, e duplo clique numa coluna leva à coluna. **Salvar imagem…** grava um PNG, e **Imprimir…** imprime em paisagem, ajustado à página.

## Deploy

1. Clique em **Deploy** (ou **Modelo > Deploy…**). Se a verificação local encontrar medidas com problema, um aviso mostra quantas são. **Continuar deploy** segue em frente; **Ver medidas** volta ao editor com a lista aberta. O deploy nunca é bloqueado.
2. No assistente, escolha o servidor, o banco e o que enviar. A janela pede a senha que falta em cada conexão enviada.
3. Antes de enviar, a **Revisão antes do deploy** lista o que muda no servidor: **Novo no servidor**, **Alterado**, **Renomeado**, **Movido** e, em vermelho, **Sai do servidor**. Duplo clique ou **Ver diferenças** compara lado a lado. **Cancelar** desiste sem enviar nada. Para um banco novo, essa janela não aparece. O código que o servidor guarda junto de cada usuário do Windows nas regras de segurança não conta como diferença.
4. Se der erro, a mensagem mostra o motivo informado pelo servidor, com as senhas escondidas.

**Senha da conexão:** para reutilizar, marque **Salvar senha criptografada para os próximos deploys**. A senha só é gravada depois de um deploy bem-sucedido, protegida pela sua conta do Windows, no arquivo `database.<usuário>.tmuo` (ou `model.<usuário>.tmuo`, em TMDL) ao lado do modelo. Mantenha `*.tmuo` fora do Git. Para trocar ou esquecer uma senha, marque **Revisar senhas salvas** no resumo do assistente. A senha só é reutilizada com o mesmo modelo, fonte, usuário, servidor e banco.

## Processar tabelas

Disponível quando o modelo foi aberto de um banco do Analysis Services.

1. Selecione as tabelas na árvore e clique com o botão direito em **Processar tabelas…**, ou use **Processar…** na barra.
2. Salve ou desfaça as edições pendentes antes. Confira o destino, as tabelas e o modo.
3. Durante o processamento, **Cancelar processamento** pede ao servidor que pare. O servidor desfaz o que já tinha carregado, e as tabelas ficam com os dados anteriores.

| Modo | Efeito |
| --- | --- |
| Completo (Full) | Recarrega os dados e recalcula as dependências. |
| Automático (Automatic) | O servidor decide o que precisa. |
| Recalcular (Calculate) | Atualiza os cálculos sem recarregar as fontes. |
| Somente dados (DataOnly) | Recarrega os dados e limpa os cálculos dependentes. Rode Recalcular em seguida. |

O processamento muda os dados no servidor e não pode ser desfeito pelo Ctrl+Z.

## Consultas no servidor

Para consultar os dados do servidor sem abrir o Power BI nem o SSMS. As consultas só leem: nada é gravado no servidor. Na primeira vez, o programa usa o servidor de onde o modelo foi aberto ou pergunta onde conectar. Depois ele lembra o servidor e o banco de cada modelo. Só os nomes ficam guardados, nunca senhas.

- **Consulta DAX** (**Revisar > Consulta DAX no servidor…**): escreva uma consulta com `EVALUATE` e pressione **F5** ou **Ctrl+Enter**. Com um trecho selecionado, só ele é executado. O resultado aparece embaixo, com até 10.000 linhas, e a barra mostra o tempo.
  - **Parar** pede ao servidor que interrompa a consulta.
  - **Limpar cache** limpa o cache do banco, para medir o tempo de uma consulta sem cache.
  - **Copiar resultado** copia a tabela para colar no Excel.
  - A lista **Banco** troca o banco, e **Trocar servidor…** conecta a outro servidor.
  - O texto da consulta fica guardado para a próxima vez.
- **Botão direito na árvore:**
  - numa tabela, **Ver dados da tabela (servidor)** mostra as 100 primeiras linhas;
  - numa coluna, **Ver valores da coluna (servidor)** mostra os 100 valores mais frequentes, com o número de linhas de cada um;
  - numa medida, **Testar medida na consulta DAX** calcula a fórmula como está no editor, mesmo antes do deploy, com os dados do servidor.
- **Tamanho do modelo** (**Revisar > Tamanho do modelo no servidor…**): mostra quanto cada tabela e cada coluna ocupa na memória do servidor, em MB e em % do modelo, das maiores para as menores. O tamanho é dividido em dicionário, dados e hierarquia. Clique numa tabela para ver as colunas dela, ou marque **Colunas de todas as tabelas**. **Copiar tabelas** e **Copiar colunas** copiam para o Excel.

Tabelas, colunas e medidas criadas depois do último deploy ainda não existem no servidor. Faça o deploy antes de consultá-las. A exceção é **Testar medida**, que usa a fórmula do editor.

## Tema e scripts

**Modo escuro** e **Modo claro** ficam ao lado de **Deploy** (ou em **Exibir**). A troca vale para todas as janelas, inclusive as que já estão abertas. A aba **C# Script** começa com um exemplo que, se executado com **F5**, **substitui as descrições de todas as medidas** pelas fórmulas. Ele só roda quando você pede.

**Prévia do script:** com **Prévia** marcada na barra da aba **C# Script** (o padrão), depois de rodar um script que mudou o modelo aparece uma janela com cada objeto alterado e o que mudou. Duplo clique ou **Ver diferenças** mostra o antes e o depois. **Desfazer tudo** volta o modelo a como estava antes do script. **Manter alterações**, ou fechar a janela, fica com as mudanças. Desmarque **Prévia** para rodar sem a janela.

## Sobre esta compilação

Compilação independente do [Tabular Editor 2.29.0](https://github.com/TabularEditor/TabularEditor/releases/tag/2.29.0), revisão 5b057de, sem assinatura digital. Na primeira vez, o Windows pode mostrar *O Windows protegeu o computador*: clique em **Mais informações → Executar assim mesmo**. Os recursos incorporados, as bibliotecas e as licenças vêm da distribuição portátil oficial.
