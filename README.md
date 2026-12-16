# Leitor de HDs · The Youth

Programa que lê as torres e os SSDs da The Youth e manda o resultado para o banco de dados da produtora. Da v5.5 em diante ele não escreve mais na planilha de controle: só a lê.
Nas torres ele **só lê**: não apaga, não move, não renomeia e não grava nada nelas.
Ele só grava fora da própria pasta quando alguém pede a cópia de arquivos para um SSD, e só nesse SSD.
E só muda arquivo de lugar quando alguém pede para arrumar a pasta de um pedido, só dentro dessa pasta, no SSD. Ele não apaga nada.
Na leitura de vários discos em sequência (o "mutirão" das versões até a v4.4) ele pode ejetar cada disco ao terminar de ler, o mesmo que ejetar pelo Finder: nada é gravado no disco.

Da v2.16 em diante ele também manda as leituras para o banco da produtora na nuvem, assinadas com a chave do robô; da v5.5 em diante, com a conta do Acervo de quem entrou no leitor (a chave do robô continua valendo até cada computador entrar).
Para isso ele só lê os arquivos das leituras, no próprio computador.

Da v3.0 em diante, na leitura feita à mão e na leitura em sequência, ele também abre o começo de alguns arquivos do disco (relatórios, listas de mídia, cabeçalhos dos vídeos, sons e fotos) para o catálogo. Continua só lendo: nada é gravado no disco lido.

Da v6.5 em diante, com o "ler sozinho" ligado e nenhum disco, o painel diz "Ligue as torres que quiser ler" (torre nova também é lida, não só relida).

Da v6.4 em diante, a torre lida e guardada que o leitor só reconhecia pelo nome do volume faz as miniaturas pelo código da leitura, em vez de ficar "conferindo se falta algo" para sempre.

Da v6.3 em diante, a leitura de uma torre só termina com as miniaturas de todos os vídeos, sequências e fotos dela: cada disco tem um estado só, e toda a janela diz o mesmo ("pode desligar" só com a lista, os metadados e as miniaturas prontos); a torre sem todas as miniaturas aparece em "Faltam ler". Saiu o "pular as miniaturas". Os detalhes de cada leitura dizem quantas miniaturas a torre tem, quantas foram feitas e quantas não abriram. Disco que para de responder ainda ligado não é mais tratado como defeito dos arquivos: a leitura fica por completar. Continua só lendo: nada é gravado nos discos lidos.

Da v6.2 em diante, a torre que faz as miniaturas sozinha aparece no cartão dela como ainda lendo ("Lendo · faltam as miniaturas", com a barra e quanto falta), e não mais como "Leitura em dia"; e nas etiquetas de número o número ficou bem maior, sem a linha embaixo, na letra Anton (SIL Open Font License 1.1), que vai dentro da página.

Da v6.1 em diante, cada disco ligado tem um estado só, e o verde é só do "Pronta: pode desligar". No alto da lista, um resumo diz o que pode desligar, o que ainda está trabalhando (com o tempo das miniaturas) e o que precisa de alguém. Enquanto as miniaturas são feitas, o cartão mostra a torre ainda lendo, com a barra e quanto falta. Em Configurar > Etiquetas, ele gera também a etiqueta com o número de cada disco, no modelo de cada tipo: a faixa larga para os HDs em case, o retângulo para LaCie, Seagate e HDs externos, e o selo redondo para os SSDs. É só uma página para imprimir: nada é gravado nos discos.

Da v6.0 em diante, uma ligada por torre resolve tudo: o leitor lê todos os discos ligados ao mesmo tempo (sem escolher quantos), e cada cartão termina em "Completa: pode desligar" quando a torre tem a lista, os metadados e as miniaturas. A leitura pode ser pausada e continua de onde parou, também depois de atualizar o leitor no meio dela. "Ler sozinho o que eu ligar" fica ligado entre uma abertura e outra, e torre que já está em dia não é relida só por ser ligada. O código escrito no campo do disco fica guardado. Há estimativa de tempo em cada etapa e por torre, e "Faltam ler" ganhou filtro por formato, ordem pela versão da leitura e o desenho do tipo de caixa do HD. As fotos RAW também ganham miniatura.

