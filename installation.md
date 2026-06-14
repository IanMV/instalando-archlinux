

<h1 style="font-size: 3rem; text-align: center; border-bottom: 4px solid #eaecef; padding-bottom: 0.3em;" id="title">Instalação do Archlinux</h1>

<a style="font-weight: 500;outline: none;position: fixed; top: 90%; right: 5px; padding: 5px 8px; background-color: green; border-radius: 3px" href="#title">Subir tutorial</a>

- [1. Baixar imagem de instalação do Archlinux](#1-baixar-imagem-de-instalação-do-archlinux)
- [2. Criar mídia de instalação](#2-criar-mídia-de-instalação)
- [3. Instalar Archlinux](#3-instalar-archlinux)
  - [3.1. Ajustar ambiente de instalação](#31-ajustar-ambiente-de-instalação)
  - [3.2. Organizar diretórios](#32-organizar-diretórios)
    - [3.2.1. Criar tabela](#321-criar-tabela)
    - [3.2.2. Particionar discos](#322-particionar-discos)
      - [3.2.2.1. BIOS/MBR](#3221-biosmbr)
      - [3.2.2.1. BIOS/GPT](#3221-biosgpt)
      - [3.2.2.1. UEFI/GPT](#3221-uefigpt)
      - [3.2.2.2. LVM](#3222-lvm)
  - [3.3. Montagem do Sistema](#33-montagem-do-sistema)
  - [3.4. Baixar e configurar sistema](#34-baixar-e-configurar-sistema)

## <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">1. Baixar imagem de instalação do Archlinux</h2>

As imagens e assinaturas de arquivo disponíveis estão em <u>[https://archlinux.org/download/](https://archlinux.org/download/)</u>.

Para garantir que o arquivo não esteja adulterado ou corrompido precisamos aplicar algumas verificações com os arquivos.

Primeiro vamos a salvar a chave PGP do arch no nosso banco do GnuPG:

~~~text
gpg --auto-key-locate clear,wkd -v --locate-external-key pierre@archlinux.org
~~~

>**Nota:** Caso você esteja em um ambiente Windows, baixe o <u>[gpg4win](https://www.gpg4win.org/)</u> para que esse comando funcione.

Se der erro, o servidor do wkd pode estar em manutenção ou fora do ar. Então procure no servidor de assinaturas da Canonical (dona do Ubuntu):

~~~text
gpg --keyserver keyserver.ubuntu.com --recv-keys 0x54449A5C   
~~~

No mesmo site que baixou a `.iso`, baixe o arquivo `.sig` também, e assim que baixar use este comando no mesmo diretório (pasta) em que baixou a `.iso` e o `.sig`:

~~~text
gpg --verify archlinux-2026.03.01-x86_64.iso.sig archlinux-2026.03.01-x86_64.iso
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

Vê o `Primary key fingerprint`? Ele deve ter esse valor `3E80 CA1A 8B89 F69C BA57  D98A 76A5 EF90 5444 9A5C`. Veja também se tem uma linha `Good signature from  "Pierre Schmitz <pierre@archlinux.org>"`. Se os dois coincidirem, sua imagem está autêntica (e consequentemente íntegra)! Não se assuste com o `WARNING` em letras garrafais, ele é apenas um aviso que diz que você não assinou a chave pública do Pierre com a sua privada, para instalar a `.iso` é o suficiente o `Good signature...`.

>**Nota:** Pra você que não conhece, essa é uma verificação PGP que serve para garantir a autenticidade dos arquivos com assinaturas provenientes dos criadores. 
> 
>Você pode pensar, "Devo verificar o *fingerprint* no site, mas e se ele for hackeado e alterado pelo próprio hacker que alterou a `.iso` que é disponibilizada? Não posso confiar 100%". Esse pensamento corretíssimo se você quer garantia de que o sistema não está adulterado ou corrompido. 
>
>O *fingerprint*  é a "identidade digital" (que é definida por um hash na hora da criação da assinatura, que é único) imutável do desenvolvedor (desde que o email do Pierre com .org passou a ser utilizado ao invés do .de o *fingerprint* não mudou!). 
>
>Ao buscar a chave em servidores independentes (como o da Canonical) e cruzar esse *fingerprint* com outras fontes (Wikis, fóruns antigos, redes sociais de desenvolvedores), você garante que não está caindo em uma armadilha. Para um hacker te enganar, ele teria que falsificar essa identidade em toda a internet, o que é impossível.
>
>Este tutorial também serve como uma fonte desse *fingerprint*!

##  <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">2. Criar mídia de instalação</h2>

É necessário usar um CD, pendrive ou cartão de memória inicializável com a imagem de instalação que você baixou do arch para enfim começar a montar o sistema!

Você precisa de um programa que crie uma mídia de instalação, e tem um leque de opções por ai, com a grande maioria suportando Archlinux. Você pode usar <u>[Rufus](https://rufus.ie/pt_BR/#download)</u> ou <u>[Ventoy](https://www.ventoy.net/en/download.html)</u>. E também pode verificar a integridade dos arquivos deles também (não a autenticidade).

Por exemplo o *checksum* do ventoy no linux:

~~~text
sha256sum ventoy-1.1.10-linux.tar.gz
~~~

Em ambiente Windows:

~~~text
certutil -hashfile ventoy-1.1.10-windows.zip SHA256
~~~

O número deve bater com o de dentro do arquivo `sha256.txt` da [última versão](https://github.com/ventoy/Ventoy/releases). O Ventoy ao contrário da `.iso` do arch não possui de fácil acesso a verificação PGP. 

##  <h2 style="font-size: 2.3em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em;">3. Instalar Archlinux</h2>


### <h3 style="font-size: 2.1em; ">3.1. Ajustar ambiente de instalação<h3>

Inicialmente configuraremos o ambiente de instalação. Essas configurações não influenciarão como o sistema final ficará, apenas ajuda enquanto instalamos o sistema. Mais pra frente vamos configurar essas mesmas coisas para o sistema final.

<span id="">Liste os leiautes de teclado disponíveis</span>:

~~~text
localectl list-keymaps
~~~

Uma lista extensa de leiautes vai aparecer, tantos que vão extrapolar a tela do terminal e você não vai conseguir ver todos. Use as teclas `Page Up` e `Page Down`, respectivamente para subir e descer na tela. E saia apertando `q`.

<span id="">Escolha o leiaute do seu teclado, daqueles que você listou</span>:

~~~text
loadkeys br-abnt2   
~~~

>**Nota:** O leiaute **br-abnt2** é o padrão do teclados brasileiros, mas escolha o que se encaixa corretamente com o seu!

<span id="">Opte por usar o comando abaixo para limpar a tela do terminal</span>:

~~~text
clear
~~~

Alguns monitores apresentam uma grande densidade de pixels, se for o seu caso, notará que as letras estão bem miúdas.

<span id="">Liste as fontes de console disponíves</span>:

~~~text
ls /usr/share/kbd/consolefonts/
~~~

<span id="">Escolha uma fonte</span>:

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

Se já teve que formatar seu Windows, teve de escolher manter os seus arquivos pessoais, ou apagar eles. Bem, escolher manter eles só é possível porque esses arquivos estão armazenados em uma partição diferente da partição em que o sistema está instalado.

Essas divisões lógicas são referenciadas em uma tabela de partição, essa que ajuda a localizar as partições, para que os seus dados possam ser lidos e armazenados. Existem muitas tabelas de partições, mas para usarmos o arch devemos usar  a GPT (GUID Partition Table). As outras são de nichos específicos: sitemas embarcados e outros. Pode ser que, muitos raros os casos, a placa-mãe da máquina que você está usando seja antiga, e não consiga reconhecer a tabela GPT. Então você vai usar a tabela MBR (Master Boot Record).

A MBR foi criada na década de 80, ela usa padrão antigo que servia para computadores muito limitados em comparação com hoje em dia. Ela foi criada para que a inicialização BIOS (Basic Input/Output System) entendesse, mas essa também está defasada. A tabela MBR tem um limite de reconhecer no máximo 4 partições e é compatível com discos de no máximo 2 terabytes (o excesso fica inutilizável).

O padrão moderno hoje, para computadores muito mais potentes comparados a antigamente é a tabela GPT. Criada para que a inicialização UEFI (Unified Extensible Firmware Interface) a entenda. Essa consegue suportar até 128 partições e é compatível com discos com até 9 zetabytes

Vale lembrar que por mais que o seu pc/notebook use BIOS. **Ele ainda pode suportar GPT!** Por mais que GPT não tenha sido desenvolvido exatamente para esse modo de inicialização, ainda há compatibilidade.

<span id="">Verifique seu modo de inicialização</span>:

~~~text
cat /sys/firmware/efi/fw_platform_size
~~~

Se retornar que o diretório não existe, você inicializou em BIOS. Se retornou os bits do processador, iniciou em UEFI. Esses modos são definidos na BIOS (siglas iguais, cuidado!) da sua placa mãe.

Vamos criar a tabela e criar as partições, mas antes precisamos saber qual é o disco correto. 

Isso lista todos os discos (dispositivos de armzenamento) em que sua máquina está conectada:

~~~text
fdisk -l
~~~

<abbr title="Inserir imagem acima do texto">Percebe-se que estou usando o VirtualBox para emular uma máquina.</abbr>

>**Nota:** O dispositivo loop0, não é um disco físico ligado na máquina, como o sda. Durante a instalação, o sistema do arch é carregado na memória RAM. Isso nos permite que consigamos executar programas como o `fdisk -l`, o arch faz a máquina pensar que o que está carregado na memória é um disco de fato.

**Nessa parte você tem que tomar cuidado para não particionar o disco errado**. Todos os dispositivos de armazenamento de memória, como Cartões SD e pendrives vão aparecer. Normalmente os HDDs ou SSDs SATA III aparecem como sda, sdb, sdc... Para os SSDs NVMe, os discos aparecem como nvme0n1, nvme1n1... 

Só que eu tenho certeza que seu disco já tem um sistema, ou arquivos pessoais. Se você vêm de outra distribuição linux, seus arquivos pessoais e configurações provavelmente estão na partição 
`/home`. **Caso queira mantê-los, essa partição e a tabela devem ficar como já estão, intactos.** 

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

>**Nota:** O número das partições é o número depois do dispositivo. O comando acima elimina a partição sda1.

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

Use mais uma vez o comando `fdisk -l` para conferir que a tabela foi criada!

#### <h4 style="font-size: 1.9rem">3.2.2. Particionar discos</h4>

Agora vamos particionar o sistema. Porém, você pode não saber exatamente como quer particionar o sistema nesse momento, e pode querer mudar mais pra frente. O particionamento normal não permite que possamos alterar as partições (não sem muita dificuldade).

Então vamos usar a ferramenta LVM (Logical Volume Manager), ela usa apenas uma grande partição do disco, mas cria uma camada lógica por cima dela que nos permite alterar partições com muita facilidade. Ao invés de termos partições engessadas, temos uma camada de lógica com partições dinâmicas. **O *trade-off* de usar essa ferramenta é que ela causa mais *overheading* para *cpu* processar os arquivos.**


Mas antes de comerçarmos a usar o LVM, é importante saber que ele não é compatível com *bootloaders*. O que é isso você se pergunta. Os *bootloaders* são a ponte entre a inicialização BIOS ou UEFI e o kernel do linux. É o GRUB, por exemplo, que inicia o `systemd`. O *bootloader* deve estar em uma partição normal para que o sistema de inicialização reconheça.

Vamos usar o GRUB, que é moderno e amplamente utilizado para qualquer que seja a finalidade do sistema.

Lidarei com todas as situações possíveis para te ajudar com as suas demandas. Você pode estar nas seguintes situações: <u>[BIOS/MBR](#biosmbr)</u>, <u>[BIOS/GPT](#biosgpt)</u> e <u>[UEFI/GPT](#uefigpt)</u>. Respectivamente sistema de inicialização e tabela.

Pode pular para a sua situação específica, mas se quiser aprender mais sobre partições e sistema de inicialização, continue lendo!

##### <h5  style="font-size: 1.5rem">3.2.2.1. BIOS/MBR</h5>

A tabela MBR, ao ser criada, reserva os primeiros 512 Bytes do disco para o código de inicialização BIOS. O GRUB aproveita esse espaço e instala a sua `core.img` (imagem de carregamento do GRUB).

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, que é reconhecida pela BIOS da placa-mãe e trata de carregar todo o sistema. E dependendo de quantos kernels e sistemas operacionais você vai usar, vai precisar alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Particione a partição de boot:

~~~text
parted /dev/sda mkpart primary ext4 2MiB 514MiB
~~~

>**Nota:** Esse 2MiB indica aonde a partição começa dentro do disco, e o 514MiB indica aonde a partição acaba dentro do disco. Mas porque começar em 2MiB e não em 0? Bem discos modernos são formados por blocos de 4KiB e não deixar essas folgas, multiplas de 1MiB, faz com que o dispositivos acabem fazendo mais esforço para leitura e escrita.
Essa prática é chamada de **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) de boot para que a BIOS da placa-mãe reconheça que essa partição é inicializável:

~~~text
parted /dev/sda set 1 boot on
~~~

Formate e pronto!

~~~text
mkfs.ext4 /dev/sda1
~~~

##### <h5  style="font-size: 1.5rem">3.2.2.1. BIOS/GPT</h5>

A tabela GPT, ao contrário da tabela MBR, não cria um espaço reservado para o código BIOS. Então para instalar o GRUB precisamos criar uma partição para que sua `core.img` (imagem de carregamento do GRUB) seja armazenada. Chamada de **BIOS Boot Partition**, não precisamos de mais de 2MiB e nem de um sistema de arquivos:
~~~bash
parted /dev/sda mkpart primary 2MiB 4MiB
~~~
>**Nota:** Esse 2MiB indica aonde a partição começa dentro do disco, e o 4MiB indica aonde a partição acaba dentro do disco. Mas porque começar em 2MiB e não em 0? Bem discos modernos são formados por blocos de 4KiB e não deixar essas folgas, multiplas de 1MiB, faz com que o dispositivos acabem fazendo mais esforço para leitura e escrita.
Essa prática é chamada de **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) que indica que o GRUB vai ser armazenado ali:

~~~text
parted /dev/sda set 1 bios_grub on
~~~

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, que é reconhecida pela BIOS da placa-mãe e trata de carregar todo o sistema. E dependendo de quantos kernels e sistemas operacionais você vai usar, vai precisar alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Particione a partição de boot:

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

##### <h5  style="font-size: 1.5rem">3.2.2.1. UEFI/GPT</h5>
Diferente da inicialização BIOS, os sistemas baseados em UEFI não procuram por códigos de inicialização ocultos nos primeiros setores do disco ou em partições. UEFI lê arquivos diretamente de uma partição formatada em FAT32, chamada de ESP (EFI System Partition).

É dentro dessa partição que o GRUB vai instalar o seu arquivo `.efi`. O tamanho recomendado para a partição EFI varia entre 512MiB e 1GiB para garantir que haja espaço de sobra para múltiplos bootloaders ou kernels (como o linux-lts):

~~~text
parted /dev/sda mkpart primary fat32 2MiB 514MiB
~~~

>**Nota:** Esse 2MiB indica onde a partição começa dentro do disco, e o 514MiB indica onde ela acaba. Mas por que começar em 2MiB e não em 0? Bem, discos modernos são formados por blocos de 4KiB e não deixar essas folgas, múltiplas de 1MiB, faz com que os dispositivos acabem fazendo mais esforço para leitura e escrita. Essa prática é chamada de alinhamento de setores.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) de esp para que a BIOS da placa-mãe reconheça essa partição como inicializável:

~~~text
parted /dev/sda set 1 esp on
~~~

Formate e pronto!

~~~text
mkfs.vfat -F 32 /dev/sda1
~~~

##### <h5 style="font-size: 1.5rem">3.2.2.2. LVM</h5>
Agora que terminamos de particionar o *bootloader* essencial. Finalmente vamos para o LVM!

Use denovo o comando `parted` para definir todo o espaço restante do disco que sobrou da nossa partição de boot como uma partição só do LVM:

~~~text
parted /dev/sda mkpart primary 514MiB 100%
~~~

>**Nota:** Lembre-se de que os dois valores finais no comando indicam onde a partição inicia e onde termina, respetivamente. Se reservou mais ou menos espaço nas etapas anteriores, atente-se para adaptar este comando, iniciando-o exatamente no mesmo ponto onde a partição anterior terminou.

Aplique uma FLAG sinalizando que essa partição pertence ao LVM:

~~~text
parted /dev/sda set 2 lvm on
~~~

**<h6 style="font-size: 1.1rem">Mas como o LVM funciona?</h6>**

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

No meio da hierarquia ficam os Volumes Groups, são grupos de PVs e representam um sistema inteiro. O archlinux fica em um grupo de volume, se for usar dual-boot o seu Windows ficaria em outro por exemplo.

Crie um grupo e informe quais PVs fazem parte dele:

~~~text
vgcreate vg_group /dev/sda2
~~~

Liste informações sobre os grupos de volumes:

~~~text
vgdisplay
~~~

Na parte alta da hierarquia ficam os Logical Volumes, que são as nossas partições convencionais, como `/home` ou `/`.

Crie um Logical Volume para a partição `/home`:

~~~text
lvcreate -L 5G -n lvhome vg_group
~~~

>**Nota:** O argumento `-L` define que o espaço reservado para a partição tem um valor sólido, nesse caso 5 Gigabytes. O argumento `-n` define o nome do volume lógico, nesse caso **lvhome**. O último argumento informa em qual grupo esse volume lógico pertencerá.

Crie um Logical Volume para a partição `/`:

~~~text
lvcreate -l 100%FREE -n lvroot vg_group
~~~

>**Nota:** O argumento `-l` define que o espaço reservado para a partição tem um valor dinâmico, nesse caso ele vai ocupar todo espaço livre do grupo de volumes.

Liste as informações sobre todos os volumes lógicos:

~~~text
lvdisplay
~~~

Agora que os volumes lógicos estão prontos, eles comportam-se como blocos de disco vazios. Para que possamos gravar dados neles, precisamos de os formatar com um Sistema de Ficheiros (Filesystem).

O sistema de ficheiros é a estrutura organizacional que dita como os dados são guardados, indexados e lidos pelo sistema operacional. No Linux, temos excelentes opções, cada uma com propósitos diferentes:

- **ext4 (Fourth Extended Filesystem):** É o sistema de ficheiros padrão, mais estável e testado do ecossistema Linux. É extremamente robusto, seguro contra falhas de energia e possui excelente desempenho geral. É a escolha ideal e mais segura para iniciantes.

- **Btrfs (B-tree File System):** Um sistema moderno focado em recursos avançados. Ele suporta snapshots nativos (copiar o estado do sistema instantaneamente para poder restaurá-lo em segundos caso algo quebre), compressão de dados em tempo real e redimensionamento extremamente simples.

- **XFS (Extensible File System):** Altamente escalável e com excelente desempenho para servidores ou computadores que lidam com ficheiros massivos (como bases de dados pesadas ou edição de vídeo de alta resolução).

- **F2FS (Flash-Friendly File System):** Desenvolvido especificamente para memórias NAND Flash (como SSDs NVMe modernos e cartões SD). Ele otimiza a vida útil e a velocidade de escrita focado na arquitetura física destes dispositivos.

Formate as duas partições com ext4;

~~~text
mkfs.ext4 /dev/vg_group/lvhome
mkfs.ext4 /dev/vg_group/lvroot
~~~

### <h3 style="font-size: 2.1em;">3.3. Montagem do Sistema</h3>

Para que o sistema seja instalado vamos montar os as partições.

Primeiro vamos montar o "root" que vai servir de base para o nosso "home":

~~~text
mount /dev/vg_group/lvroot /mnt
~~~

Em seguida, criamos a pasta da /home dentro desse novo sistema e montamos o volume correspondente:

~~~text
mkdir /mnt/home
mount /dev/vg_group/lvhome /mnt/home
~~~

Voltando para o boot, agora vamos montar aonde os arquivos de inicialização vão ser armazenados:

~~~text
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
~~~

### <h3 style="font-size: 2.1em;">3.4. Baixar e configurar sistema</h3>

Vamos então usar um comando que instala o archlinux nos diretórios que montamos:

~~~text
pacstrap -K /mnt base linux linux-firmware lvm2 nano
~~~

>**Nota:** Os pacotes `base` `linux` `linux-firmware` são a base do sistema, obrigatórios para que o sistema em si exista. Já `lvm2` é obrigatório no nosso caso, ele contém as ferramentas para que o inicializador entenda as partições que criamos. Por último o `nano` é totalmente opcional, ele é um editor de arquivos muitissimo simples de terminal e vai ser útil posteriormente para editar arquivos, ele pode ser removido sem problema algum e trocado por outro de sua escolha.

Ele vai transferir os arquivos do seu pendrive para o HDD ou SSD e isso pode demorar algum tempo, tome um café!

Depois de isntalar tudo, precisamos salvar como o sistema foi montado gerando um arquivo chamado fstab:

    genfstab -U /mnt >> /mnt/etc/fstab

Esse arquivo contém uma tabela que informa como os sistema deve ser montado sempre que inicializar

Estamos nos finalmentes agora! Devemos entrar dentro do sistema e configurar tudo que o resto do sistema:

~~~text
arch-chroot /mnt
~~~

~~~text
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
~~~
~~~text
hwclock --systohc
~~~

~~~text
locale-gen
~~~
~~~text
nano /etc/locale.conf
~~~

E cole: LANG=pt_BR.UTF-8

~~~text
nano /etc/vconsole.conf
~~~

E cole: KEYMAP=br-abnt2

~~~text
nano /etc/hostname
~~~
E digite o nome da sua máquina.

