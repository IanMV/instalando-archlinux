# Manutenção

## Use funções trim no seu SSD!

Nos HDDs os dados são gravados no prato magnético, e quando um arquivo é excluído ele se mantém lá mas fica disposto a ser substituido por um outro dado. Diferentemente dos SSDs que usam tecnologia NAND Flash, que usa de um processo elétrico complexo para armazenar os dados.

Os SSDs não conseguem armazenar novos dados fazendo uma substituição dos dados excluídos, eles precisam limpar os dados e a carga elétrica (de 0's e 1's) dentro de cada bloco para enfim conseguir armazenar novos dados. Isso é uma limitação física da própria arquitetura da tecnologia.

Esse processo pode ser um problema pra vida útil do SSD e para os tempos de gravação de novos dados. Que na hora de guardar dados em um bloco, precisa move-los para outra memória (DRAM ou RAM), limpar o bloco e assim gravar todos os dados que já estavam lá, mais os novos que chegaram. Esse problema se chama **Write Amplification**.

A função TRIM resolve esse problema e mais alguns outros!

 E ele já vem por padrão no pacote **utils-linux** dos repositórios oficiais!!!

Comando para usá-lo manualmente:

    sudo fstrim -v -a
Este comando usa a função trim em todas as partições em que o sitema permanece (flag -a, --all) mostrando quantos dados foram trimados (flag -v, --verbose), se você tiver muito armazenamento pode demorar.

Mas é recomendado que ative o serviço no systemD:

    sudo systemctl enable --now fstrim.timer

Também é recomendado para qualquer que seja a finalidade do sistema, deixar a função diária:

     sudo systemctl edit fstrim.timer

>**Nota técnica**: Veja sobre a diferença de editar serviços usando ***sudo systemctl edit*** para editar o próprio arquivo usando um ***sudo nano***. Aqui.

Deixe mais ou menos assim:

    [Timer]
    OnCalendar=
    OnCalendar=daily

>**Nota técnica**: Por que está duplicado? Veja aqui.
  


O TRIM é quem sincroniza o sistema de arquivos com o controlador do SSD. Ele informa ao hardware quais setores não contêm mais dados válidos, permitindo que o drive gerencie seu espaço interno de forma eficiente, evitando lentidão em escritas futuras e reduzindo o desgaste prematuro das células de memória.

## Cache do gerenciador de pacotes

O pacman mantém todas as versões que foram instaladas dos softwares em arquivos comprimidos, e quando eles são atualizados, essas versões são mantidas também.

É muito útil pra manutenção e estabilidade do sistema uma vez que você pode retroceder pra uma versão anterior que você já tenha tido, mas porém entretanto todavia, o tempo passa, os caches vão sendo mantidos e o sistema começa a inchar.

Os arquivos de cache ficam em `/var/cache/pacman/pkg/`

Então instale esse pacote com vários scripts relacionados a manutenção do pacman:

    sudo pacman -Syu pacman-contrib

E depois use esse script:

    sudo paccache -r

Agora o sistema mantém apenas as 3 versões mais recentes de cada pacote (flag -r, --remove). Mantém 3 versões como comportamento por padrão.

## Logs excessivos do sistema

Conforme o tempo passa logs antigos vão se acumulando no ***journald*** do sistema de arquivos. Limitar a um tamanho máximo ou um tempo máximo de permanência dos logs é importante. 

Para limpar manualmente os logs por tamanho:

    sudo journalctl --vacuum-size=500M

E para limpar manualmente os logs por tempo:

    sudo journalctl --vacuum-time=15d

Mas a melhor pártica mesmo para largar essa parte do sistema, é limitar por configuração:

    sudo nano /etc/systemd/journald.conf

Descomente e altere as seguintes linhas:

- **SystemMaxUse=500M**: Define o tamanho máximo que o log pode ocupar no disco.

- **MaxRetentionSec=1month**: Define por quanto tempo um log deve ser guardado antes de ser deletado.

Após salvar, reinicie o serviço para aplicar as mudanças:

    sudo systemctl restart systemd-journald

>**Nota técnica**: Veja sobre a diferença de editar serviços usando ***sudo systemctl edit*** para editar o próprio arquivo usando um ***sudo nano***. Aqui.


## Atualização do Sistema e Retrocesso de Versões