Da v5.20 em diante, o Windows reconhece com certeza as torres em exFAT já lidas no Mac (e o Mac, as lidas no Windows), sem pedir o código de novo; o quadro "Disco novo" não fica mais na tela para o disco que já está sendo lido ou já foi lido; o disco "na fila" não fica parado com vaga sobrando; e a torre que espera as miniaturas só é ejetada quando elas acabam.

Da v5.19 em diante, as miniaturas dos arquivos são feitas durante a leitura: depois de guardar a lista e os metadados, a torre fica ligada fazendo uma imagem bem pequena (160 por 90 pontos, só o quadro-chave do vídeo) de cada vídeo, sequência e foto, e só então é ejetada; o cartão mostra quanto falta e tem "pular as miniaturas". Várias torres fazem as suas ao mesmo tempo. Elas vão para o banco em folhas de contato (as de uma pasta juntas, até 100 por imagem), e o que está em sigilo continua só no computador. No Windows, "Faltam ler" abre só com as torres que ele consegue ler (exFAT); as de formato de Mac ficam num link à parte, e nos Macs as torres em exFAT levam "também no Windows".

Da v5.18 em diante, "Faltam ler" separa as torres pelo que falta na leitura mais nova de cada uma (nunca lida, sem a lista de arquivos, sem os metadados das mídias, metadados de antes da v5.10, leitura cortada), com a lista vinda do banco de dados; a data passa a ser um filtro a mais. O cartão do disco ligado diz se a leitura está em dia, e "Ler todos" lê primeiro as desatualizadas. Os cartões de Ler discos somem sozinhos com o tempo, também os que têm aviso ou erro; só fica o que se perderia.

Da v5.17 em diante, a tela Ler discos é uma lista só: cada disco ligado aparece uma vez, num cartão, com o que está acontecendo com ele. Há um botão só para ler ("Ler todos", ou "Ler os marcados" quando há disco marcado) e a chave "ler sozinho o que eu ligar", que é a antiga leitura em sequência. O X de cada cartão tira da tela a leitura que já acabou, e os discos já lidos e desligados somem sozinhos depois de 2 minutos; a leitura continua guardada e aparece no Histórico. O resultado de cada leitura é uma linha, com o resto em "detalhes".

Da v5.16 em diante, "Procurar e copiar" se chama Collect: a tela começa pelas pastas de todas as torres, em colunas lado a lado, sem precisar ligar nenhuma (com a conta do Acervo, aparecem também as torres que o computador nunca leu, pelo banco de dados). Há filtros por job, ano, torres ligadas e sem mídia derivada, e uma barra fixa diz quanto está marcado e de que torres sai. O pedido por texto fica recolhido. Arquivo de nome repetido não é mais escolhido pelo leitor: os candidatos aparecem lado a lado, com miniatura, e só vai o que a pessoa apontar. Os jobs das pastas podem ser anotados sem a torre ligada, com um palpite do job e do ano (sem ano: S/A).

Da v5.15 em diante, a leitura pedida (à mão ou em sequência) roda sempre na velocidade máxima, mesmo com uma torre sendo lida sozinha ao mesmo tempo; as duas formas de ler dividem as vagas, e quantos discos ao mesmo tempo (de 1 a 8) é escolhido ao lado dos botões. O código do disco pode ser dado durante a leitura, e o job de cada pasta pode ser anotado para o Acervo. Ejetar confere que o disco saiu mesmo. Continua só lendo.

Da v5.14 em diante, ler e ler em sequência ficam juntos: "Ler todas em sequência" começa com um clique, sem número inicial, e lê as torres reconhecidas já ligadas e cada torre ligada depois; a torre desconhecida é lida com o código provisório e numerada depois, sem reler. O disco ligado no meio de uma leitura entra nela. A janela mostra as torres que faltam ler desde o começo da releitura, na ordem escolhida. No Mac, a torre conhecida é ejetada sozinha depois de lida. Continua só lendo: ejetar não grava nada no disco.

Da v5.13 em diante, a torre sem número escrito pode ser identificada e lida: "Identificar / ler sem número" mostra os dados do disco e as torres parecidas do banco de dados, e a torre é lida com um código provisório (SN- e o começo do ID do volume). Depois, "Dar número" troca o provisório pelo código da etiqueta, sem reler. Continua só lendo: nada é escrito, renomeado ou apagado nos discos lidos.

