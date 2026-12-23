# Tabular Editor 2.29.0 · Edição local 32

## Novidades da edição 32

- **Formatar DAX neste computador.** **F6** e **Ctrl+F6** (linhas curtas) formatam a expressão sem enviar a fórmula para a internet. O estilo segue o do DAX Formatter: funções em maiúsculas, um argumento por linha quando não cabe, `VAR` e `RETURN` em linhas próprias. Comentários, textos e números como `1e9` ficam exatamente como estavam. Se a expressão tiver um erro de sintaxe, ou se a formatação fosse mudar o código, nada é alterado e a barra de status explica o motivo.
- **Revisão antes do deploy.** Depois de escolher o servidor e o banco no assistente, e antes de enviar, uma janela lista o que vai mudar no servidor: **Novo no servidor**, **Alterado**, **Renomeado**, **Movido** e, em vermelho, **Sai do servidor**. Duplo clique ou **Ver diferenças** mostra lado a lado o que está no servidor e no modelo aberto. **Cancelar** desiste sem enviar nada. Itens que o deploy não envia, conforme as opções escolhidas (partições, conexões, parâmetros, regras e membros), ficam fora da lista. Para um banco novo, a janela não aparece.
- **Cancelar processamento.** Durante o processamento de tabelas, o botão **Cancelar processamento** pede ao servidor que pare. O servidor desfaz o que já tinha carregado e as tabelas continuam com os dados anteriores.
- **Grupos de tabelas na árvore.** Com algum grupo definido, a pasta **Tables** mostra uma pasta azul por grupo, com as tabelas dentro, e **Sem grupo** por último. Arraste tabelas para um grupo para mudá-las de grupo; Ctrl+Z desfaz. O botão de pasta azul na barra da árvore, ao lado de **Pastas de exibição**, e **Exibir > Grupos de tabelas** mostram ou ocultam os grupos.
- **Dicionário de medidas em Excel.** **Ferramentas > Exportar dicionário de medidas (Excel)…** (ou **Revisar**) gera uma planilha com tabela, medida, pasta, fórmula, formato, descrição, se está oculta, as medidas e colunas que cada medida usa e quem a usa. O cabeçalho fica fixo e com filtro. Não é preciso ter o Excel instalado para gerar o arquivo.
- **Em português:** o painel **Propriedades** (nomes e categorias), os títulos das colunas da árvore e o seletor de propriedade do editor. A pesquisa em Propriedades aceita o nome em português ou em inglês.
- **Uma barra a menos no topo.** Os ícones de abrir arquivo, abrir do banco e salvar foram para a barra de atalhos. **Perspectiva** e **Tradução** viraram dois botões na barra da árvore e só aparecem quando o modelo tem perspectivas ou traduções.
- **Abrir pasta mais rápido.** Na primeira abertura de um modelo em pasta, o Windows confere cada arquivo .json antes de liberar a leitura. Agora os arquivos são lidos em paralelo: num modelo com cerca de 1.100 arquivos, a primeira abertura caiu de uns 15 para uns 5 segundos. As aberturas seguintes já eram rápidas. O modelo lido é idêntico ao da leitura anterior.
- **Título da janela** mostra só o nome do modelo (o nome da pasta, para modelos salvos em pasta). O caminho completo continua em **Arquivo > Salvar como**.
- **Verificação DAX:**
  - Valores escritos lado a lado sem operador ou vírgula, como `SUM(x[y]) asd`, geram o alerta *Trecho inesperado*.
  - Comentários `/* ... */` dentro de outro comentário são aceitos, como no servidor.
  - O ponto amarelo de medida alterada some quando a fórmula volta ao texto salvo, seja por Ctrl+Z, seja digitando de novo.

## Novidades da edição 31

