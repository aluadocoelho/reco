<p align="center"><a href="https://github.com/aluadocoelho/reco/releases/latest"><img src="imagens/capa.webp" alt="Reco, com uma foto de praia inteira no meio dos blocos de um disco" width="100%"></a></p>

<h3 align="center">Traz de volta arquivos de HDs e pendrives formatados ou esvaziados.</h3>

<p align="center">
  Para Windows. Ele lê o disco sem gravar nada nele, mostra o que ainda dá para salvar<br>
  e deixa você ver, ouvir e ler antes de escolher.
</p>

<p align="center">
  <a href="https://github.com/aluadocoelho/reco/releases/latest/download/Reco-Instalador.exe"><img src="imagens/botao-baixar.webp" alt="Baixar para Windows" height="60"></a>
  &nbsp;
  <a href="https://github.com/aluadocoelho/reco/releases"><img src="imagens/botao-versoes.webp" alt="Todas as versões" height="60"></a>
</p>

> [!WARNING]
> **Não instale o Reco no disco de onde você quer recuperar arquivos, e pare de usar esse disco agora.** Tudo o que é gravado nele pode cobrir o que sobrou, até o próprio instalador.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="imagens/video-parado.webp"><img src="imagens/video.webp" alt="Vídeo de 15 segundos, sem som: um disco formatado é lido bloco por bloco, uma foto volta inteira, e o Reco toca um vídeo, procura uma frase e mostra as fotos achadas" width="100%"></picture></p>

<p align="center"><sub>As telas são do programa de verdade, num disco pequeno de teste com arquivos inventados. Os blocos são desenho. Num HD inteiro, a leitura pode levar horas.</sub></p>

<h2><img src="imagens/faixa-faz.webp" alt="O que ele faz" width="100%"></h2>

| Toca antes de salvar | Procura dentro dos textos |
|:---:|:---:|
| <picture><source media="(prefers-color-scheme: dark)" srcset="imagens/tocar-escuro.webp"><img src="imagens/tocar-claro.webp" alt="Um vídeo de praia tocando na prévia do Reco"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="imagens/busca-escuro.webp"><img src="imagens/busca-claro.webp" alt="A busca por bolo de fubá, entre aspas, acha um caderno de receitas em Word"></picture> |
| Vídeo e música tocam ali mesmo, direto do disco. | Lembra de uma frase, mas não do nome? Escreva a frase. |
| **Mostra as fotos** | **Remonta as pastas antigas** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="imagens/fotos-escuro.webp"><img src="imagens/fotos-claro.webp" alt="Fotos achadas, em grade, cada uma com o seu estado"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="imagens/pastas-escuro.webp"><img src="imagens/pastas-claro.webp" alt="A árvore das pastas antigas ao lado da lista de arquivos"></picture> |
| Em lista ou em grade, e a escolhida em tamanho grande. | Quando o índice do disco sobreviveu, nome, pasta e data voltam junto. |

**E também:**

- **Pausa e continua:** feche o programa e siga outro dia, de onde parou.
- **Muitos tipos de arquivo:** documentos, PDFs, planilhas, fotos, vídeos, músicas, compactados, projetos de design, 3D e código.
- **Protege o disco:** ele se recusa a salvar no mesmo disco em que está procurando.

<h2><img src="imagens/faixa-estado.webp" alt="Dá para confiar no arquivo?" width="100%"></h2>

Achar um arquivo não quer dizer que ele esteja bom. O Reco diz o que sabe de cada um:

| Estado | O que quer dizer |
|---|---|
| <img src="imagens/estado-inteiro.svg" alt="" width="12"> **Inteiro** | A conferência interna do arquivo bateu. |
| <img src="imagens/estado-parece.svg" alt="" width="12"> **Parece bom** | A estrutura fecha, mas esse formato não permite ter certeza. |
| <img src="imagens/estado-danificado.svg" alt="" width="12"> **Danificado** | Falta uma parte. Se deu para ler o texto, ele sai também em `.txt`. |
| <img src="imagens/estado-conferir.svg" alt="" width="12"> **Não conferido** | Ainda não foi aberto. Clique nele para conferir. |
| <img src="imagens/estado-perdido.svg" alt="" width="12"> **Perdido** | Só sobrou o nome. O conteúdo foi coberto por outros dados. |

<h2><img src="imagens/faixa-use.webp" alt="Como usar" width="100%"></h2>

1. [Baixe o instalador](https://github.com/aluadocoelho/reco/releases/latest/download/Reco-Instalador.exe) e instale num disco diferente do que perdeu os arquivos.
2. Abra o Reco, escolha o disco e clique em **Vasculhar este disco**.
3. Procure por nome, por pasta ou por palavras de dentro dos textos. Frase exata vai entre aspas.
4. Clique para ver a prévia, marque o que quer e salve em outro disco.

<h2><img src="imagens/faixa-limites.webp" alt="O que ele não consegue" width="100%"></h2>

- **Trazer de volta o que já foi coberto** por outros dados. Nenhum programa consegue.
- **Recuperar de SSD que já limpou os blocos apagados.** Muitos fazem isso sozinhos, logo depois de apagar.
- **Mostrar nomes e pastas de pendrive em FAT32 ou exFAT.** Neles, os arquivos são achados só pelo conteúdo.
- **Garantir arquivos muito espalhados pelo disco.** Sem o índice antigo, eles podem voltar quebrados.
- **Abrir o que o Windows tinha compactado ou criptografado** no disco.

> [!IMPORTANT]
> Se os arquivos forem muito importantes, ou se o disco fizer barulho estranho, desligue e procure um laboratório de recuperação. Insistir pode piorar.

<h2><img src="imagens/faixa-instalar.webp" alt="Antes de instalar" width="100%"></h2>

- **Windows de 64 bits.** Até agora, foi testado no Windows 11.
- **Ele pede administrador**, porque só assim o Windows deixa ler o disco direto.
- **O Windows pode dizer que não conhece o editor.** O instalador ainda não tem certificado digital pago. Para continuar, clique em **Mais informações** e em **Executar assim mesmo**.
- **A interface está só em português.**

Para tirar, use Aplicativos instalados, nas Configurações do Windows. As varreduras guardadas ficam no computador.

<h2><img src="imagens/faixa-privacidade.webp" alt="Privacidade" width="100%"></h2>

Nada sobre você ou os seus arquivos é enviado. A internet só é usada para procurar versão nova aqui no GitHub, e dá para desligar. Cada atualização é assinada, e o Reco confere a assinatura antes de instalar.

O andamento das varreduras, com nomes e textos do que foi achado, fica guardado só no seu computador.

<h2><img src="imagens/faixa-sobre.webp" alt="Sobre este repositório" width="100%"></h2>

Aqui ficam a apresentação e os instaladores. O código do Reco não é aberto.

Achou um problema ou teve uma ideia? Conte em [Issues](https://github.com/aluadocoelho/reco/issues). Diga a versão do Reco, a do Windows e o tipo do disco. A página é pública, então esconda nomes e fotos que não queira mostrar.

<details>
<summary>Créditos e licenças</summary>

- Interface feita com [Slint](https://slint.dev).
- As licenças de todas as peças usadas estão no arquivo `LICENCAS.txt`, na pasta do programa e na tela Sobre.
- Letra das imagens desta página: [Archivo](https://fonts.google.com/specimen/Archivo), da Omnibus-Type, com licença SIL Open Font.
- As ilustrações e os arquivos das capturas foram feitos para esta página.
- O nome vem de *Recollection*, lembrança em inglês.
- Windows é marca da Microsoft. O Reco é independente, sem ligação com ela.

</details>