Da v5.12 em diante, em Procurar e copiar, o campo "Onde procurar" aceita torres, pastas e jobs (pelo número ou pelo nome do filme). As pastas de cada job vêm do Acervo, e a janela mostra cada uma, com caixinhas, antes de procurar. Continua só lendo.

Da v5.11 em diante, o disco tem também a identidade do aparelho (número de série, modelo e capacidade), além do volume: um SSD ou HD formatado, com o mesmo nome, volta com o código dele. A série de uma caixa ou dock, vista em mais de um disco, nunca serve para reconhecer. O Histórico mostra quando o disco ganhou um volume novo. Continua só lendo: nada é gravado nos discos lidos.

Da v5.10 em diante, a leitura guarda, de cada mídia, o que o próprio arquivo diz de onde ele veio: o programa ou o aparelho que o gravou, o rolo, o nome do clipe escrito dentro dele e a data de criação. É o que o banco de dados vai usar, mais adiante, para separar o original de câmera das cópias de trabalho (transcodes e proxies). Dos projetos de edição (bins do Avid, AAF, DaVinci, After Effects, Nuke, OpenTimelineIO) fica só a lista dos nomes das mídias que eles citam; o arquivo do projeto não sai do disco. Nome de pessoa e lugar não são guardados. Disco de formato Mac (APFS, HFS+) não é mais lido no Windows, onde as datas e alguns nomes dos arquivos saem diferentes dos do Mac: o leitor avisa e pede para ler num Mac. Continua só lendo: nada é gravado nos discos lidos, e o leitor não apaga nada.

Da v5.9 em diante, os metadados de cada mídia (duração, timecode, fps, resolução, codec, áudio) vão para o banco de dados e aparecem no Acervo, na ficha de cada arquivo, a partir das leituras já feitas, sem religar as torres.

Da v5.8 em diante, o leitor faz uma miniatura de cada vídeo, de cada sequência de imagens e de cada foto das torres, sozinho, com a torre ligada e quando o computador está livre. Elas aparecem na árvore de Procurar e copiar e no mapa. A torre continua só lida: a miniatura fica na pasta de trabalho do leitor.

Da v5.7 em diante, as leituras de 20 a 23/11/2026 (testes com aparelhos pessoais) e as de disco com menos de 200 GB ficam fora de tudo, e a capacidade de um disco só é medida nele mesmo. A janela Histórico mostra o que o leitor já fez no banco de dados, leitura por leitura, com as vezes que o disco saiu no meio; a Saúde guarda essas saídas. O mapa de todo o armazenamento, em Torres e em Espaço, mostra todas as torres como no WinDirStat e abre pasta por pasta até os arquivos; o Tetris desenha cada jogada (a peça que sai, a seta e onde ela cai) e mostra o antes e o depois. SSD não conta como cópia: os SSDs estão sempre em trânsito. Continua só lendo: nada é gravado nos discos lidos.

Da v5.6 em diante, ele lê até 3 discos ao mesmo tempo (os volumes do mesmo HD, um depois do outro) e, antes de olhar a saúde de um disco que saiu e voltou, confere com o sistema que é o mesmo disco. Ler de novo uma torre que não mudou leva segundos: o leitor compara a lista com a última leitura completa guardada no computador e, se é igual, guarda só uma conferência. Pen drives e cartões de memória não aparecem para ler. Quando um job não tem filme pronto, as imagens do "melhor palpite" saem de até 3 vídeos do job, fugindo dos clipes de câmera. Continua só lendo: nada é gravado nos discos lidos.

Da v5.5 em diante, a pessoa entra no leitor uma vez, em cada computador, com a mesma conta do Acervo (e-mail e senha). A senha não fica guardada: o leitor guarda só a entrada, num arquivo da pasta de trabalho que só o dono do computador lê. Com a conta, as telas Torres, Saúde e Espaço mostram o banco inteiro, e Espaço ganhou o "Tetris" das torres: cada torre é uma coluna e cada pasta é uma peça, com o roteiro para juntar os jobs repartidos e onde descarregar os SSDs. É só um roteiro: o leitor não move nada.

