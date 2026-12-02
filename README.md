# Leitor de HDs · The Youth

Programa que lê as torres e os SSDs da The Youth e manda o resultado para a planilha de controle.
Nas torres ele **só lê**: não apaga, não move, não renomeia e não grava nada nelas.
Ele só grava fora da própria pasta quando alguém pede a cópia de arquivos para um SSD, e só nesse SSD.
E só muda arquivo de lugar quando alguém pede para arrumar a pasta de um pedido, só dentro dessa pasta, no SSD. Ele não apaga nada.
No mutirão de leitura ele pode ejetar cada disco ao terminar de ler, o mesmo que ejetar pelo Finder: nada é gravado no disco.

Da v2.16 em diante ele também manda as leituras para o banco da produtora na nuvem, assinadas com a chave do robô.
Para isso ele só lê os arquivos das leituras, no próprio computador.

Este repositório tem só as versões prontas do programa. Nada da planilha, das leituras ou das chaves fica aqui.

## Baixar

Última versão: **v2.16**

- Windows 10 ou 11: [Leitor de HDs v2.16 (Windows).exe](versoes/v2.16/Leitor%20de%20HDs%20v2.16%20(Windows).exe)
- Mac (macOS 10.13 High Sierra ou mais novo): [Leitor de HDs v2.16 (Mac).zip](versoes/v2.16/Leitor%20de%20HDs%20v2.16%20(Mac).zip)
- Mac com chip Apple (M1 em diante), opcional: [Leitor de HDs v2.16 (Mac com chip Apple).zip](versoes/v2.16/Leitor%20de%20HDs%20v2.16%20(Mac%20com%20chip%20Apple).zip)

Clique no arquivo e depois em "Download" (ou no ícone de baixar, à direita).

Textos da versão, na mesma pasta ([versoes/v2.16](versoes/v2.16)):

- `LEIA-ME`: como usar, o que vai para a planilha e o que mudou em cada versão
- `INSTALAR_NO_MAC`: instalação passo a passo
- `CRIAR_O_ROBO`: criar o robô do Google (uma vez)

## Versão nova

No Mac, o programa se atualiza sozinho ao abrir: ele lê o `versao.json` daqui, baixa a versão nova, instala ao lado da atual e abre nela.
No Windows, ele avisa com uma faixa amarela no alto da janela e o link para baixar; é preciso trocar o programa à mão.

As versões anteriores continuam na pasta [versoes](versoes).
