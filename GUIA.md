# Guia de uso · Tabular Editor 2 · Edição local 33

Este guia explica como usar cada recurso, organizado por tarefa. O que mudou em cada edição fica nas notas da versão, na página **Releases** do GitHub.

## O que há de novo na edição 33

- **Configurações próprias.** Preferências, arquivos recentes, servidores recentes, regras de boas práticas e macros ficam numa pasta só desta edição. Na primeira abertura, o que já existia no Tabular Editor oficial é copiado para ela. Os dois programas podem conviver sem apagar as escolhas um do outro.
- **Aviso de edição nova.** O programa procura no GitHub desta edição se há uma edição mais recente, e não mais no Tabular Editor oficial (baixar o oficial substituiria esta edição). Liga e desliga em **Arquivo > Preferências**.
- **Mais coisas em português:**
  - as mensagens de salvar, fechar, conectar e deploy;
  - as janelas do Analisador de boas práticas;
  - as pastas fixas da árvore (**Tabelas**, **Fontes de dados**, **Relacionamentos**…) e a coluna **Tipo**;
  - os valores **Sim**/**Não** e os resumos (por exemplo *3 anotações*) no painel **Propriedades**;
  - o texto de ajuda que aparece embaixo das propriedades.
- **Erro ao salvar não fecha mais o programa.** Se um arquivo estiver travado por outro programa, protegido contra gravação ou se o disco estiver cheio, aparece uma mensagem e o modelo continua aberto, sem perder nada.
- **Erro inesperado:** em vez da caixa técnica em inglês, aparece uma mensagem em português. Ela pergunta se você quer continuar (para salvar o trabalho) ou fechar. Os detalhes ficam gravados no arquivo `Erros.log`, na pasta de configurações.
- **Revisão do deploy:** o título da janela não mostra mais o nome do servidor, então um print da janela não expõe o destino. O destino aparece numa linha dentro da janela. No modo escuro, a barra de título também fica escura.
- **Backups do deploy:** o nome do arquivo usa o relógio de 24 horas, então os backups aparecem na ordem certa na pasta.
- **Modo escuro em todas as janelas:** Preferências, Analisador de boas práticas, importar tabelas e traduções, macros e as demais janelas abertas pelos menus também ficam escuras. Nos menus, os itens marcados aparecem num quadrado azul-escuro.
- **Expandir tudo e Recolher tudo:** dois botões novos na barra da árvore, ao lado dos botões de exibição (também em **Exibir**, Ctrl+Shift+→ e Ctrl+Shift+←).

## Instalação e atualização

1. Extraia o ZIP inteiro numa pasta nova e abra `TabularEditor2-Modificado\TabularEditor.exe`. Não é preciso instalar. Requer Windows com .NET Framework 4.8, que já vem no Windows 10 e 11.
2. Para atualizar, baixe o ZIP da edição nova e extraia por cima da pasta antiga, ou numa pasta nova. As configurações não ficam na pasta do programa, então nada se perde.
3. As configurações ficam em `%LocalAppData%\TabularEditor2-Modificado`.

Experimente primeiro numa cópia do modelo e, se o modelo estiver no Git, revise as diferenças antes de publicar.

## Abrir e salvar

- **Abrir pasta**, na barra de atalhos, abre um modelo salvo em pasta (a que contém `database.json`). **Arquivo > Abrir** abre também `.bim`, TMDL e `.pbit`; **Arquivo > Abrir > Do banco de dados…** conecta a um servidor.
- O título da janela mostra só o nome do modelo (o nome da pasta, para modelos em pasta) e o número da edição.
- Na primeira abertura de uma pasta, o Windows confere cada arquivo antes de liberar a leitura. Os arquivos são lidos em paralelo: num modelo com cerca de 1.100 arquivos, a primeira abertura leva uns 5 segundos.
- **Alterações feitas fora do editor:** o editor acompanha os arquivos do modelo aberto (`database.json` e as pastas `tables`, `relationships`, `perspectives`, `cultures`, `dataSources`, `expressions`, `functions` e `roles`). Se algo mudar no disco, um aviso mostra o que entrou, mudou ou saiu. Antes de salvar, o editor confere de novo. **Manter edição** cancela a gravação quando há conflito, e **Recarregar** descarta as alterações locais depois de confirmar. Não há mesclagem automática. Outros arquivos da pasta, como anotações ou configurações do VS Code, não geram aviso.
- **Relacionamentos:** ao salvar em pasta, os arquivos de `relationships` ficam intactos quando só mudaria a ordem das propriedades ou a formatação. Ao editar um relacionamento, a ordem dos campos existentes é mantida.
- Nomes de arquivo com espaço no fim (inclusive `%20`) mantêm a grafia ao salvar.

## Árvore do modelo

- **Pesquisa:** digite ao lado da lupa ou pressione **Ctrl+Shift+F**. A pesquisa aceita nomes com ou sem acentos, espaços, hífens e sublinhados: `MetaSemana` encontra `Meta Semana` e `Meta_Semana`. O seletor de tipos começa com todos marcados; clique em **Tudo** para desmarcar ou marcar o conjunto e escolha vários tipos sem fechar o menu. **Fórmulas DAX** inclui o texto das expressões; marcada sozinha, pesquisa só o código DAX. **Enter** ou **↓** vai ao primeiro resultado; **×** ou **Esc** limpa. **Ctrl+K** abre a pesquisa em janela, com seleção múltipla.
- **Grupos de tabelas:** com algum grupo definido, a pasta **Tabelas** mostra uma pasta azul por grupo e **Sem grupo** por último. Arraste tabelas para mudar de grupo (Ctrl+Z desfaz). O botão de pasta azul na barra da árvore e **Exibir > Grupos de tabelas** mostram ou ocultam os grupos. Os grupos usam a anotação `TabularEditor_TableGroup`, a mesma do Tabular Editor 3. A aba **Grupos** permite agrupar as tabelas selecionadas, renomear, desagrupar e revisar sugestões.
- **Colunas:** clique com o botão direito na linha dos títulos (**Ctrl+F1** se estiverem ocultos) e marque **Pai**, **Tipo**, **Formato**, **Tipo de dados**, **Origem** ou **Descrição**. **Restaurar padrão** volta à exibição inicial.
- **Ordenar:** clique num título de coluna. O primeiro clique ordena em ordem crescente, o segundo em decrescente e o terceiro volta à ordem original. A ordem é só visual. Para trocar a ordem padrão entre alfabética e a do modelo, use **Exibir > Ordem alfabética** ou **Ctrl+F2**.
- **Ícones:** pastas âmbar, tabelas com grade azul, partições em camadas violeta. O **+ azul** marca medidas, tabelas e relacionamentos novos desde a abertura ou o último salvamento. Um ponto amarelo indica medida alterada, ainda não validada pelo servidor; ele some quando a fórmula volta ao texto salvo. Um ponto vermelho indica erro informado pelo servidor.
- **Expandir tudo** e **Recolher tudo** ficam na barra da árvore, depois dos botões de exibição.
- **Perspectiva** e **Tradução** são dois botões na barra da árvore e só aparecem quando o modelo tem perspectivas ou traduções.
- Quando visível, **Partições** fica logo abaixo do nome da tabela.

## Editar DAX

- **Sugestões:** digite parte do nome de uma medida, com ou sem `[`, ou `'Vendas'[` para procurar na tabela Vendas. Variáveis declaradas com `VAR` aparecem primeiro. **Ctrl+Espaço** abre a lista; setas, **Tab** ou **Enter** inserem; **Esc** fecha. Se a palavra já estiver completa, Enter só quebra a linha. Ao digitar `CALCULATE(`, aparecem os parâmetros e o argumento atual.
- **Formatar DAX:** **F6** e **Ctrl+F6** (linhas curtas) formatam no próprio computador, sem enviar a fórmula para a internet. O estilo segue o do DAX Formatter. Comentários, textos e números ficam como estavam. Se a fórmula tiver erro de sintaxe, ou se a formatação fosse mudar o código, nada é alterado e a barra de status explica o motivo.
- **Verificação local:** sublinha referências que não existem (como `dCalendario[Data]`), expressões vazias, delimitadores errados, operadores incompletos e valores lado a lado sem operador. Clique no alerta da barra para ir ao ponto. Comentários `/* */` dentro de outro comentário são aceitos, como no servidor. A verificação não executa a fórmula: o servidor continua responsável por validar tipos e contexto.
- **Aviso de comparação com coluna:** indica comparações que usam uma coluna direto quando se espera um único valor. Veja se a regra pede `SELECTEDVALUE`, `MAX` ou outra agregação. O aviso não impede o deploy.
- **Navegar:** **Ctrl+clique** ou **F12** numa medida abre a definição; **Alt+←** e **Alt+→** percorrem o histórico. **Alt+F12** mostra a medida numa janela de prévia, sem sair de onde você está.
- Arrastar tabelas ou colunas da árvore usa nomes simples, como `fContasRecebidas[valorpago]`. Nomes com espaços ou caracteres especiais continuam entre aspas simples.
- O editor colore também o Power Query (M) das partições e expressões compartilhadas.

## Revisar o modelo

Abaixo do editor ficam as abas:

- **Propriedades**, com pesquisa: digite parte do nome em português ou inglês, como **formato** ou **sort by**.
- **Dependências**, nos dois sentidos. **Fixar** mantém a origem enquanto você navega, **Indiretas** percorre outros níveis e o duplo clique navega até o objeto.
- **Relações**: cardinalidade, direção e situação. **Medidas que usam** procura USERELATIONSHIP e CROSSFILTER com as duas colunas.
- **Alterações**: compara com a abertura ou o último salvamento. O duplo clique mostra o antes e o depois. **Revisar ao salvar** pede confirmação ao salvar.
- **Problemas DAX**: uma linha por medida com problema. **Ir até a medida**, **Verificar agora** e **Copiar lista** (para colar numa planilha).

No menu **Revisar**:

- **Localizar e substituir** mostra uma prévia por propriedade antes de aplicar. Expressões com alerta e consultas M começam desmarcadas.
- **Diagnóstico do modelo** reúne os alertas DAX, de organização e de relacionamentos, e pode incluir as regras do Analisador de boas práticas.
- **Comparar modelos** compara o modelo aberto com um `.bim` ou uma pasta. Você marca só as linhas que quer trazer. Os arquivos de referência não são alterados, e Ctrl+Z desfaz o lote. A **Matriz de todos** compara vários modelos de uma vez e exporta CSV.
- **Exportar dicionário de medidas (Excel)**, também em **Ferramentas**, gera uma planilha com tabela, medida, pasta, fórmula, formato, descrição, se está oculta, o que cada medida usa e quem a usa. Não precisa ter o Excel instalado.
- Ao **excluir**, o editor mostra as referências diretas e indiretas e explica quando um objeto não pode ser excluído.

## Criar e mover objetos

- **Novo relacionamento** (**Relações** ou **Revisar**): escolha as tabelas e as colunas, confira a cardinalidade e o sentido do filtro e clique em **Criar relacionamento**. O editor avisa sobre tipos diferentes e bloqueia relacionamentos repetidos. Ctrl+Z desfaz.
- **Criar colunas de CREATE TABLE** (**Revisar** ou botão direito numa tabela): cole um comando `CREATE TABLE`, confira nomes, tipos e formatos e clique em **Criar colunas**. Só cria a estrutura; não executa SQL nem carrega dados.
- **Mover medidas:** selecione as medidas com Ctrl ou Shift, use **Mover medidas…** e escolha a tabela. Colisões de nome e referências qualificadas, como `'Vendas'[Lucro]`, são recusadas. Ctrl+Z desfaz o lote.

## Deploy

1. Clique em **Deploy** (ou **Modelo > Deploy…**). Se a verificação local encontrar medidas com problema, um aviso mostra quantas são. **Continuar deploy** segue em frente; **Ver medidas** volta ao editor com a lista aberta. O deploy nunca é bloqueado.
2. No assistente, escolha o servidor, o banco e o que enviar. A janela pede a senha que falta em cada conexão enviada.
3. Antes de enviar, a **Revisão antes do deploy** lista o que muda no servidor: **Novo no servidor**, **Alterado**, **Renomeado**, **Movido** e, em vermelho, **Sai do servidor**. Duplo clique ou **Ver diferenças** compara lado a lado. **Cancelar** desiste sem enviar nada. Para um banco novo, essa janela não aparece.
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

## Tema e script inicial

**Modo escuro** e **Modo claro** ficam ao lado de **Deploy** (ou em **Exibir**). A aba **C# Script** começa com um exemplo que, se executado com **F5**, **substitui as descrições de todas as medidas** pelas fórmulas. Ele só roda quando você pede.

## Sobre esta compilação

Compilação independente do [Tabular Editor 2.29.0](https://github.com/TabularEditor/TabularEditor/releases/tag/2.29.0), revisão 5b057de, sem assinatura digital. Na primeira vez, o Windows pode mostrar *O Windows protegeu o computador*: clique em **Mais informações → Executar assim mesmo**. Os recursos incorporados, as bibliotecas e as licenças vêm da distribuição portátil oficial.
