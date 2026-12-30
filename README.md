# ConfereDANFE – demonstração

Confere o XML da NF-e contra o DANFE em PDF gerado pelo seu sistema e mostra, com recorte do próprio PDF, quando o
"VALOR TOTAL DA NOTA" não bate com o vNFTot (NT 2026.010 v1.10, item 4.11). Confere também o quadro TOTAL DO IBS / CBS / IS
e o resumo do canhoto.

Roda 100% no seu computador. Nenhuma nota é enviada para fora.

## Baixar

**[Baixar a versão mais recente](../../releases/latest)** (Windows 10 ou 11, 64 bits). Não precisa instalar nada.

## Teste em 30 segundos

1. Clique com o botão direito no ZIP > Propriedades > marque "Desbloquear" > OK. Depois extraia o ZIP inteiro.
2. Arraste a pasta `exemplos\1-antes-da-atualizacao` sobre o `ConfereDANFE.bat`. O relatório abre no navegador com as
   divergências destacadas.
3. Arraste `exemplos\2-depois-da-atualizacao`: são as mesmas notas, corrigidas.

Para ver sem rodar nada, abra `relatorio-de-exemplo\relatorio.html`. Os exemplos são sintéticos, sem valor fiscal.

Para testar com uma nota sua, arraste um `.xml` e o `.pdf` do DANFE correspondente juntos sobre o `ConfereDANFE.bat`.

## Limites da demonstração

- Até 3 pares XML/PDF por execução.
- Sem exportação CSV/JSON e sem comparação com a execução anterior.

A versão completa não tem esses limites e inclui linha de comando com códigos de saída para integração contínua.

## Sobre este repositório

Este repositório serve só para distribuir a demonstração. O código-fonte do ConfereDANFE não é publicado. Os componentes de
terceiros e as licenças deles estão no ZIP, em `TERCEIROS.txt` e `licencas-terceiros`.

Ferramenta independente de conferência técnica. Não é homologada nem certificada por órgão público e não substitui a validação
da SEFAZ.