- **Deploy sem bloqueio.** Se a verificação local encontrar medidas com problema, o deploy mostra um aviso com a quantidade, por exemplo *3 medidas com problemas na verificação local de DAX*. **Continuar deploy** segue para o assistente. **Ver medidas** (ou Esc) volta ao editor com a lista aberta. O servidor aceita essas medidas, mas elas mostram erro nos relatórios até serem corrigidas.
- **Aba Problemas DAX**, ao lado de **Propriedades**, lista uma linha por medida com problema: medida, tabela e o primeiro problema, com a quantidade dos demais. Duplo clique, Enter ou **Ir até a medida** levam ao ponto do erro. **Verificar agora** refaz a verificação e **Copiar lista** copia a lista para colar em uma planilha. A aba também fica em **Revisar > Problemas DAX das medidas**.
- **Sugestões DAX.** Variáveis declaradas com `VAR` aparecem primeiro na lista. Enter numa palavra já completa, como uma variável, uma tabela ou uma função, apenas quebra a linha. Enquanto você digita o nome de uma nova variável, a lista não aparece. Ao completar um nome entre aspas ou colchetes, só esse nome é trocado e o restante da linha fica intacto.
- **Verificação DAX** reconhece as colunas criadas por `SELECTCOLUMNS`, inclusive depois de uma coluna sem nome, e por `SUBSTITUTEWITHINDEX`.
- **Erro no deploy** mostra o motivo informado pelo servidor, com as senhas substituídas por ••••••. Se o servidor concluir o deploy, um clique tardio em **Cancelar** não o marca como cancelado.
- **Listas com caixa de marcação** (Localizar e substituir, Comparar, Grupos): o duplo clique abre os detalhes e não muda mais a marcação.
- **Conexão que falha** devolve o modelo anterior com as alterações pendentes e o aviso de mudanças feitas fora do editor.
- **Comparar modelos** ignora datas de alteração e de processamento e o que o servidor deduz sozinho.
- **Novo relacionamento:** ao sair de *Um para um*, volta a direção de filtro escolhida antes.
- **F5** só roda o script na aba **C# Script**.
- **Pesquisa em Propriedades:** uma propriedade encontrada mostra os próprios subitens quando expandida.
- **Excluir** pelo menu **Edit** ou pela tecla Del explica por que um objeto não pode ser excluído.
- **Alterações externas:** o aviso considera só os arquivos do modelo (`database.json` e as pastas `tables`, `relationships`, `perspectives`, `cultures`, `dataSources`, `expressions`, `functions` e `roles`). Outros arquivos da pasta, como anotações ou configurações do VS Code, não geram aviso.

## Novidades da edição 30

- **Pesquisa na árvore** abre com todos os tipos marcados. Clique em **Tudo** para desmarcar ou marcar o conjunto. Escolha vários tipos sem fechar o menu, por exemplo **Medidas** e **Colunas**. **Fórmulas DAX** inclui o texto das expressões na busca dos tipos escolhidos. Se marcada sozinha, pesquisa somente o código DAX. O botão **×** limpa o texto e restaura todos os tipos.
- **Aviso DAX em medidas** indica comparações que usam uma coluna diretamente quando é esperado um único valor. Verifique se a regra de negócio pede `SELECTEDVALUE`, `MAX` ou outra agregação. O alerta é local, aparece no editor, no verificador e no diagnóstico e não impede o deploy.
- **Deploy repetido** recupera o banco anterior sem depender de uma linha já selecionada na grade. Se o nome não estiver na lista, confira o destino antes de avançar. O assistente pode interpretar o nome como um novo banco.

## Novidades da edição 29

### Edição DAX

- As sugestões e o arraste de tabelas ou colunas usam nomes simples como `fContasRecebidas[valorpago]`. Nomes reservados, nomes com espaços ou caracteres especiais continuam entre aspas simples. Digitar uma aspa antes do nome também preserva a citação. As fórmulas existentes permanecem como foram escritas.
- A validação local sublinha o operador quando falta uma expressão antes de `&&` ou `||`, inclusive após o separador em `SWITCH(TRUE(), ...)`. Clique no alerta da barra para ir ao ponto indicado. A validação local cobre estrutura e referências e não executa a fórmula no servidor.
- O editor usa mais quatro pixels de espaçamento entre linhas e destaca a linha ativa. No modo escuro, funções aparecem em ciano itálico, campos e medidas em vermelho, textos em verde-amarelo e parênteses com cores por nível.

