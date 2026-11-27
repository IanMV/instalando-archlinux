# Instalação do Arch Linux

## 1. Baixar imagem de instalação do Arch Linux

As imagens do Arch Linux e assinaturas de arquivo estão disponíveis  em [https://archlinux.org/download/](https://archlinux.org/download/).

Nessa página estão listados métodos e tipos de imagens do Arch Linux. Foque no _download_ via HTTP direto, escolha o repositório mais próximo à você para um melhor tempo e estabilidade no _download_ (pode orientar-se pelas siglas das universidades).

Antes de instalar, recomendo aplicar algumas verificações de segurança para garantir que a imagem não esteja adulterada ou corrompida. Então baixe também o arquivo `.sig` (Clique no link "PGP signature").

A imagem e o arquivo de assinatura devem estar no mesmo diretório!

Salve a chave PGP do Arch Linux no banco do GnuPG. A chave pública está disponível no servidor de chaves do Ubuntu:

``` shell
gpg --keyserver keyserver.ubuntu.com --recv-keys 0x54449A5C
```

Ou no servidor WKD (Web Key Directory):

``` shell
gpg --auto-key-locate clear,wkd -v --locate-external-key pierre@archlinux.org
```

!!! note "Nota"

    Caso você esteja em um ambiente **Windows**, baixe o [gpg4win](https://www.gpg4win.org/) para conseguir usar o comando.

Estando no diretório dos arquivos, verifique a assinatura:

``` shell
gpg --verify archlinux-xxxx.xx.xx-x86_64.iso.sig archlinux-xxxx.xx.xx-x86_64.iso
```

``` console { .no-copy .no-select hl_lines="4 8" title="Saída esperada" }
gpg: Signature made Sun 01 Mar 2026 07:46:18 AM -03
gpg:                using EDDSA key 3E80CA1A8B89F69CBA57D98A76A5EF9054449A5C
gpg:                issuer "pierre@archlinux.org"
gpg: Good signature from "Pierre Schmitz <pierre@archlinux.org>" [unknown]
gpg:                 aka "Pierre Schmitz <pierre@archlinux.de>" [unknown]
gpg: WARNING: The keys User ID is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 3E80 CA1A 8B89 F69C BA57 D98A 76A5 EF90 5444 9A5C
```

Vê o `Primary key fingerprint`? Ele deve ter esse valor: `3E80 CA1A 8B89 F69C BA57 D98A 76A5 EF90 5444 9A5C`.

A saída deve indicar uma boa assinatura com: `Good signature from  "Pierre Schmitz <pierre@archlinux.org>"`.

Se os dois coincidirem, sua imagem está autêntica (e consequentemente íntegra)!

Não se assuste com o `WARNING` em letras garrafais, é apenas um aviso que diz que você não assinou a chave pública do Pierre com a sua privada.

??? info "O que é a verificação por PGP?"

    A verificação por PGP (Pretty Good Privacy) permite verificar a autenticidade e a integridade de um arquivo. O desenvolvedor assina o arquivo com uma chave privada, e a assinatura é verificada com a chave pública correspondente.

    O _fingeprint_ é como a identidade da chave pública. Ele permanece imutável enquanto a chave pública for a mesma.

    Você pode pensar: “De que adianta conferir o _fingerprint_ no site oficial se um invasor conseguir hackeá-lo e substituir tanto a ISO quanto a chave pública?”. É uma preocupação válida.

    Ao buscar a chave em servidores independentes (como o da Canonical) e comparar seu fingerprint com outras fontes confiáveis, como wikis, fóruns antigos e publicações dos próprios desenvolvedores, você aumenta a confiança de que a chave é legítima e, consequentemente, de que a assinatura do arquivo é confiável.

    Este tutorial também serve como uma referência adicional para comparação do fingerprint.

## 2. Criar mídia de instalação

É necessário usar um CD, pendrive ou cartão de memória inicializáveis com a imagem do Arch!

Tem um leque de programas que criam mídias de instalação, com a grande maioria suportando Arch Linux. Você pode usar [Rufus](https://rufus.ie/pt_BR/#download) ou [Ventoy](https://www.ventoy.net/en/download.html).

Recomendo o uso do Ventoy. Ele permite armazenar diferentes imagens em uma única mídia. Além disso, é muito intuitivo.

Você pode verificar a integridade do Ventoy também:

=== "Linux"

    ``` shell
    sha256sum ventoy-x.x.xx-linux.tar.gz
    ```

=== "Windows"

    ``` shell
    certutil -hashfile ventoy-x.x.xx-windows.zip SHA256
    ```

O número na saída do comando deve bater com o número contido no arquivo `sha256.txt` da [última versão](https://github.com/ventoy/Ventoy/releases). O Ventoy ao contrário da `.iso` do arch não possui a verificação PGP.

## 3. Instalar Arch Linux

### 3.1. Ajustar ambiente de instalação

Estas configurações não influenciarão o sistema final, apenas ajudam enquanto o sistema é instalado. Mais pra frente algumas dessas configurações deverão ser ajustadas novamente.

Liste os leiautes de teclado disponíveis:

``` shell
localectl list-keymaps
```

Uma lista extensa de leiautes vai aparecer, tantos que vão extrapolar a tela do terminal. Use as teclas ++page-up++ e ++page-down++, respectivamente para subir e descer na página. Saia apertando ++q++.

Dentre os listados, selecione o seu:

``` shell
loadkeys br-abnt2
```

!!! note "Nota"

    O leiaute **br-abnt2** é o padrão do teclados brasileiros, mas escolha o que se encaixa corretamente com o seu!

Opte por usar o comando abaixo para limpar a tela do terminal:

``` shell
clear
```

Alguns monitores apresentam uma grande densidade de pixels, se for o seu caso, notará que as letras estão bem miúdas.

Liste as fontes de console disponíves:

``` shell
ls /usr/share/kbd/consolefonts/
```

Selecione uma fonte:

``` shell
setfont ter-128b
```

Visualize informações úteis do seu relógio:

``` shell
timedatectl
```

Selecione o seu fuso horário:

``` shell
timedatectl set-timezone America/Sao_Paulo
```

### 3.2. Organizar diretórios

Vindo do Windows ou de distribuições linux mais abstratas você pode nunca ter lidado com partições, e talvez nem saiba o que sejam. Mal sabe você, que são elas quem ajudam com a manutenção e organização do sistema. Elas são divisões lógicas nos espaços físicos dos SSDs e HDDs reservadas para determinados tipos de arquivos (arquivos pessoais e configurações, _logs_ do sistema, arquivos do sistema e entre muitos outros).

Formatando o Windows, tem de escolher manter os arquivos pessoais, ou apagar eles. Bem, escolher manter eles só é possível porque esses arquivos estão armazenados em uma partição diferente da partição em que o arquivos de sistema estão instalados.

Essas divisões lógicas são referenciadas em uma tabela de partição, essa que ajuda a localizar as partições, para que os seus dados possam ser lidos e armazenados. Existem muitas tabelas de partições, mas para usarmos o Arch devemos usar a GPT (GUID Partition Table). As outras são de nichos específicos: sitemas embarcados e outros. Caso a placa-mãe da máquina seja antiga, e não consiga reconhecer a tabela GPT. Então você vai usar a tabela MBR (Master Boot Record).

A MBR foi criada na década de 80, ela usa padrão antigo que servia para computadores muito limitados em comparação com hoje em dia. Ela foi criada para inicialização BIOS (Basic Input/Output System), mas essa também está defasada. A tabela MBR tem um limite de reconhecer no máximo 4 partições e é compatível com discos de no máximo 2 terabytes (o excesso fica inutilizável).

O padrão moderno hoje é a tabela GPT. Criada para inicialização UEFI (Unified Extensible Firmware Interface). Essa consegue suportar até 128 partições e é compatível com discos com até 9 zetabytes

Vale lembrar, mesmo que o seu pc/notebook use inicialização BIOS. **Ele ainda pode suportar GPT!** GPT não foi desenvolvido exatamente para esse modo de inicialização, mas ainda há compatibilidade.

Verifique seu modo de inicialização:

``` shell
cat /sys/firmware/efi/fw_platform_size
```

Se na saída retornar os _bits_ do processador, sua máquina inicializou em UEFI.

Esses modos são definidos nas configurações da sua placa-mãe.Algumas placas mães permitem alternar entre os modos, **e é recomendado usar UEFI**. Acesse reniciando seu pc/notebook e apertando, normalmente ++f2++, ++f10++ ou ++delete++, repetidamente.

Antes de criar a tabela e as partições é necessário saber qual disco é o correto.

Liste todos os discos (dispositivos de armzenamento) em que sua máquina está conectada:

``` shell
lsblk -l
```

!!! note "Nota"

    O dispositivo loop0, não é um disco físico ligado na máquina, como o sda. Durante a instalação, o sistema do Arch é carregado na memória RAM. Isso permite executar programas como o `fdisk -l`.

**Nessa etapa você tem de tomar cuidado para não particionar o disco errado**. Todos os dispositivos de armazenamento de memória, como Cartões SD e pendrives vão aparecer. Normalmente os HDDs ou SSDs SATA III aparecem como sda, sdb, sdc... Para os SSDs NVMe, os discos aparecem como nvme0n1, nvme1n1...

Seus arquivos pessoais e configurações da distribuição linux anterior estão na partição
`/home`. **Caso queira mantê-los, a tabela e essa partição devem permanecer intactos.**

Veja também que alguns dispositivos terminam em números como: sda**1** e sda**2**, nvme0n1**p1** e nvme0n1**p2**. Os números indicam as partições de cada disco. Exemplos: partição sda1 sendo do disco sda; a partição nvme0n1p1 sendo do disco nvme0n1.

Se habitue com o comando `parted`([veja a documentação](https://www.gnu.org/software/parted/manual/parted.html)):

``` shell { .no-copy }
parted [option] device [command [argument]]
```

#### 3.2.1. Criar tabela

Exclua as partições existentes com:

``` shell
parted /dev/sda rm 1
```

!!! note "Nota"

    O número das partições é o número depois do dispositivo. O comando acima elimina a partição 1 do dispositivo sda.

Este comando apenas remove a referência dessa partição da tabela, os arquivos ainda não foram excluídos!

**Faça o processo acima com todas as partições antes de prosseguir.**

Crie ou altere a tabela de partição:

=== "GPT"

    ``` shell
    parted /dev/sda mklabel gpt
    ```

=== "MBR"

    ``` shell
    parted /dev/sda mklabel msdos
    ```

!!! note "Nota"

    Lembre-se de trocar /dev/sda pelo caminho correto do seu disco.

Confira que a tabela foi criada:

``` shell
fdisk -l
```

#### 3.2.2. Particionar discos

Você pode não saber exatamente como quer particionar o sistema nesse momento, e querer mudar mais pra frente. O particionamento normal não permite alterar as partições (não sem muita dificuldade).

Então usar a ferramenta LVM (Logical Volume Manager) é uma boa alternativa. Ela usa apenas uma grande partição do disco, mas cria uma camada lógica por cima que permite alterar partições com muita facilidade. Ao invés de termos partições engessadas, temos uma camada de lógica com partições dinâmicas. **O _trade-off_ de usar essa ferramenta é que ela causa mais _overheading_ para _cpu_ processar os arquivos.**

Mas antes de usar o LVM, é importante saber que ele não é compatível com _bootloaders_. Os _bootloaders_ são a ponte entre a inicialização BIOS ou UEFI e o kernel do linux. É o GRUB, por exemplo, que inicia o `systemd` do Arch. O _bootloader_ deve estar em uma partição normal para que o sistema de inicialização reconheça.

O GRUB é moderno e amplamente utilizado.

Você pode estar nas seguintes situações: ^^BIOS/MBR^^, ^^BIOS/GPT^^ e ^^UEFI/GPT^^. Respectivamente sistema de inicialização e tabela. Pule para a sua situação específica.

##### 3.2.2.1. BIOS/MBR

A tabela MBR, ao ser criada, reserva os primeiros 512 Bytes do disco para o código de inicialização BIOS. O GRUB aproveita esse espaço e instala a sua `core.img` (imagem de carregamento do GRUB).

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, reconhecida pela placa-mãe que trata de carregar todo o sistema. A depender de quantos kernels e sistemas operacionais você vai usar, precisará alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Partição de boot:

``` shell
parted /dev/sda mkpart primary ext4 2MiB 514MiB
```

!!! note "Nota"

    2MiB indica aonde a partição começa dentro do disco, e 514MiB indica aonde a partição acaba dentro do disco.

    Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.

    Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.

    Esse é o **alinhamento de setores**.

Aplique a FLAG (FLAGs fornecem informações sobre as partições) de boot para que a placa-mãe reconheça que essa partição é inicializável:

``` shell
parted /dev/sda set 1 boot on
```

Formate e pronto!

``` shell
mkfs.ext4 /dev/sda1
```

##### 3.2.2.2. BIOS/GPT

A tabela GPT, ao contrário da tabela MBR, não cria um espaço reservado para o código BIOS. Então para instalar o GRUB precisamos criar uma partição para que sua `core.img` (imagem de carregamento do GRUB) seja armazenada. Chamada de **BIOS Boot Partition**, não precisamos de mais de 2MiB e nem de um sistema de arquivos:

``` shell
parted /dev/sda mkpart primary 2MiB 4MiB
```

!!! note "Nota"

    2MiB indica aonde a partição começa dentro do disco, e 4MiB indica aonde a partição acaba dentro do disco.

    Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.

    Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.

    Esse é o **alinhamento de setores**.

Aplique uma FLAG (FLAGs fornecem informações sobre as partições) que indica que o GRUB vai ser armazenado ali:

``` shell
parted /dev/sda set 1 bios_grub on
```

Para que o sistema funcione, instalamos o kernel e o GRUB em uma partição, reconhecida pela placa-mãe que trata de carregar todo o sistema. A depender de quantos kernels e sistemas operacionais você vai usar, precisará alocar bastante espaço. O recomendado para a partição de boot é entre 512MiB e 1GiB, garantindo que você possa atualizar o kernel ou instalar versões alternativas (como o linux-lts) sem falta de espaço.

Partição de boot:

``` shell
parted /dev/sda mkpart primary ext4 4MiB 516MiB
```

Aplique a FLAG de boot para que a placa-mãe reconheça essa partição como inicializável:

``` shell
parted /dev/sda set 2 boot on
```

Formate e pronto!

``` shell
mkfs.ext4 /dev/sda2
```

##### 3.2.2.3. UEFI/GPT

Diferente da inicialização BIOS, os sistemas baseados em UEFI não procuram por códigos de inicialização ocultos nos primeiros setores do disco. UEFI lê arquivos diretamente de uma partição formatada em FAT32, chamada de ESP (EFI System Partition).

É dentro dessa partição que o GRUB vai instalar o seu arquivo `.efi`. O tamanho recomendado para a partição EFI varia entre 512MiB e 1GiB para garantir que haja espaço de sobra para múltiplos bootloaders ou kernels (como o linux-lts):

``` shell
parted /dev/sda mkpart primary fat32 2MiB 514MiB
```

!!! note "Nota"

    2MiB indica onde a partição começa dentro do disco, e 514MiB indica onde ela acaba.

    Mas porque começar em 2MiB e não em 0? Bem, discos modernos são formados fisicamente por blocos de 4KiB e os controladores acessam bloco por bloco na hora da leitura e da escrita.

    Se as partições não estiverem alinhadas com esses blocos, os dados ocupam dois blocos por vez, o que causa maior processamento.

    Esse é o **alinhamento de setores**.

Aplique a FLAG (FLAGs fornecem informações sobre as partições) de ESP para que a placa-mãe reconheça essa partição como inicializável:

``` shell
parted /dev/sda set 1 esp on
```

Formate e pronto!

``` shell
mkfs.vfat -F 32 /dev/sda1
```

##### 3.2.2.4. LVM

Use novamente o comando `parted` para reservar todo o espaço restante do disco:

``` shell
parted /dev/sda mkpart primary 514MiB 100%
```

!!! note "Nota"

    Lembre-se de que os dois valores finais no comando indicam onde a partição inicia e onde termina, respetivamente. Reservar mais ou menos espaço nas etapas anteriores, altera os valores desse comando. Inicie exatamente no mesmo ponto onde a partição anterior terminou.

Aplique a FLAG do LVM:

``` shell
parted /dev/sda set 2 lvm on
```

**Mas como o LVM funciona?**

``` mermaid
graph BT
    PV["Physical Volume<br/>(PV)<br/>/dev/sda, /dev/sdb"] --> VG["Volume Group<br/>(VG)<br/>vg_group"]
    VG --> LV1["Logical Volume<br/>(LV) lvhome<br/>-> /home"]
    VG --> LV2["Logical Volume<br/>(LV) lvroot<br/>-> /"]
```

Esse diagrama ilustra a hierarquia do LVM.

Na parte baixa da hierarquia ficam os Physical Volumes, que são os dispositivos físicos de armazenamento. São PVs aquelas partições que definimos com a flag lvm.

Crie um PV com a partição reservada:

``` shell
pvcreate /dev/sda2
```

Liste informações sobre os volumes físicos:

``` shell
pvdisplay
```

No meio da hierarquia ficam os Volumes Groups, são grupos de PVs e representam um sistema inteiro. O Arch Linux fica em um grupo de volume, se for usar _dual-boot_ o seu Windows, por exemplo, ficaria em outro grupo.

Crie um grupo e informe quais PVs fazem parte dele:

``` shell
vgcreate vg_group /dev/sda2
```

Liste informações sobre os grupos de volumes:

``` shell
vgdisplay
```

Na parte alta da hierarquia ficam os Logical Volumes, que são as nossas partições convencionais, como `/home` ou `/`.

Crie um LV para a partição `/home`:

``` shell
lvcreate -L 5G -n lvhome vg_group
```

!!! note "Nota"

    O argumento `-L` define que o espaço reservado para a partição tem um valor sólido, nesse caso 5 Gigabytes. O argumento `-n` define o nome do volume lógico, nesse caso **lvhome**. O último argumento informa em qual grupo esse volume lógico pertencerá.

Crie um LV para a partição `/`:

``` shell
lvcreate -l 100%FREE -n lvroot vg_group
```

!!! note "Nota"

    O argumento `-l` define que o espaço reservado para a partição tem um valor dinâmico, nesse caso ele vai ocupar todo espaço livre do grupo de volumes.

Liste as informações sobre todos os volumes lógicos:

``` shell
lvdisplay
```

Os volumes lógicos comportam-se como blocos de disco vazios. Para que possamos gravar dados neles, precisamos formatar com um Sistema de Arquivos/Ficheiros (Filesystem).

O Sistema de Arquivos é a estrutura organizacional que dita como os dados são guardados, indexados e lidos pelo sistema operacional. Cada um com propósitos diferentes:

**ext4 (Fourth Extended Filesystem):**
: É o sistema de arquivos padrão, mais estável e testado do ecossistema Linux. É seguro contra falhas de energia e possui excelente desempenho geral.

**Btrfs (B-tree File System):**
: Um sistema moderno focado em recursos avançados. Ele suporta snapshots nativos (copiar o estado do sistema instantaneamente para poder restaurá-lo em segundos caso algo quebre), compressão de dados em tempo real e redimensionamento simples.

**XFS (Extensible File System):**
: Escalável e com excelente desempenho para servidores ou computadores que lidam com arquivos massivos (como bases de dados pesadas ou edição de vídeo de alta resolução).

**F2FS (Flash-Friendly File System):**
: Desenvolvido especificamente para memórias NAND Flash (como SSDs NVMe modernos e cartões SD). Ele otimiza a vida útil e a velocidade de escrita. É focado na arquitetura física destes dispositivos.

Formate as duas partições com ext4:

``` shell
mkfs.ext4 /dev/vg_group/lvhome
mkfs.ext4 /dev/vg_group/lvroot
```

### 3.3. Montagem do Sistema

Monte o `/` que vai servir de base para a `/home`:

``` shell
mount /dev/vg_group/lvroot /mnt
```

Crie `/home`:

``` shell
mkdir /mnt/home
mount /dev/vg_group/lvhome /mnt/home
```

Monte onde os arquivos de inicialização vão ser armazenados:

=== "GPT"

    ``` shell
    mkdir -p /mnt/boot/efi
    mount /dev/sda1 /mnt/boot/efi
    ```

=== "MBR"

    ``` shell
    mkdir -p /mnt/boot
    mount /dev/sda1 /mnt/boot
    ```

### 3.4. Conectar à rede WIFI

Esta etapa não é necessária se sua rede é cabeada.

Entre no terminal do `iwctl` para configurar a rede WIFI:

``` shell
iwctl
```

Identifique a sua placa de rede:

``` shell
device list
```

Substitua o nome da sua placa nos comandos posteriores.

Ative a sua interface de rede:

``` shell
device placa set-property Powered on
```

Escaneie as redes locais:

``` shell
station placa scan
```

Exiba as redes encontradas:

``` shell
station placa get-networks
```

Conecte-se a sua rede:

``` shell
station placa connect "NOME_DA_REDE"
```

Um _prompt_ de senha será solicitado

### 3.5. Baixar e configurar sistema

Instale o Arch Linux nos diretórios montados:

``` shell
pacstrap -K /mnt base linux linux-firmware lvm2 nano networkmanager sudo
```

!!! note "Nota"

    Os pacotes `base`, `linux` e `linux-firmware` são a base do sistema, obrigatórios para que o sistema em si exista. Já o `lvm2` é obrigatório nesse caso, pois contém as ferramentas para que o inicializador entenda as partições que criamos. O `networkmanager` gerencia as conexões de rede (cabo e Wi-Fi) do sistema final, e o `sudo` permite executar comandos administrativos com um usuário comum. Por último, o `nano` é totalmente opcional, ele é um editor de arquivos simples de terminal e vai ser útil posteriormente para editar arquivos; ele pode ser removido sem problema algum e trocado por outro de sua escolha.

Ele vai transferir os arquivos do seu pendrive para o HDD ou SSD e isso pode demorar algum tempo, tome um café!

Assim que instalar, salve como o sistema foi montado gerando um arquivo chamado `fstab`:

``` shell
genfstab -U /mnt >> /mnt/etc/fstab
```

Esse arquivo contém uma tabela que informa como o sistema deve ser montado sempre que inicializar.

Agora os finalmentes!

Entrar no sistema e configurar:

``` shell
arch-chroot /mnt
```

Defina o fuso horário:

``` shell
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
```

Sincronize o relógio do sistema com o relógio da placa-mãe:

``` shell
hwclock --systohc
```

Edite o arquivo de idiomas e descomente (remova o `#`) a linha `pt_BR.UTF-8 UTF-8`:

``` shell
nano /etc/locale.gen
```

Gere os arquivos de idiomas:

``` shell
locale-gen
```

Edite o arquivo de idiomas e cole `LANG=pt_BR.UTF-8`:

``` shell
nano /etc/locale.conf
```

Edite o arquivo do console virtual e cole `KEYMAP=br-abnt2`:

``` shell
nano /etc/vconsole.conf
```

Edite o arquivo de nome da máquina e digite o nome da sua máquina:

``` shell
nano /etc/hostname
```

Defina a senha do usuário `root` (administrador do sistema):

``` shell
passwd
```

!!! note "Nota"

    Por segurança, os caracteres não aparecem na tela enquanto você digita a senha. Digite a senha, aperte ++enter++ e repita para confirmar.

Crie um usuário normal para o uso diário do sistema (substitua `nome_do_usuario` pelo nome desejado):

``` shell
useradd -m -G wheel -s /bin/bash nome_do_usuario
```

!!! note "Nota"

    O argumento `-m` cria o diretório pessoal do usuário em `/home/nome_do_usuario`. O argumento `-G wheel` adiciona o usuário ao grupo `wheel` (que permite usar o comando `sudo`). O argumento `-s /bin/bash` define o `bash` como shell padrão.

Defina a senha para o usuário criado:

``` shell
passwd nome_do_usuario
```

Permita que os usuários do grupo `wheel` utilizem o comando `sudo`. Abra o arquivo de configuração com o `visudo`:

``` shell
EDITOR=nano visudo
```

Procure e descomente (remova o `#`) a linha `%wheel ALL=(ALL:ALL) ALL`.

Ative o `NetworkManager` para que ele seja iniciado automaticamente junto com o sistema:

``` shell
systemctl enable NetworkManager
```

Saia do ambiente `arch-chroot` (ou pressione ++ctrl+d++):

``` shell
exit
```

Desmonte todas as partições montadas em `/mnt`:

``` shell
umount -R /mnt
```

!!! note "Nota"

    O argumento `-R` desmonta as partições de forma recursiva (incluindo `/mnt/home` e `/mnt/boot/efi`). Fazer isso manualmente permite identificar caso alguma partição ainda esteja ocupada antes de reiniciar.

Por fim, reinicie a máquina:

``` shell
reboot
```

!!! note "Nota"

    Lembre-se de remover a mídia de instalação (pendrive, CD ou cartão de memória) ao reiniciar para que o computador inicialize no novo sistema instalado.

