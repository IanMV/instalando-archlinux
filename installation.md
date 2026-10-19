<h1 style="font-size: 3rem; border-bottom: 4px solid #eaecef; padding-bottom: 0.3em;" id="title">Instalação do Arch Linux</h1>


- [1. Baixar imagem de instalação do Arch Linux](#1-baixar-imagem-de-instalação-do-arch-linux)
- [2. Criar mídia de instalação](#2-criar-mídia-de-instalação)
- [3. Instalar Arch Linux](#3-instalar-arch-linux)
  - [3.1. Ajustar ambiente de instalação](#31-ajustar-ambiente-de-instalação)
  - [3.2. Organizar diretórios](#32-organizar-diretórios)
    - [3.2.1. Criar tabela](#321-criar-tabela)
    - [3.2.2. Particionar discos](#322-particionar-discos)
      - [3.2.2.1. BIOS/MBR](#3221-biosmbr)
      - [3.2.2.2. BIOS/GPT](#3222-biosgpt)
      - [3.2.2.3. UEFI/GPT](#3223-uefigpt)
      - [3.2.2.4. LVM](#3224-lvm)
  - [3.3. Montagem do Sistema](#33-montagem-do-sistema)
  - [3.4. Conectar à internet](#34-conectar-à-internet)
  - [3.5. Baixar e configurar sistema](#35-baixar-e-configurar-sistema)

## <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">1. Baixar imagem de instalação do Arch Linux</h2>

As imagens e assinaturas de arquivo estão disponíveis  em <u>[https://archlinux.org/download/](https://archlinux.org/download/)</u>.

Caso não esteja familiarizado em instalar imagens linux, saiba que o que está listado na página são tipos de imagem do arch e formas de baixar as imagens. Foque no download via HTTP direto, escolha o repositório mais próximo a você para um melhor tempo e estabilidade no download (pode orientar-se pelas siglas das universidades). 

É sempre recomendado aplicar algumas verificações de segurança para garantir que a imagem não esteja adulterada ou corrompida. Então baixe também o arquivo `.sig` (Clique no link "PGP signature").

A imagem e o arquivo de assinatura devem estar no mesmo diretório!

Salve a chave PGP do arch no banco do GnuPG. A chave pública está disponível no servidor de chaves do Ubuntu:

~~~text
gpg --keyserver keyserver.ubuntu.com --recv-keys 0x54449A5C   
~~~

Ou no servidor WKD (Web Key Directory):

~~~text
gpg --auto-key-locate clear,wkd -v --locate-external-key pierre@archlinux.org
~~~


>**Nota:** Caso você esteja em um ambiente Windows, baixe o <u>[gpg4win](https://www.gpg4win.org/)</u> para conseguir usar o comando.

Estando no diretório dos arquivos, verifique a assinatura:

~~~text
gpg --verify archlinux-xxxx.xx.xx-x86_64.iso.sig archlinux-xxxx.xx.xx-x86_64.iso
~~~

O *output* vai ser algo parecido com isto:

~~~text
gpg: Signature made Sun 01 Mar 2026 07:46:18 AM -03
gpg:                using EDDSA key 3E80CA1A8B89F69CBA57D98A76A5EF9054449A5C
gpg:                issuer "pierre@archlinux.org"
gpg: Good signature from "Pierre Schmitz <pierre@archlinux.org>" [unknown]
gpg:                 aka "Pierre Schmitz <pierre@archlinux.de>" [unknown]
gpg: WARNING: The key's User ID is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 3E80 CA1A 8B89 F69C BA57  D98A 76A5 EF90 5444 9A5C
~~~

Vê o `Primary key fingerprint`? Ele deve ter esse valor `3E80 CA1A 8B89 F69C BA57  D98A 76A5 EF90 5444 9A5C`. Veja também se tem uma linha `Good signature from  "Pierre Schmitz <pierre@archlinux.org>"`. Se os dois coincidirem, sua imagem está autêntica (e consequentemente íntegra)! Não se assuste com o `WARNING` em letras garrafais, ele é apenas um aviso que diz que você não assinou a chave pública do Pierre com a sua privada, para instalar a `.iso` é o suficiente o `Good signature [...]`.

>**Nota:** A verificação por PGP (Pretty Good Privacy) permite verificar a autenticidade e a integridade de um arquivo. O desenvolvedor assina o arquivo com uma chave privada, e a assinatura é verificada com a chave pública correspondente.
>
>O *fingeprint* é como a identidade da chave pública. Ele permanece imutável enquanto a chave pública for a mesma.
>
>Você pode pensar: “De que adianta conferir o *fingerprint* no site oficial se um invasor conseguir hackeá-lo e substituir tanto a ISO quanto a chave pública?”. É uma preocupação válida.
>
>Ao buscar a chave em servidores independentes (como o da Canonical) e comparar seu fingerprint com outras fontes confiáveis, como wikis, fóruns antigos e publicações dos próprios desenvolvedores, você aumenta a confiança de que a chave é legítima e, consequentemente, de que a assinatura do arquivo é confiável.
>
>Este tutorial também serve como uma referência adicional para comparação do fingerprint.

##  <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">2. Criar mídia de instalação</h2>

É necessário usar um CD, pendrive ou cartão de memória inicializável com a imagem de instalação do arch, para enfim começar a montar o sistema!

Você precisa de um programa que crie uma mídia de instalação, e tem um leque de opções por ai, com a grande maioria suportando Arch Linux. Você pode usar <u>[Rufus](https://rufus.ie/pt_BR/#download)</u> ou <u>[Ventoy](https://www.ventoy.net/en/download.html)</u>.

Pode verificar a integridade dos arquivos deles também (não a autenticidade).

Por exemplo o *checksum* do ventoy no linux:

~~~text
sha256sum ventoy-x.x.xx-linux.tar.gz
~~~

Em ambiente Windows:

~~~text
certutil -hashfile ventoy-x.x.xx-windows.zip SHA256
~~~

O número no *output* deve bater com o número contido no arquivo `sha256.txt` da [última versão](https://github.com/ventoy/Ventoy/releases). O Ventoy ao contrário da `.iso` do arch não possui a verificação PGP. 

##  <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">3. Instalar Arch Linux</h2>


### <h3 style="font-size: 2.1em; ">3.1. Ajustar ambiente de instalação<h3>

Essas configurações não influenciarão como o sistema final ficará, apenas ajuda enquanto o sistema é instalado. Mais pra frente algumas dessas configurações deverão ser ajustadas novamente no sistema final.

Liste os leiautes de teclado disponíveis:

~~~text
localectl list-keymaps
~~~

Uma lista extensa de leiautes vai aparecer, tantos que vão extrapolar a tela do terminal e você não vai conseguir ver todos. Use as teclas `Page Up` e `Page Down`, respectivamente para subir e descer na tela. Saia apertando `q`.

Escolha o leiaute do seu teclado, daqueles que você listou:

~~~text
loadkeys br-abnt2   
~~~

>**Nota:** O leiaute **br-abnt2** é o padrão do teclados brasileiros, mas escolha o que se encaixa corretamente com o seu!

Opte por usar o comando abaixo para limpar a tela do terminal:

~~~text
clear
~~~

Alguns monitores apresentam uma grande densidade de pixels, se for o seu caso, notará que as letras estão bem miúdas.

Liste as fontes de console disponíves:

~~~text
ls /usr/share/kbd/consolefonts/
~~~

Escolha uma fonte:

~~~text
setfont ter-128b
~~~

Veja informações úteis do seu relógio:

~~~text
timedatectl
~~~

Arrume o seu fuso horário:

~~~text
timedatectl set-timezone America/Sao_Paulo
~~~

### <h3 style="font-size: 2.1em;">3.2. Organizar diretórios</h3>

Vindo do Windows ou de distribuições linux mais abstratas você pode nunca ter lidado com partições, e talvez nem saiba o que sejam. Mal sabe você que são elas quem ajudam com a manutenção e organização do sistema. Elas são divisões lógicas nos espaços físicos dos SSDs e HDDs reservadas para determinados tipos de arquivos (arquivos pessoais e configurações, *logs* do sistema, arquivos do sistema, entre muitos outros). 

Se já teve que formatar seu Windows, teve de escolher manter os seus arquivos pessoais, ou apagar eles. Bem, escolher manter eles só é possível porque esses arquivos estão armazenados em uma partição diferente da partição em que o arquivos de sistema estão instalados.

Essas divisões lógicas são referenciadas em uma tabela de partição, essa que ajuda a localizar as partições, para que os seus dados possam ser lidos e armazenados. Existem muitas tabelas de partições, mas para usarmos o Arch devemos usar a GPT (GUID Partition Table). As outras são de nichos específicos: sitemas embarcados e outros. Pode ser que, muitos raros os casos, a placa-mãe da máquina que você está usando seja antiga, e não consiga reconhecer a tabela GPT. Então você vai usar a tabela MBR (Master Boot Record).

A MBR foi criada na década de 80, ela usa padrão antigo que servia para computadores muito limitados em comparação com hoje em dia. Ela foi criada para inicialização BIOS (Basic Input/Output System), mas essa também está defasada. A tabela MBR tem um limite de reconhecer no máximo 4 partições e é compatível com discos de no máximo 2 terabytes (o excesso fica inutilizável).

O padrão moderno hoje, para computadores muito mais potentes comparados a antigamente é a tabela GPT. Criada para que a inicialização UEFI (Unified Extensible Firmware Interface). Essa consegue suportar até 128 partições e é compatível com discos com até 9 zetabytes

Vale lembrar, mesmo que o seu pc/notebook use inicialização BIOS. **Ele ainda pode suportar GPT!** GPT não foi desenvolvido exatamente para esse modo de inicialização, mas ainda há compatibilidade.

Verifique seu modo de inicialização:

~~~text
cat /sys/firmware/efi/fw_platform_size
~~~

Se retornar que o diretório não existe, você inicializou em modo BIOS. Se retornou os bits do processador, iniciou em modo UEFI. Esses modos são definidos nas configurações da sua placa mãe.

Algumas placas mães permitem alternar entre os modos, é recomendado usar UEFI. Acesse reniciando seu pc/notebook e apertando, normalmente F2, F10 ou Delete, repetidamente.

Antes de criar a tabela e as partições é necessário saber qual disco é o correto.

Isso lista todos os discos (dispositivos de armzenamento) em que sua máquina está conectada:

~~~text
lsblk -l
~~~

<abbr title="Inserir imagem acima do texto">Percebe-se que estou usando o VirtualBox para emular uma máquina.</abbr>

>**Nota:** O dispositivo loop0, não é um disco físico ligado na máquina, como o sda. Durante a instalação, o sistema do arch é carregado na memória RAM. Isso nos permite que consigamos executar programas como o `fdisk -l`, o arch faz a máquina pensar que o que está carregado na memória é um disco de fato.

**Nessa parte você tem que tomar cuidado para não particionar o disco errado**. Todos os dispositivos de armazenamento de memória, como Cartões SD e pendrives vão aparecer. Normalmente os HDDs ou SSDs SATA III aparecem como sda, sdb, sdc... Para os SSDs NVMe, os discos aparecem como nvme0n1, nvme1n1... 

Só que eu tenho certeza que seu disco já tem um sistema, ou arquivos pessoais. Se você vêm de outra distribuição linux, seus arquivos pessoais e configurações provavelmente estão na partição 
`/home`. **Caso queira mantê-los, a tabela e essa partição devem ficar como já estão, intactos.** 

Veja também que alguns dispositivos terminam em números como: sda**1** e sda**2**, nvme0n1**p1** e nvme0n1**p2**. Eles na verdade são as partições de cada disco. A partição sda1 sendo do disco sda, a partição nvme0n1p1 sendo do disco nvme0n1.

Se abitue com o comando `parted`(<u>[veja a documentação](https://www.gnu.org/software/parted/manual/parted.html)</u>), ele será muito utilizado:

~~~text
parted [option] device [command [argument]]
~~~

#### <h4 style="font-size: 1.9rem">3.2.1. Criar tabela</h4>

Para iniciar uma tabela caso já tenha um sistema, é preciso excluir as partições existentes.

Exclua as partições existentes com:

~~~text
parted /dev/sda rm 1
~~~

>**Nota:** O número das partições é o número depois do dispositivo. O comando acima elimina a partição 1 do dispositivo sda.

Este comando apenas remove a referência dessa partição da tabela, os arquivos não são excluídos!

**Faça o processo acima com todas as partições antes de prosseguir.**

Crie ou altere a tabela de partição agora:

~~~text
parted /dev/sda mklabel gpt
~~~

>**Nota:** Lembre-se de trocar /dev/sda pelo caminho correto do seu disco, se for diferente.

Se você precisa da tabela MBR use:

~~~text
parted /dev/sda mklabel msdos
~~~

Para conferir que a tabela foi criada:

~~~text
fdisk -l
~~~

#### <h4 style="font-size: 1.9rem">3.2.2. Particionar discos</h4>

Você pode não saber exatamente como quer particionar o sistema nesse momento, e pode querer mudar mais pra frente. O particionamento normal não permite que possamos alterar as partições (não sem muita dificuldade).

Então usar a ferramenta LVM (Logical Volume Manager) é uma boa alternativa. Ela usa apenas uma grande partição do disco, mas cria uma camada lógica por cima que permite alterar partições com muita facilidade. Ao invés de termos partições engessadas, temos uma camada de lógica com partições dinâmicas. **O *trade-off* de usar essa ferramenta é que ela causa mais *overheading* para *cpu* processar os arquivos.**


Mas antes de usar o LVM, é importante saber que ele não é compatível com *bootloaders*. O que é isso você se pergunta. Os *bootloaders* são a ponte entre a inicialização BIOS ou UEFI e o kernel do linux. É o GRUB, por exemplo, que inicia o `systemd`. O *bootloader* deve estar em uma partição normal para que o sistema de inicialização reconheça.

O GRUB é moderno e amplamente utilizado para qualquer que seja a finalidade do sistema.

Lidarei com todas as situações possíveis para te ajudar com as suas demandas. Você pode estar nas seguintes situações: <u>[BIOS/MBR](#biosmbr)</u>, <u>[BIOS/GPT](#biosgpt)</u> e <u>[UEFI/GPT](#uefigpt)</u>. Respectivamente sistema de inicialização e tabela.

Pode pular para a sua situação específica, mas se quiser aprender mais sobre partições e sistema de inicialização, continue lendo!

##### <h5  style="font-size: 1.5rem">3.2.2.1. BIOS/MBR</h5>

A tabela MBR, ao ser criada, reserva os primeiros 512 Bytes do disco para o código de inicialização BIOS. O GRUB aproveita esse espaço e instala a sua `core.img` (imagem de carregamento do GRUB).

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, reconhecida pela placa-mãe que trata de carregar todo o sistema. A depender de quantos kernels e sistemas operacionais você vai usar, precisará alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Partição de boot:

~~~text
parted /dev/sda mkpart primary ext4 2MiB 514MiB
~~~

>**Nota:** Esse 2MiB indica aonde a partição começa dentro do disco, e o 514MiB indica aonde a partição acaba dentro do disco.
>
>Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.
>
>Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.
>
>Esse é o **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) de boot para que a placa-mãe reconheça que essa partição é inicializável:

~~~text
parted /dev/sda set 1 boot on
~~~

Formate e pronto!

~~~text
mkfs.ext4 /dev/sda1
~~~

##### <h5  style="font-size: 1.5rem">3.2.2.2. BIOS/GPT</h5>

A tabela GPT, ao contrário da tabela MBR, não cria um espaço reservado para o código BIOS. Então para instalar o GRUB precisamos criar uma partição para que sua `core.img` (imagem de carregamento do GRUB) seja armazenada. Chamada de **BIOS Boot Partition**, não precisamos de mais de 2MiB e nem de um sistema de arquivos:

~~~txt
parted /dev/sda mkpart primary 2MiB 4MiB
~~~

>**Nota:** Esse 2MiB indica aonde a partição começa dentro do disco, e o 4MiB indica aonde a partição acaba dentro do disco.
>
>Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.
>
>Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.
>
>Esse é o **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) que indica que o GRUB vai ser armazenado ali:

~~~text
parted /dev/sda set 1 bios_grub on
~~~

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, reconhecida pela placa-mãe que trata de carregar todo o sistema. A depender de quantos kernels e sistemas operacionais você vai usar, precisará alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Partição de boot:

~~~text
parted /dev/sda mkpart primary ext4 4MiB 516MiB
~~~

Aqui também aplique uma FLAG de boot para que a BIOS da placa-mãe reconheça essa partição como inicializável:

~~~text
parted /dev/sda set 2 boot on
~~~

Formate e pronto!

~~~text
mkfs.ext4 /dev/sda2
~~~

##### <h5  style="font-size: 1.5rem">3.2.2.3. UEFI/GPT</h5>
Diferente da inicialização BIOS, os sistemas baseados em UEFI não procuram por códigos de inicialização ocultos nos primeiros setores do disco. UEFI lê arquivos diretamente de uma partição formatada em FAT32, chamada de ESP (EFI System Partition).

É dentro dessa partição que o GRUB vai instalar o seu arquivo `.efi`. O tamanho recomendado para a partição EFI varia entre 512MiB e 1GiB para garantir que haja espaço de sobra para múltiplos bootloaders ou kernels (como o linux-lts):

~~~text
parted /dev/sda mkpart primary fat32 2MiB 514MiB
~~~

>**Nota:** Esse 2MiB indica onde a partição começa dentro do disco, e o 514MiB indica onde ela acaba. 
>
>Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.
>
>Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.
>
>Esse é o **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) de esp para que a BIOS da placa-mãe reconheça essa partição como inicializável:

~~~text
parted /dev/sda set 1 esp on
~~~

Formate e pronto!

~~~text
mkfs.vfat -F 32 /dev/sda1
~~~

##### <h5 style="font-size: 1.5rem">3.2.2.4. LVM</h5>
Use novamente o comando `parted` para definir todo o espaço restante do disco que sobrou da nossa partição de boot como uma partição só do LVM:

~~~text
parted /dev/sda mkpart primary 514MiB 100%
~~~

>**Nota:** Lembre-se de que os dois valores finais no comando indicam onde a partição inicia e onde termina, respetivamente. Se reservou mais ou menos espaço nas etapas anteriores, atente-se para adaptar este comando, iniciando-o exatamente no mesmo ponto onde a partição anterior terminou.

Aplique uma FLAG sinalizando que essa partição pertence ao LVM:

~~~text
parted /dev/sda set 2 lvm on
~~~

**Mas como o LVM funciona?**

~~~
       +----------------+         +----------------+
       | Logical Volume |         | Logical Volume |
       | (LV) lvhome    |         | (LV) lvroot    |
       |   -> /home     |         |   -> /         |
       +----------------+         +----------------+
               ↑                          ↑
               |                          |
               ----------------------------
                             ↑
                             |
                  +--------------------+
                  | Volume Group       |
                  | (VG)               |
                  | vg_group           |
                  +--------------------+
                             ↑
                             |
                  +--------------------+
                  | Physical Volume    |
                  | (PV)               |
                  | /dev/sda, /dev/sdb |
                  +--------------------+
~~~
Esse diagrama ilustra a hierarquia do LVM. 

Na parte baixa da hierarquia ficam os Physical Volumes, que são os dispositivos físicos de armazenamento. São PVs aquelas partições que definimos com a flag lvm.

Crie um PV com a partição que você criou com a tag de lvm:

~~~text
pvcreate /dev/sda2
~~~

Liste informações sobre os volumes físicos:

~~~text
pvdisplay
~~~

No meio da hierarquia ficam os Volumes Groups, são grupos de PVs e representam um sistema inteiro. O Arch Linux fica em um grupo de volume, se for usar *dual-boot* o seu Windows ficaria em outro grupo por exemplo.

Crie um grupo e informe quais PVs fazem parte dele:

~~~text
vgcreate vg_group /dev/sda2
~~~

Liste informações sobre os grupos de volumes:

~~~text
vgdisplay
~~~

Na parte alta da hierarquia ficam os Logical Volumes, que são as nossas partições convencionais, como `/home` ou `/`.

Crie um LV para a partição `/home`:

~~~text
lvcreate -L 5G -n lvhome vg_group
~~~

>**Nota:** O argumento `-L` define que o espaço reservado para a partição tem um valor sólido, nesse caso 5 Gigabytes. O argumento `-n` define o nome do volume lógico, nesse caso **lvhome**. O último argumento informa em qual grupo esse volume lógico pertencerá.

Crie um LV para a partição `/`:

~~~text
lvcreate -l 100%FREE -n lvroot vg_group
~~~

>**Nota:** O argumento `-l` define que o espaço reservado para a partição tem um valor dinâmico, nesse caso ele vai ocupar todo espaço livre do grupo de volumes.

Liste as informações sobre todos os volumes lógicos:

~~~text
lvdisplay
~~~

Agora que os volumes lógicos estão prontos, eles comportam-se como blocos de disco vazios. Para que possamos gravar dados neles, precisamos formatar com um Sistema de Arquivos/Ficheiros (Filesystem).

O sistema de arquivos é a estrutura organizacional que dita como os dados são guardados, indexados e lidos pelo sistema operacional. No Linux, temos excelentes opções, cada uma com propósitos diferentes:

- **ext4 (Fourth Extended Filesystem):** É o sistema de arquivos padrão, mais estável e testado do ecossistema Linux. É extremamente robusto, seguro contra falhas de energia e possui excelente desempenho geral. É a escolha ideal e mais segura para iniciantes.

- **Btrfs (B-tree File System):** Um sistema moderno focado em recursos avançados. Ele suporta snapshots nativos (copiar o estado do sistema instantaneamente para poder restaurá-lo em segundos caso algo quebre), compressão de dados em tempo real e redimensionamento extremamente simples.

- **XFS (Extensible File System):** Altamente escalável e com excelente desempenho para servidores ou computadores que lidam com arquivos massivos (como bases de dados pesadas ou edição de vídeo de alta resolução).

- **F2FS (Flash-Friendly File System):** Desenvolvido especificamente para memórias NAND Flash (como SSDs NVMe modernos e cartões SD). Ele otimiza a vida útil e a velocidade de escrita focado na arquitetura física destes dispositivos.



Formate as duas partições com ext4:

~~~text
mkfs.ext4 /dev/vg_group/lvhome
mkfs.ext4 /dev/vg_group/lvroot
~~~

### <h3 style="font-size: 2.1em;">3.3. Montagem do Sistema</h3>

Monte o "root" que vai servir de base para a "home":

~~~text
mount /dev/vg_group/lvroot /mnt
~~~

Em seguida, crie a pasta "home":

~~~text
mkdir /mnt/home
mount /dev/vg_group/lvhome /mnt/home
~~~

Voltando para o "boot", agora monte onde os arquivos de inicialização vão ser armazenados:

~~~text
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
~~~


### <h3 style="font-size: 2.1em;">3.4. Conectar à internet</h3>

Esta etapa não é necessária se a sua máquina está conectada à cabo.

Entre no terminal do `iwctl` para configurar internet:

~~~text
iwctl
~~~

Identifique a sua placa de rede:

~~~text
device list
~~~

Substitua o nome da sua placa nos comandos posteriores.

Ative a sua interface de rede:

~~~text
device nome set-property Powered on
~~~

Escaneie as redes locais:

~~~text
station nome scan
~~~

Exiba as redes encontradas:

~~~text
station nome get-networks
~~~

Conecte-se a sua rede:

~~~text
station nome connect "NOME_DA_REDE"
~~~

Um *prompt* de senha será solicitado

### <h3 style="font-size: 2.1em;">3.5. Baixar e configurar sistema</h3>

Comando que instala o Arch Linux nos diretórios montados:

~~~text
pacstrap -K /mnt base linux linux-firmware lvm2 nano
~~~

>**Nota:** Os pacotes `base`, `linux` e `linux-firmware` são a base do sistema, obrigatórios para que o sistema em si exista. Já `lvm2` é obrigatório no nesse caso, ele contém as ferramentas para que o inicializador entenda as partições que criamos. Por último, o `nano` é totalmente opcional, ele é um editor de arquivos muitissimo simples de terminal e vai ser útil posteriormente para editar arquivos, ele pode ser removido sem problema algum e trocado por outro de sua escolha.

Ele vai transferir os arquivos do seu pendrive para o HDD ou SSD e isso pode demorar algum tempo, tome um café!

Depois de instalar tudo, precisamos salvar como o sistema foi montado gerando um arquivo chamado fstab:
~~~txt
genfstab -U /mnt >> /mnt/etc/fstab
~~~
Esse arquivo contém uma tabela que informa como os sistema deve ser montado sempre que inicializar.

Agora os finalmentes! Próximo passo é entrar dentro do sistema e configurar:

~~~text
arch-chroot /mnt
~~~

Defina o fuso horário:

~~~text
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
~~~

Sincronize o relógio do sistema com o relógio da placa-mãe:

~~~text
hwclock --systohc
~~~

Gere arquivos de idiomas:

~~~text
locale-gen
~~~

Edite o arquivo de idiomas e cole: **LANG=pt_BR.UTF-8**

~~~text
nano /etc/locale.conf
~~~

Edite o arquivo do console virtual e cole: **KEYMAP=br-abnt2** 

~~~text
nano /etc/vconsole.conf
~~~

Edite o arquivo de nome da máquina e digite o nome da sua máquina: 

~~~text
nano /etc/hostname
~~~

