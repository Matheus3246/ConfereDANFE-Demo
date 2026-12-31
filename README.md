# ConfereDANFE

O ConfereDANFE é um programa para Windows que compara o XML da NF-e com o DANFE em PDF e aponta os valores impressos errados.
Foi feito para quem desenvolve ou mantém sistemas que emitem NF-e, com ACBr ou com relatório próprio.

A partir de 01/03/2027, o "VALOR TOTAL DA NOTA" do DANFE tem que ser igual ao `vNFTot` do XML, que já inclui IBS, CBS e Imposto
Seletivo (NT 2026.010 v1.10, item 4.11). Se o gerador do DANFE continuar usando o `vNF`, a nota é autorizada do mesmo jeito e o
PDF sai com o valor sem esses tributos. A SEFAZ não recebe o PDF, então nenhuma rejeição avisa do erro.

![Relatório do ConfereDANFE: a nota 1.001 deveria mostrar R$ 110,50, mas o DANFE imprimiu R$ 100,00](imagens/relatorio.png)

[Baixar a demonstração](../../releases/latest) (Windows 10 ou 11, 64 bits, não precisa instalar)

## O que é conferido

- o valor total da nota;
- CBS, IBS da UF, IBS do município e Imposto Seletivo, no quadro TOTAL DO IBS / CBS / IS;
- IBS e CBS monofásicos, inclusive por retenção;
- o valor no resumo do canhoto, quando o DANFE imprime esse resumo.

O relatório mostra, para cada divergência, o valor do XML, o valor impresso, a diferença e um recorte do PDF com o campo marcado.
Quando dá para saber de onde veio o valor errado do total, ele diz: foi impresso o `vNF`, foi impresso o total dos produtos ou os
tributos foram somados duas vezes.

O valor é lido dentro da célula do próprio campo. Se é identificado que o DANFE tem 110,50 na fatura e 100,00 no total, o programa aponta o erro.

O XML e o PDF são casados pela chave de acesso impressa no DANFE, inclusive com CNPJ alfanumérico. O DANFE pode ser retrato ou
paisagem, ter várias páginas e ter o canhoto na lateral.

As notas de homologação já são conferidas pela regra de 2027. Nas de produção emitidas antes de 01/03/2027, o total impresso pode
ser o `vNF` ou o `vNFTot`. Se essa data mudar, é só trocá-la no arquivo `inicio-da-cobranca.txt`.

O programa funciona sem internet e não envia nenhum arquivo.

## Um caso no ACBr

A demonstração traz DANFEs gerados pelo ACBr FPDF em duas revisões, com o resumo do canhoto ativado, a partir do mesmo XML de
teste (`vNF` de R$ 100,00 e `vNFTot` de R$ 110,50). Na r49873, o total e o canhoto saem com R$ 100,00. Na r49881, a mais recente em 19/12/2026, o total já sai
com R$ 110,50, mas o canhoto ainda mostra R$ 100,00. O ConfereDANFE aponta os dois.

No dia 23 desse mês de dezembro, a leitura foi testada com 316 PDFs gerados com ACBr (Fortes e FPDF), FastReport .NET, sped-da,
Zeus e wmixvideo, entre outros. Nenhum total errado foi aprovado.

## Como testar

1. Baixe o ZIP, abra as Propriedades dele, marque "Desbloquear" e clique em OK. Depois extraia tudo.
2. Arraste a pasta `exemplos\1-antes-da-atualizacao` para cima do `ConfereDANFE.bat`. O relatório abre no navegador com três notas
   erradas. Depois faça o mesmo com `exemplos\2-depois-da-atualizacao`, que tem as mesmas notas corrigidas.

Os DANFEs do ACBr estão nas pastas 3 e 4. Para testar uma nota sua, arraste o `.xml` e o `.pdf` juntos para cima do
`ConfereDANFE.bat`.

## Versão completa

A demonstração faz as mesmas conferências da versão completa. As diferenças são estas:

| | Demonstração | Completa |
|---|---|---|
| Notas por execução | até 3 | sem limite |
| Relatório HTML com recortes | sim | sim |
| CSV para o Excel e JSON | não | sim |
| Comparação com a execução anterior | não | sim |
| Linha de comando com códigos de saída, para uso em CI | não | sim |

A comparação serve para atualizar o ACBr ou o seu relatório com segurança. Confira a pasta de homologação, atualize, gere os PDFs
de novo e confira outra vez: o relatório lista as notas que foram corrigidas e as que pioraram.

Hoje, em um lote de 200 notas de teste, 50 delas com o total errado de propósito, o programa achou as 50 em 45 segundos, já com o
relatório e os recortes.

O ConfereDANFE também é um dos 11 módulos do ConsertaFiscal, meu programa maior, que confere NF-e, NFC-e, CT-e, BP-e, NFCom, NF3e
e NFS-e nacional. Lá ele é a opção `--danfe`.

## Limites

O ConfereDANFE confere só NF-e modelo 55, com um PDF por nota. NFC-e e DANFE simplificado ficam de fora, e PDF escaneado sai como
"Inconclusivo". Ele não consulta a SEFAZ, não é certificado por órgão público e não tem ligação com o Projeto ACBr.
