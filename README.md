<p align="center">
  <img src="assets/logo.png" alt="Prova Certa — Tecnologia livre para avaliar" width="380">
</p>

# Prova Certa

**Tecnologia livre para avaliar.**

O Prova Certa é um aplicativo web livre para auxiliar professores na correção de avaliações objetivas. Ele reconhece as marcações de um cartão-resposta por processamento de imagens no próprio navegador, identifica cartões personalizados por QR Code e calcula notas de acordo com gabaritos configuráveis.

**Versão:** 2.0 · **Idioma:** português (Brasil)

## Funcionalidades

- Cartão-resposta padronizado para avaliações de 1 a 20 questões, com alternativas A a E.
- Cadastro de turmas, estudantes, avaliações, disciplinas e versões de gabarito.
- Definição de nota máxima, pesos e tratamento de questões anuladas.
- Geração de cartões-resposta personalizados em PDF, com identificação por QR Code.
- Leitura de fotografias dos cartões, reconhecimento óptico das bolhas (OMR) e correção de perspectiva.
- Conferência humana de questões em branco, múltiplas ou duvidosas; ajuste de leituras e revisão de notas, com histórico.
- Consulta de nomes e turmas no Google Planilhas, em modo somente leitura, sem Apps Script.
- Exportação de resultados em CSV e backup/restauração dos dados em JSON.

## Como executar

O código-fonte está em [index.html](index.html). Não é necessário instalar aplicativos, extensões, servidores ou bibliotecas adicionais.

1. Baixe o arquivo HTML ou clone o repositório.
2. Abra o arquivo em um navegador atualizado.
3. No celular, prefira o navegador completo a um visualizador de arquivos. Também é possível hospedar o aplicativo em um endereço HTTPS (por exemplo, GitHub Pages).
4. Se a captura direta de imagens não estiver disponível, fotografe o cartão separadamente e importe o arquivo no aplicativo.

O processamento de imagens, a geração de PDFs e o cálculo de notas acontecem no dispositivo. A consulta opcional ao Google Planilhas precisa de conexão à internet. Quando hospedado na web, o carregamento inicial da página também depende da conexão.

## Guia rápido

1. Em **Estudantes**, cadastre ou importe os nomes e turmas.
2. Em **Avaliações**, crie uma prova, defina a quantidade de questões, o valor máximo e o gabarito de cada versão.
3. Em **Cartões**, selecione a avaliação, a turma e os estudantes e gere os cartões personalizados.
4. Imprima os cartões em escala de 100%, sem cortar os marcadores.
5. Em **Corrigir**, fotografe ou importe uma ficha por vez, mantendo os quatro marcadores externos e o marcador de orientação visíveis.
6. Confira a identificação e a leitura de todas as questões, corrija possíveis ambiguidades e confirme a nota.
7. Em **Resultados**, consulte, revise ou exporte os registros.
8. Em **Ajustes**, faça periodicamente um backup JSON.

### Sincronização de estudantes com Google Planilhas

Crie uma planilha com uma aba chamada `CADASTRO`, contendo os cabeçalhos `Nome` e `Turma` na primeira linha (colunas A e B). Outras abas podem reunir cada turma separadamente, desde que a aba CADASTRO consolide as informações.

Exemplo exclusivamente fictício:

| Nome | Turma |
| --- | --- |
| Alice Monteiro Duarte | X |
| Felipe Barbosa Nunes | Y |
| Lara Mendes Freitas | Z |

Se houver autorização institucional, disponibilize **somente os dados necessários** por meio de um link de leitura acessível sem autenticação, compatível com a consulta do aplicativo. Em **Ajustes > Google Planilhas**, cole o link, clique em **Salvar e consultar** e confira o resumo da sincronização.

O aplicativo consulta o cadastro, mas não envia notas à planilha nem altera seu conteúdo. O acesso a planilhas privadas com login/OAuth não está implementado. Se não for possível disponibilizar o cadastro com segurança, utilize a importação CSV local.

## Funcionamento técnico

```mermaid
flowchart TD
    A[Cadastro de estudantes] --> C[Configuração da avaliação]
    B[Google Planilhas ou CSV] --> A
    C --> D[Geração de cartões PDF]
    D --> E[Fotografia ou importação]
    E --> F[Localização dos marcadores e homografia]
    F --> G[Leitura das bolhas e do QR Code]
    G --> H[Conferência humana e cálculo de nota]
    H --> I[Armazenamento local e histórico]
    I --> J[CSV de resultados e backup JSON]
```

