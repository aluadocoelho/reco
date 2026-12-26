# Reco

O Reco procura e recupera arquivos de HDs e pendrives que foram formatados ou esvaziados, no Windows.

**[Baixar o Reco](https://github.com/aluadocoelho/reco/releases/latest/download/Reco-Instalador.exe)**

> Não instale no disco de onde você quer recuperar arquivos. Gravar nele pode apagar o que sobrou.

## O que ele faz

- Lê o disco inteiro e mostra o que ainda dá para salvar, com o nome e a pasta antiga quando eles sobreviveram.
- Toca vídeo e música e mostra imagens, PDFs e textos antes de você salvar.
- Procura por palavras de dentro dos documentos.
- Diz o estado de cada arquivo: inteiro, parece bom, danificado ou perdido.
- Pausa e continua depois, de onde parou.

Ele só lê o disco em que procura. O que você recupera é salvo em outro disco.

## Antes de instalar

- É para Windows de 64 bits. Até agora foi testado no Windows 11.
- Ele pede administrador, porque só assim o Windows deixa ler o disco direto.
- O Windows pode avisar que não conhece o editor, porque o instalador ainda não tem certificado digital pago. Para continuar: **Mais informações**, depois **Executar assim mesmo**.

## O que ele não consegue

- Trazer de volta o que já foi coberto por outros dados.
- Recuperar de SSD que já limpou os blocos apagados, o que muitos fazem sozinhos.
- Mostrar nomes e pastas de pendrive em FAT32 ou exFAT. Neles, os arquivos são achados pelo conteúdo.

Nenhum programa garante a recuperação. Se os arquivos forem muito importantes, ou se o disco fizer barulho estranho, pare de usar e procure um laboratório.

## Privacidade e atualização

A internet só é usada para procurar versão nova aqui no GitHub, e dá para desligar. Nada sobre você ou seus arquivos é enviado. Cada atualização é assinada, e o Reco confere a assinatura antes de instalar.

## Licenças

As licenças das peças usadas estão em `LICENCAS.txt`, na pasta do programa e na tela Sobre. Interface feita com [Slint](https://slint.dev/).
