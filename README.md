# Tabular Editor 2 · Edição local (em português)

Versão pronta para usar do [Tabular Editor 2.29.0](https://github.com/TabularEditor/TabularEditor), com a interface em português e recursos extras para quem edita modelos semânticos do Power BI e do Analysis Services.

É um projeto independente, sem vínculo com os autores do Tabular Editor.

![Janela principal](Janela.png)

## Como baixar e abrir

1. Clique em **Code → Download ZIP** nesta página, ou baixe o ZIP em **Releases**, à direita.
2. No Windows, clique com o botão direito no ZIP baixado, **Propriedades**, marque **Desbloquear** e clique em **OK**.
3. Extraia **a pasta inteira** em um lugar seu, por exemplo `Documentos\TabularEditor2-Modificado`.
4. Abra `TabularEditor2-Modificado\TabularEditor.exe`. Não é preciso instalar.

Requer Windows com .NET Framework 4.8, que já vem no Windows 10 e 11.

O programa não tem assinatura digital. Na primeira vez, o Windows pode mostrar *O Windows protegeu o computador*. Clique em **Mais informações → Executar assim mesmo**.

As configurações desta edição ficam numa pasta própria (`%LocalAppData%\TabularEditor2-Modificado`). Na primeira abertura, as preferências do Tabular Editor 2 oficial, se houver, são copiadas para lá. Os dois programas podem conviver na mesma máquina.

## Como atualizar

A partir da edição 33, o programa pode avisar ao abrir quando há uma edição nova nesta página: na primeira abertura ele pergunta se você quer esse aviso, e dá para mudar depois em **Arquivo > Preferências**. Para atualizar, baixe o ZIP novo em **Releases** e extraia por cima da pasta antiga. As configurações não se perdem.

Quem está na edição 32 ou anterior não recebe o aviso: baixe a edição nova uma vez, manualmente.

## O que esta edição tem a mais

- **Interface em português**, inclusive mensagens, propriedades e textos de ajuda, com modo claro e escuro.
- **Revisão antes do deploy:** mostra o que vai entrar, mudar e sair do servidor antes de enviar, com comparação lado a lado.
- **Aviso de medidas com problema** antes do deploy, sem bloquear o envio, e a aba **Problemas DAX** com a lista das medidas.
- **Formatar DAX (F6) no próprio computador.** A fórmula não é enviada para nenhum site.
- **Grupos de tabelas na árvore**, compatíveis com o Tabular Editor 3, com botão para mostrar ou ocultar.
- **Sugestões DAX** enquanto você digita: medidas, colunas, tabelas, variáveis e os parâmetros das funções.
- **Editor de DAX como no VS Code:** vários cursores (**Ctrl+Alt+↑/↓**), renomear variável em todos os usos (**Ctrl+R**), variável sem uso em cinza e sugestões de trechos mais simples.
- **Pesquisa** por nome, tabela, pasta ou fórmula, com ou sem acentos (**Ctrl+K**).
- **Mover medidas** em lote entre tabelas, com desfazer.
- **Processar tabelas** de um banco do Analysis Services, com opção de cancelar no meio.
- **Dicionário de medidas em Excel** (**Ferramentas**).
- **Comparar modelos**, **Localizar e substituir** com prévia, **Diagnóstico do modelo** e as abas **Dependências**, **Relações** e **Alterações**, que compara com o último commit quando o modelo está no Git.
- **Boas práticas da Microsoft em português:** 71 regras prontas no Analisador, com a explicação de cada uma.
- **Consultas no servidor:** consulta DAX, dados de uma tabela, valores de uma coluna, teste de uma medida antes do deploy e tamanho de cada tabela e coluna.
- **Diagrama dos relacionamentos** no estilo do Tabular Editor 3, que pode ser salvo como imagem ou impresso.
- **Ferramentas do modelo:** copiar permissões entre regras de segurança (RLS e OLS), grupos de cálculo numa janela só, seletor de medidas e prévia do script C# com a opção de desfazer tudo.
- **Senha da conexão** guardada de forma criptografada pela sua conta do Windows, se você quiser.

O passo a passo de cada recurso está no **[Guia de uso](GUIA.md)**.

## Antes de usar em um modelo de verdade

- Experimente primeiro em uma cópia do modelo.
- Se o modelo estiver no Git, revise as diferenças antes de publicar.
- No deploy, confira o servidor, o banco e a lista de mudanças antes de confirmar.

## Licença

O Tabular Editor 2 é distribuído sob a [licença MIT](LICENSE), © Tabular Editor ApS. As licenças das bibliotecas incluídas estão na pasta do programa (`license-*.txt` e `TabularEditor-license.rtf`). As regras de boas práticas embutidas foram traduzidas do repositório [Analysis-Services](https://github.com/microsoft/Analysis-Services/tree/master/BestPracticeRules) da Microsoft, também sob a licença MIT (`license-BPARules.txt`).