O aplicativo utiliza HTML, CSS e JavaScript em um único arquivo autônomo, com recursos necessários à execução incorporados. A leitura OMR localiza os marcadores do cartão, retifica a perspectiva por homografia e mede o preenchimento das bolhas em posições conhecidas. O QR Code auxilia a associação entre estudante, avaliação e versão.

Os dados são armazenados localmente no navegador, preferencialmente em IndexedDB, com alternativas de armazenamento local ou sessão temporária quando necessário. O indicador de armazenamento no aplicativo informa a situação. Não há um banco central de notas nem sincronização automática dessas notas entre aparelhos.

## Documentação e cartões

- [Manual do usuário (PDF)](docs/Manual_do_Usuario_Prova_Certa.pdf): guia ilustrado de uso, com capturas de telas e instruções numeradas.
- [Manual técnico e operacional (PDF)](docs/Manual_Tecnico_Prova_Certa.pdf): instruções de uso, arquitetura, algoritmos, geometria, calibração, privacidade e testes.
- [Projeto LaTeX editável do manual (ZIP)](docs/Manual_Tecnico_Prova_Certa_LaTeX.zip).
- [Especificação geométrica do cartão (JSON)](Prova_Certa_geometria.json).
- [Cartão-resposta padrão A5 (PDF)](cartoes/Cartao_Resposta_20_Questoes_Codigo_A5.pdf).
- [Cartão-resposta padrão A4 — duas cópias (PDF)](cartoes/Cartao_Resposta_20_Questoes_Codigo_A4_2_Copias.pdf).

- [Cadastro CSV fictício](exemplos/estudantes.csv) para testar a importação.
- [Cartão preenchido de exemplo](exemplos/cartao_teste_preenchido.png) para testar a leitura (dados fictícios; configure a avaliação correspondente ou selecione os vínculos manualmente).

Os cartões padrão têm espaço reservado ao QR Code, mas sem código personalizado. O próprio aplicativo gera a versão individual de cada estudante. A geometria do cartão deve ser preservada para a leitura automática funcionar.

## Validação e limitações

O reconhecimento foi verificado durante o desenvolvimento com imagens sintéticas e casos simulados. Ainda é importante realizar testes em navegadores e celulares reais, com cartões impressos, diferentes iluminações, câmeras e tipos de preenchimento, antes de usar o sistema em avaliações oficiais.

- O aplicativo não lê respostas dissertativas ou nomes escritos à mão.
- Bolhas incompletas, rasuras, marcações duplas, reflexos, papel dobrado ou fotos desfocadas podem demandar revisão.
- O reconhecimento do QR Code não é autenticação nem garantia de anonimato.
- Os dados locais podem ser perdidos ao limpar o armazenamento do navegador, trocar de dispositivo ou alterar a origem hospedada. Exporte um backup antes de mudanças de ambiente.
- Confira sempre as leituras e notas. O aplicativo auxilia a avaliação, mas não substitui o julgamento pedagógico.

## Privacidade

Não envie ao repositório público listas reais de estudantes, notas, registros CSV, backups JSON com dados pessoais, imagens de cartões preenchidos por estudantes reais, links privados, credenciais ou outros dados institucionais. Para demonstrações, utilize apenas registros fictícios.

## Contribuições

Sugestões, relatos de problemas e propostas de melhoria são bem-vindos. Ao abrir uma issue, informe a versão do aplicativo, o navegador/dispositivo, os passos para reproduzir o problema e o comportamento esperado. Se uma imagem for necessária, utilize exemplos fictícios.

Ao modificar o mecanismo OMR, preserve a geometria publicada ou atualize conjuntamente o gerador de cartões, a especificação JSON e a leitura de imagens. Teste as alterações com marcações normais, brancas, múltiplas e ambíguas.

## Licenciamento

- **Código-fonte:** MIT.
- **Documentação, cartões-resposta e identidade visual:** Creative Commons Atribuição 4.0 Internacional (CC BY 4.0).

As condições de atribuição, uso e distribuição estão descritas no arquivo [LICENSE](LICENSE). As licenças não abrangem dados pessoais de estudantes.

## Autoria

Leonardo Alencastro Vanin Dutra de Souza.

Projeto educacional voltado ao desenvolvimento e compartilhamento de tecnologias livres para a prática docente.