### Abrir e processar tabelas do Analysis Services

1. Em **File → Open → From DB**, informe o servidor e a autenticação. A conexão e a seleção de banco acompanham o tema do editor.
2. Selecione uma ou várias tabelas na árvore e clique com o botão direito em **Processar tabelas…**. Também é possível usar **Processar…** na barra e marcar as tabelas na janela. O comando fica disponível ao conectar a um banco de Analysis Services. A abertura por arquivo, pasta ou instância local do Power BI Desktop mantém o comando oculto.
3. Salve ou desfaça edições pendentes antes do processamento. Confira o destino, as tabelas e o modo antes de confirmar. O envio usa uma conexão separada com o mesmo banco e verifica a versão do modelo. Uma mudança no servidor exige reabrir o banco.
4. Aguarde a resposta. O processamento altera os dados no servidor e não pode ser desfeito pelo Ctrl+Z. Ao concluir, o editor sincroniza os metadados e limpa o histórico de desfazer. Se a conexão cair, confira o estado no servidor antes de repetir.

| Modo | Efeito |
| --- | --- |
| Completo (Full) | Recarrega dados e recalcula dependências. |
| Automático (Automatic) | O servidor determina o processamento necessário. |
| Recalcular (Calculate) | Atualiza cálculos pendentes sem recarregar as fontes. |
| Somente dados (DataOnly) | Recarrega dados e limpa cálculos dependentes. Execute Recalcular em seguida. |

