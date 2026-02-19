Sempre que o sistema recebe atualizações, alguns arquivos que são criados com configurações de fábrica, podem ser sobreescritos. Quando você usa:

    sudo systemctl edit
    
O sistema cria automaticamente um diretório chamado `servico.d/` e um arquivo chamado `override.conf` dentro dele para que futuramente as configurações sobrevivam a atualizações. Além de que o systemctl verifica erros de sintaxe antes de salvar. Normalmente a convenção de uso desses arquivos é de: **se você quer mudar *como ou quando* um serviço inicia, use *systemctl edit***.

Já para edição de arquivos de configuração (geralmente terminando em `.conf`) usando: 

    sudo nano

A convenção é de: **se você quer mudar *regras internas* do software, use *sudo nano***

Diferente das unidades do systemd, esses arquivos residem permanentemente em /etc/ e são projetados para serem editados diretamente, pois controlam parâmetros lógicos que o sistema de "overrides" do systemctl não alcança.

---

O sistemd pode receber listas nas configurações dos serviços, então não duplicar a linha com as opções de configuração vazias pode dizer a ele **"faça isso E TAMBÉM isso"**. Em linhas de opção única lógica é necessário essa linha vazia para dizer ao serviço para esquecer a configuração padrão.