Da v5.4 em diante, ele olha também a saúde inteira de cada disco, na mesma passada da leitura: o SMART (o que o próprio disco guarda sobre ele mesmo), pelo smartctl do smartmontools, que baixa da pasta [ferramentas/smartmontools](ferramentas/smartmontools) deste repositório e confere pela impressão digital (SHA-256) antes de usar; o smartctl só pergunta ao disco (sempre "-j -a"), não começa teste e não grava nada. Na leitura pedida, no Mac, verifica também o sistema de arquivos das torres HFS+ e APFS com o "diskutil verifyVolume" do próprio macOS, o mesmo do Primeiros Socorros do Utilitário de Disco, só verificando: nada é consertado nem gravado. Filme que já tem quadros (o mesmo arquivo, em qualquer torre) não é processado de novo. No Mac, a versão nova chega numa pasta dentro da BKP-THE-YOUTH, fora da pasta Aplicativos, e toma o lugar da anterior assim que ela fecha: o leitor aparece uma vez só na pasta Aplicativos (a anterior vai para a pasta das versões antigas, sem apagar nada). Com menos de 10 GB livres na pasta de trabalho, nenhuma leitura nova começa.

Da v5.3 em diante, ele pergunta ao banco de dados interno da produtora quais discos já têm código, para reconhecer em qualquer computador uma torre lida em outro (só lê esse cadastro: nada é gravado). O código de um disco reconhecido fica travado; para mudar, é preciso destravar e confirmar. Quando a última leitura de uma torre conhecida ficou sem os metadados ou sem as capas, a leitura sozinha completa (fora da estação, só com o computador parado). A janela ganhou Torres (com o mapa da torre), Saúde, Comparar e Espaço, todas só de leitura, a partir das leituras guardadas no computador. No Mac, o aplicativo passa a se chamar só "Leitor de HDs" (a versão anterior vai para a pasta das versões antigas, sem apagar nada).

Da v5.2 em diante, ao ler de novo um disco ele só abre os arquivos novos ou que mudaram (o resto vem da leitura anterior, guardada no computador), acha o filme pronto também pelo export mais recente de cada pasta de export, e manda a capa e duas alternativas de cada filme, comprimidas, para o banco de dados interno da produtora, de onde o Acervo mostra.
Da v3.2 em diante, ele se atualiza sozinho também no Windows e com ele aberto: a versão nova é baixada daqui, conferida pela impressão digital (SHA-256) do `versao.json` e instalada ao lado da atual (no Windows, na pasta BKP-THE-YOUTH), sem apagar a antiga.
Da v3.1 em diante, ele guarda também a duração, o timecode, o codec e os outros metadados de cada mídia, e o texto dos boletins de câmera em PDF (sem dado pessoal).
Da v4.0 em diante, disco externo de 1 TB ou mais que ele não conhece é perguntado antes de qualquer leitura, e o disco que alguém marcou como pessoal num computador nunca é lido nele. A janela ganhou o visual Etiqueta (padrão) e o Simples, em claro e escuro, com a letra Inter (SIL Open Font License 1.1, licença na pasta da versão) dentro do programa.
Da v4.1 em diante, ele é um aplicativo como os outros. No Windows vem com instalador: menu Iniciar, Configurações > Aplicativos > Aplicativos instalados e "Desinstalar", sem pedir administrador. A instalação e a desinstalação nunca mexem na pasta BKP-THE-YOUTH. No Mac, as versões antigas saem da pasta Aplicativos para uma pasta dentro da BKP-THE-YOUTH (nada é apagado), para ficar um ícone só.
Da v4.2 em diante, ele respeita quem está usando o computador (modo cortesia, o padrão fora da estação): só lê sozinho uma torre conhecida quando ninguém mexe no mouse e no teclado há 2 minutos, e com prioridade baixa. Para isso ele só consulta o sistema (no Mac, os comandos `ioreg` e `pmset -g batt`); não lê nem grava nada nos discos. O que a pessoa pede à mão roda na hora.
Da v4.4 em diante, fechar a janela não encerra o leitor: ele fica num ícone perto do relógio (a bandeja, no Windows; a barra de menus, no Mac) e segue lendo sozinho as torres conhecidas. O menu do ícone diz o que ele está fazendo e tem "Abrir o Leitor de HDs" e "Fechar o leitor". O ícone só conversa com o sistema (no Windows, `Shell_NotifyIconW`; no Mac, a barra de menus); não lê nem grava nada nos discos.
Da v5.0 (a Beta) em diante, a janela mostra o banco de dados no lugar da planilha, e só é lido disco com código de torre (T) ou de SSD (W). Se o disco sair no meio da leitura, ele espera o disco voltar (até 30 minutos) e continua de onde parou; o que faltar, ele completa sozinho quando a torre for ligada de novo. Enquanto lê ou copia, pede ao sistema para o computador e os discos não adormecerem por falta de uso (no Mac, com o programa `caffeinate`, do próprio macOS, que sai junto com o leitor; no Windows, `SetThreadExecutionState`); para isso não lê nem grava nada nos discos e não muda ajuste do sistema. Cada leitura guarda quanto tempo levou cada etapa. Uma torre nunca é destino de cópia.