Consulte a [documentação de processamento do Analysis Services](https://learn.microsoft.com/analysis-services/tmsl/refresh-command-tmsl) para os efeitos de cada modo.

## Novidades da edição 28

- Quando visível, **Partitions** fica logo abaixo do nome da tabela, antes das pastas e colunas, em qualquer ordenação.
- Clique nos cabeçalhos para ordenar a árvore. O botão A–Z saiu da barra. Para mudar a ordem padrão entre alfabética e metadados, use **View → Sort alphabetically** ou **Ctrl+F2**. Essa ação limpa a ordenação pelo cabeçalho.
- O menu **Espiar medida / Ir até a medida / Copiar fórmula da medida** só aparece ao clicar com o botão direito em uma referência DAX a uma medida existente. No editor M, o menu fica oculto.

## Correção da edição 27

A janela **Novo relacionamento** agora usa um único ajuste para a largura das colunas. Isso corrige o travamento ao digitar ou selecionar uma tabela cuja lista de colunas precisa de rolagem.

## Novidades da edição 26

### Novo relacionamento

Abra **Relações → Novo relacionamento…** ou **Revisar → Novo relacionamento…**. Na árvore, use **Create New → Relationship**. Os atalhos **Relationship To** e **Relationship From** abrem a mesma janela com as duas colunas preenchidas.

1. Selecione as tabelas à esquerda e à direita. Digite o início do nome na lista de tabelas ou pesquise uma coluna pelo nome dentro de cada tabela.
2. Clique nas colunas e confira os tipos. Use **Inverter tabelas** para trocar os lados.
3. Confira a cardinalidade e o sentido do filtro. Em muitos para um, a tabela da direita filtra a da esquerda por padrão. Em um para muitos, a coluna de muitos fica na origem interna do modelo. A opção muitos para muitos aparece a partir do nível 1500.
4. Se já existir outra relação ativa entre as tabelas, desmarque **Ativo** para criar uma alternativa. Clique em **Criar relacionamento** para confirmar. **Ctrl+Z** desfaz a criação inteira.

A prévia usa os metadados locais. Confira na fonte a unicidade das chaves do lado 1. O editor avisa sobre tipos diferentes, bloqueia relações repetidas e preserva os relacionamentos existentes.

## Novidades da edição 25

### Ordenar a árvore e os resultados da pesquisa

Clique no cabeçalho de uma coluna visível, como **Name**, **Format** ou **Data type**. O primeiro clique ordena em ordem crescente, o segundo em decrescente e o terceiro recupera a ordem original. Os valores vazios ficam no fim. Na árvore, a ordenação mantém cada objeto dentro do seu grupo. A ordem é apenas visual.

### Criar colunas a partir de SQL

1. Abra **Revisar → Criar colunas de CREATE TABLE…** ou clique com o botão direito em uma tabela de dados e escolha a mesma ação.
2. Cole um único comando `CREATE TABLE`. Escolha **+ Nova tabela** para usar ou editar o nome sugerido pelo SQL. Para adicionar colunas a uma tabela existente, selecione-a em **Destino**.
3. Confira os nomes, tipos, formatos e ações. Colunas existentes com o mesmo nome ou origem são preservadas. Clique em **Criar colunas**. Para desfazer o lote, use **Ctrl+Z**.

O importador lê definições de colunas comuns, incluindo `text` (String), `int8` (Int64), `numeric` com qualquer precisão e escala (Double) e `date` (DateTime com formato `DD/MM/YYYY`). Tipos desconhecidos e nomes repetidos impedem a criação. Restrições, chaves e valores padrão ficam fora da importação.

O comando cria metadados no modelo sem executar SQL nem carregar dados. Cada coluna usa o nome SQL como origem. Configure a consulta da partição para fornecer essas colunas antes de processar a tabela.

## Novidades da edição 24

- O editor colore a sintaxe do Power Query M nas partições e expressões compartilhadas. Distingue palavras-chave, funções, identificadores entre aspas, textos, números e comentários nos temas claro e escuro.
- Na barra da aba **Propriedades**, digite parte do nome ou categoria. Por exemplo, tente **sort by**, **format** ou **metadata**. A pesquisa acompanha a seleção na árvore. Enter ou ↓ leva ao primeiro resultado. Esc ou × limpa o filtro.
- Ao salvar em pasta, a edição mantém a grafia dos nomes de arquivos com espaço final, inclusive quando representado por `%20`. Em arquivos individuais de colunas calculadas, conserva o par existente `dataType: unknown` e `isDataTypeInferred: true` quando a serialização omite ambos. Essa preservação vale para arquivos que ainda contêm os campos.

## Instalação

Extraia o ZIP inteiro em uma pasta nova e abra `TabularEditor2-Modificado\TabularEditor.exe`. Use uma cópia do modelo para experimentar a edição e revise as diferenças no Git antes de salvar ou publicar.

## Navegar e revisar

- No DAX, use **Ctrl + clique** em uma medida para abrir sua definição. **F12** continua disponível. **Alt + ←** e **Alt + →** percorrem o histórico. Para ler sem sair, use **Alt + F12** sobre o nome entre colchetes. Na janela de prévia, Ctrl + clique abre outra medida ali mesmo. Esc fecha a janela.
- Abaixo do editor, **Dependências** mostra os dois sentidos da análise. Use **Fixar** para manter a origem durante a navegação. Marque **Indiretas** para percorrer outros níveis. Dê dois cliques em uma linha para navegar. O menu de contexto de uma medida oferece a prévia. A janela nativa continua disponível por F3 na árvore.
- **Relações** apresenta cardinalidade, direção e situação. Selecione uma tabela ou uma coluna para restringir os resultados. **Medidas que usam** procura chamadas explícitas de USERELATIONSHIP e CROSSFILTER com as duas colunas qualificadas. O resultado fica fixado em Dependências. Desmarque Fixar para voltar a acompanhar a seleção.
- Ao excluir, revise as referências DAX diretas, as indiretas e os objetos associados identificados. Duplo clique cancela a exclusão e navega até o item. A análise não abrange todos os efeitos de segurança, consultas M ou relatórios externos.
- Na aba **Grupos**, selecione tabelas na árvore principal, informe um nome e clique em **Agrupar tabelas selecionadas**. Também é possível arrastar uma tabela entre grupos na aba ou na árvore principal, renomear o grupo, desagrupar ou revisar sugestões. O agrupamento usa a anotação `TabularEditor_TableGroup`, a mesma do Tabular Editor 3.

## Alterações e arquivos em disco

A aba **Alterações** compara metadados com a abertura ou o último salvamento. Termine a edição da expressão com Ctrl + Enter antes de revisar. Duplo clique exibe os valores anteriores e atuais. Marque **Revisar ao salvar** para uma confirmação adicional ao salvar no caminho atual durante a sessão. Reverter usa a mesma seleção de propriedades da comparação. Para operações estruturais, use Ctrl + Z na árvore.

Em arquivos locais, o editor monitora o BIM ou PBIT aberto, JSON na pasta do TE2 ou TMDL na pasta de definição. Um aviso reúne inclusões, edições e exclusões. O editor confere o conteúdo novamente antes de salvar no caminho atual. **Manter edição** cancela a gravação quando há conflito. Use **Salvar como** em outro local para guardar uma cópia. **Recarregar** descarta alterações locais após confirmação. Não há mesclagem automática. A verificação de disco não cobre servidores, scripts externos ou a linha de comando.

## Menu Revisar

- **Localizar e substituir** abre uma prévia por propriedade. Escolha o escopo, digite a busca e a substituição e clique em **Prévia**. Confira cada linha com duplo clique; a marcação só muda pela caixa da linha. A marcação vale para todas as ocorrências daquela propriedade. Expressões DAX com alertas e consultas M começam desmarcadas. A análise local de DAX não valida M. Mantenha a opção de ignorar textos e comentários para evitar alterações em literais. Use o comando nativo de renomear para trocar o nome de um objeto.
- **Diagnóstico do modelo** reúne alertas DAX, organização e relacionamentos. **Incluir regras BPA** executa as regras efetivas do analisador nativo. **Abrir BPA** permite gerenciar as regras. Após o diagnóstico, marcadores indicam alertas DAX nos objetos e tabelas até a próxima edição. A ausência de referência interna não permite concluir que uma medida está sem uso.
- **Comparar modelos** aceita BIM e pastas de modelo com database.json ou TMDL. Em **Comparar selecionado**, a referência é lida do disco e o **destino é o modelo aberto**. Marque apenas as linhas desejadas. Os arquivos de referência permanecem intactos. O lote fica em memória e pode ser desfeito com Ctrl + Z na árvore.
- É possível criar medidas simples em tabelas existentes e atualizar expressão, descrição, formato, pasta e visibilidade de medidas compatíveis. Também é possível aplicar descrição e visibilidade de tabelas e colunas, formato e pasta de colunas. Uma linha com propriedades incompatíveis fica somente para leitura. A aplicação não cria tabelas nem remove objetos. Referências DAX inválidas detectadas pelo verificador ou ciclos nas medidas editadas cancelam o lote. Dependências não são importadas automaticamente.
- Em **Matriz de todos**, o modelo aberto é o padrão. Cada arquivo ou pasta adicional vira uma coluna. Duplo clique em uma diferença mostra as propriedades. O CSV contém a matriz de estados. A comparação não inclui senhas, strings de conexão de provedores ou dados das tabelas. Confira o conteúdo de consultas e metadados antes de compartilhar capturas.
- Se a barra de atalhos estiver oculta, use **View → Revisar modelo**.

## Atalhos e recursos anteriores

Compilação independente do [Tabular Editor 2.29.0](https://github.com/TabularEditor/TabularEditor/releases/tag/2.29.0), revisão 5b057de. A interface e o TOMWrapper são compilados localmente, sem assinatura digital do fornecedor. Os recursos incorporados, as demais bibliotecas de execução, a configuração de inicialização e as licenças vêm da distribuição portátil oficial.

## Uso

Extraia a pasta inteira do ZIP. Abra TabularEditor.exe junto das DLLs. Requer Windows com .NET Framework 4.8. O programa usa as preferências, macros e arquivos recentes do TE2 do mesmo usuário. Plugins externos instalados apenas na outra pasta não são copiados automaticamente.

1. Faça a atualização pelo Git como de costume e clique em **Abrir pasta**. Selecione a pasta que contém database.json.
2. Digite ao lado da lupa no painel esquerdo ou pressione **Ctrl+Shift+F** para focar a pesquisa. A lupa é apenas visual. O seletor começa em **Tudo**. Escolha **Medidas**, **Tabelas**, **Relacionamentos**, **Fórmulas DAX** ou outro tipo para restringir a pesquisa, mesmo com o campo vazio. **Enter** ou **↓** seleciona o primeiro resultado. **×** ou **Esc** limpa o texto e volta a **Tudo**. **Ctrl+K** abre a pesquisa em janela com seleção múltipla.
3. Selecione uma ou várias medidas com Ctrl ou Shift na árvore ou na pesquisa. Use **Mover medidas…**, escolha uma tabela e confirme. A operação usa o mecanismo nativo de movimentação do TE2. Ctrl+Z desfaz o lote com a árvore em foco. A ação extra recusa colisões de nomes e referências qualificadas detectadas, como `'Vendas'[Lucro]`. Revise dependências externas aos metadados, incluindo relatórios.
4. **Verificar DAX** verifica estrutura e referências em expressões DAX, inclusive em medidas ocultas, colunas e tabelas calculadas, filtros RLS, KPIs, formatos dinâmicos e itens de cálculo. A aba **Problemas DAX** e o aviso do deploy consideram as expressões principais das medidas. A barra mostra o primeiro alerta da expressão em edição. Na lista de problemas, selecione uma linha e clique em **Ir até** para posicionar o cursor.
5. Salve pelo comando original do TE2. Revise as mudanças antes de publicar. As opções de serialização e de backup são as do próprio TE2.
6. **Deploy** e **Model > Deploy…** verificam as medidas antes da conexão ao servidor. Se houver problemas, o aviso mostra quantas medidas e a aba **Problemas DAX** lista quais são. Você escolhe entre corrigir antes ou continuar o deploy. Confira servidor, banco, opções de implantação e resumo antes de confirmar no último passo.

## Validação antes do deploy

A verificação local identifica referências ausentes como `dCalendario[Data]` e `[Faturamento Liquido]`, além de expressões vazias, delimitadores incorretos e alguns operadores incompletos. Ela usa os metadados do modelo aberto. Referências sem tabela podem corresponder a medidas ou colunas. Nomes criados por expressões de tabelas virtuais e funções avançadas podem gerar alertas indevidos ou passar sem detecção. O Analysis Services continua responsável por validar toda a gramática, tipos e contexto de cálculo.

O aviso aparece no assistente de deploy da interface e não impede o envio. Ele não intercepta scripts, linha de comando ou a gravação direta em um modelo conectado. Avisos de boas práticas, como o de comparação com coluna, não entram na contagem.

## Salvamento de relacionamentos

Ao salvar um modelo em pasta com `database.json`, o editor mantém os arquivos de `relationships` intactos quando só a ordem das propriedades ou a formatação do JSON difere. Se você editar um relacionamento, o editor preserva a ordem dos campos existentes e acrescenta os novos ao final. Esse comportamento vale para os arquivos individuais de relacionamento. Ele não desfaz alterações que já estavam no Git.

Para atualizar uma instalação portátil, extraia o ZIP completo. A correção está em `TOMWrapper.dll`, que deve acompanhar o executável.

## Colunas da árvore

As pastas são âmbar, as tabelas têm uma grade azul e as partições usam camadas violetas. Medidas novas usam uma calculadora azul com um sinal de mais integrado. Depois de salvar, a calculadora fica turquesa. Um ponto âmbar indica validação pendente pelo servidor e um ponto vermelho indica um erro reportado pelo servidor.

Use **Ctrl+F1** se os cabeçalhos estiverem ocultos. Clique com o botão direito na linha dos títulos e marque as colunas desejadas. **Nome** permanece visível. As demais são **Pai**, **Tipo**, **Formato**, **Tipo de dados**, **Origem** e **Descrição**. O menu fica aberto para várias escolhas. Clique fora ou use **Esc** para fechar. O programa salva as escolhas nas preferências do usuário. **Restaurar padrão** volta à exibição inicial, com **Pai** aparecendo durante a pesquisa.

Ao abrir por pasta, a pesquisa usa o conteúdo do modelo semântico. Medidas criadas apenas no relatório do Power BI ficam fora dessa pesquisa.

## Tema e script inicial

Clique em **Modo escuro** ou **Modo claro** ao lado de **Deploy**. O programa guarda o tema nas preferências do usuário. Se a barra estiver oculta, use **View > Modo escuro**. Para exibir a barra, use **View > Barra de atalhos**.

A aba **C# Script** começa com o código abaixo. Ele só roda quando você solicita a execução, com **F5** ou **Run** e a aba **C# Script** aberta. Se for executado, **substitui as descrições de todas as medidas** pelas expressões DAX correspondentes. Confira as alterações antes de salvar.

```csharp
foreach (var m in Model.AllMeasures) {
    m.Description = m.Expression;
}
```

## Edição e deploy

A pesquisa aceita nomes com ou sem acentos, espaços, hífens e sublinhados. Por exemplo, `MetaSemana` encontra `Meta Semana` e `Meta_Semana`. Se não houver resultados, a caixa sugere buscar partes do nome. O filtro clássico e a interpretação de LINQ na caixa foram retirados. Os resultados priorizam o nome, depois a tabela, a pasta e o conteúdo DAX.

- Ao digitar `CALCULATE(` no editor DAX, veja os parâmetros e o número do argumento atual. A dica está disponível para as funções mais usadas. Digite parte do nome de uma medida, com ou sem `[`, para receber sugestões. Use `'Vendas'[` para procurar na tabela Vendas. **Ctrl+Espaço** abre a lista manualmente. Use as setas, **Tab** ou **Enter** para inserir e **Esc** para fechar. Se a palavra digitada já estiver completa, Enter quebra a linha; para inserir mesmo assim, escolha o item com as setas antes. As sugestões usam o modelo aberto e o vocabulário DAX do editor.
- O **+ azul** indica medidas, tabelas e relacionamentos novos desde a abertura ou o último salvamento. Salvar remove o sinal. Renomear ou mover um objeto existente preserva sua identificação.

## Senha da conexão

1. Abra o modelo por pasta ou arquivo. No assistente de **Deploy**, confira o destino e as fontes que serão enviadas. A janela pede a senha que falta em cada conexão enviada. Fontes mantidas no servidor são ignoradas.
2. Para reutilizar a senha, marque **Salvar senha criptografada para os próximos deploys**. A opção vem desmarcada. A senha digitada vai para uma cópia temporária de envio, sem entrar no histórico ou nos metadados do modelo. A gravação no arquivo de usuário só ocorre após o deploy bem-sucedido. Cancelar mantém o arquivo anterior.
3. Para trocar ou remover uma senha, marque **Revisar senhas salvas** no resumo do assistente antes de confirmar o deploy. Informe a nova senha e marque a opção de substituição ou escolha **Esquecer a senha salva após este deploy**. Quando uma senha salva estiver válida, deixe o campo vazio para usá-la neste envio.

Para uma pasta com `database.json`, a edição local usa `database.<usuário>.tmuo` ao lado do modelo. Para TMDL, usa `model.<usuário>.tmuo`. Mantenha `*.tmuo` fora do Git. O arquivo pode conter outros dados privados. Se estiver inválido, o programa permite o uso pontual da senha e preserva o arquivo.

As senhas são protegidas pela [DPAPI do Windows](https://learn.microsoft.com/dotnet/api/system.security.cryptography.protecteddata.protect) com a conta atual. Fontes estruturadas usam `DataSourceOverrides` e `Password` com `Encryption` igual a `UserKey`. A edição local acrescenta uma verificação de origem e destino. Senhas de strings de conexão de provedores ficam em `TE2ConnectionPassword` para distingui-las da senha de representação do Windows.

A reutilização automática exige o mesmo caminho do modelo, fonte, usuário, servidor e banco de destino. Esta edição só reutiliza senhas que ela mesma vinculou à conexão. Se já houver uma senha do [Tabular Editor 3](https://docs.tabulareditor.com/en/references/user-options.html), digite a senha novamente e só marque a substituição se quiser atualizar aquela entrada. A leitura pelo TE3 não foi validada. O login no Analysis Services, a geração de scripts e a linha de comando seguem o fluxo original.