Da v5.1 em diante, na leitura feita à mão, ele também tira imagens (quadros) dos filmes prontos do disco e guarda num arquivo ao lado da leitura, no computador. Para isso usa o FFmpeg 6.0, que baixa da pasta [ferramentas/ffmpeg-6.0](ferramentas/ffmpeg-6.0) deste repositório e confere pela impressão digital (SHA-256) antes de usar. O FFmpeg só lê o arquivo e devolve a imagem ao leitor: nada é gravado no disco lido.
E guarda as leituras no cofre: uma pasta num SSD da equipe (nunca numa torre). No cofre ele só cria arquivos novos, dentro da pasta do cofre, e nunca escreve por cima de nada. Cada computador só grava no cofre criado nele ou escolhido nele. Da v4.3 em diante o cofre não tem senha: cada leitura vai como está, com a impressão digital (SHA-256) de cada arquivo, e a proteção é o SSD ficar com a equipe.

Este repositório tem só as versões prontas do programa. Nada da planilha, das leituras ou das chaves fica aqui.

## Baixar

Última versão: **v6.5 (Beta)**

- Windows 10 ou 11: [Instalar Leitor de HDs v6.5 (Windows).exe](versoes/v6.5/Instalar%20Leitor%20de%20HDs%20v6.5%20(Windows).exe) (o instalador; o programa solto, sem instalador, continua em [versoes/v6.5](versoes/v6.5))
- Mac (macOS 10.13 High Sierra ou mais novo): [Leitor de HDs v6.5 (Mac).zip](versoes/v6.5/Leitor%20de%20HDs%20v6.5%20(Mac).zip)
- Mac com chip Apple (M1 em diante), opcional: [Leitor de HDs v6.5 (Mac com chip Apple).zip](versoes/v6.5/Leitor%20de%20HDs%20v6.5%20(Mac%20com%20chip%20Apple).zip)

Clique no arquivo e depois em "Download" (ou no ícone de baixar, à direita).

Textos da versão, na mesma pasta ([versoes/v6.5](versoes/v6.5)):

- `LEIA-ME`: como instalar, usar e desinstalar, o que mudou na Beta e em cada versão
- `INSTALAR_NO_MAC`: instalação passo a passo
- `CRIAR_O_ROBO`: criar o robô do Google (uma vez; da v5.5 em diante, só para a planilha e para a estação)
- `LICENCA_DA_LETRA_INTER`: a licença da letra da janela (desde a v4.0)

## Versão nova

O programa lê o `versao.json` daqui ao abrir e a cada hora. Havendo versão nova, ele baixa o pacote do seu sistema, confere o tamanho e a impressão digital (SHA-256) escritos no `versao.json`, instala ao lado da atual (no Mac, da v5.4 em diante, numa pasta da BKP-THE-YOUTH, fora da pasta Aplicativos) e troca quando o leitor está parado; a versão antiga só fecha depois que a nova responde. Pacote que não confere não é instalado.
No Mac isso vale desde a v0.29 (ao abrir) e, desde a v3.2, também com o leitor aberto. No Windows, desde a v3.2: quem tem uma versão anterior à v3.2 instala a versão nova uma vez à mão (o LEIA-ME tem uma linha para o PowerShell que faz isso). Da v4.1 em diante, o leitor instalado pelo instalador se atualiza pelo instalador da versão nova (o `windows_instalador` do `versao.json`), rodado em silêncio.

As versões anteriores continuam na pasta [versoes](versoes).
