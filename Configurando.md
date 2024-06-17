# 1.Instalação
<p align="center">
  <img src="https://github.com/joanacristinacs/Windows-Server-/blob/main/Windows-Server-Banner.png" alt="Windows Server Banner" />
</p>
O Windows Server é um sistema operacional criado pela Microsoft, idealizado especialmente para servidores e infraestrutura de rede. Ele oferece uma gama extensa de recursos avançados, como compartilhamento de arquivos, serviços de diretório, virtualização e gerenciamento centralizado. Este sistema é amplamente utilizado por organizações de diferentes tamanhos e é altamente compatível com uma grande variedade de aplicativos de terceiros. O Windows Server vem em várias edições, permitindo que as empresas escolham a versão mais adequada às suas necessidades específicas. Em resumo, é uma solução confiável para hospedar serviços e aplicativos empresariais. Espero que este guia seja de grande ajuda para você. Bons estudos!

## 1.2 Baixar o .iso
- Visite o [site oficial](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) para baixar o arquivo .iso do Windows Server 2016. Vou utilizar a versão em Inglês (Estados Unidos) de 64 bits.
- Espere até que o download seja finalizado para continuar com a instalação.

![baixar iso](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-13%20195110.png)

## 1.3 Criar uma máquina virtual no VirtualBox
- Com o VirtualBox aberto basta clicar em “Máquina -> Novo
- No próximo passo, deve-se selecionar um nome para o servidor, a pasta onde a máquina virtual será salva e o arquivo .iso que foi baixado anteriormente. 

![criar maquina virtual](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-13%20200255.png)
![VB PASSOS:1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-13%20200515.png)
- No passo seguinte é destinado a configuração do “Hardware” da máquina virtual, você pode escolher de acordo com as limitações da sua máquina.
![MEMORIA](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-13%20200835.png)
- Ao final irá aparecer um resumo da configurações feitas, para prosseguir basta clicar em “finalizar"
![resumo](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-13%20201153.png)
⚠️Obs: Antes de começar a instalação altere a configuração de rede de modo NAT para o modo BRIGDE
- Depois de fazer as mudanças necessárias, clique no botão "Iniciar" para começar o processo de instalação.

## 1.4 Instalação do Windows Server 2016
- Na tela de seleção do sistema operacional, selecione a opção "Windows Server 2016 Standard Evaluation (Desktop Experience)" para instalar a versão padrão com interface gráfica.
- Aceite os termos para continuar.
- Escolha o tipo de instalação "Custom: Install Windows only (advanced)" para fazer uma instalação personalizada e prossiga clicando em "Next".
- Aguarde enquanto o Windows Server é instalado no disco que você escolheu. Uma vez concluída a instalação, o sistema será reiniciado automaticamente. Aguarde enquanto o Windows Server realiza as configurações iniciais.
- Feito, a instalação está finalizada. Agora você está na área de trabalho do Windows Server.
![conclusão](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-14%20100925.png)

# 2. Primeiros Passos Windows Server
![inicio gerenc](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-14%20100925.png)
Esta é a tela inicial do Gerenciador do Servidor, onde você pode realizar várias configurações essenciais.

- Local Server/Servidor Local: Apresenta informações cruciais sobre o servidor, como nome, data e hora, status das atualizações, configurações do firewall, entre outros.

- All Servers/Todos os Servidores: Mostra uma lista de todos os servidores conectados à rede.

- File and Storage Services/Serviços de Arquivos e Armazenamento: O compartilhamento de arquivos é uma funcionalidade integrada ao servidor. Recomenda-se revisar e ajustar as configurações padrão conforme necessário.

## 2.1 - Alterar o nome do servidor
1. Inicie o Gerenciador do Servidor (Server Manager).
2. Vá para o menu "Local Server".
3. Clique no nome do computador. Isso abrirá uma janela para configurar as propriedades do sistema.
4. Insira uma descrição para o computador.
5. Clique em "Change". Isso abrirá outra janela para modificar o nome do computador.
6. Digite o novo nome do computador.
7. Clique em "OK" e depois em "Apply" para confirmar as alterações. O sistema solicitará um reinício; clique em "'Restart'" para concluir o processo.
![alterar nome](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-14%20150947.png)

## 2.2 - Atualizando o sistema
1. Abra o menu Iniciar clicando no ícone do Windows no canto inferior esquerdo da tela ou pressionando a tecla do logotipo do Windows no teclado. No menu Iniciar, clique em "Settings". Isso abrirá o aplicativo Configurações do Windows.
2. Dentro das Configurações, role para baixo e clique em "Update and Security".
3. Na seção "Update and Security", clique na opção "Windows Update" no painel esquerdo.
4. No painel direito, você verá informações sobre as atualizações disponíveis e o status do seu sistema em relação às atualizações. Clique em "Check updates" para iniciar manualmente a verificação por novas atualizações.
5. O Windows Server 2016 começará a procurar por atualizações disponíveis. Se houver atualizações pendentes, você verá uma lista delas.
6. Para baixar e instalar as atualizações, clique em "Baixar" ou "Baixar e instalar" dependendo das opções disponíveis para cada atualização listada.
![pas 1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-14%20151219.png)
![pas2 ](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-14%20151412.png)

## 2.3 - Configuração do IP
1. Abra as configurações de rede do servidor.
2. Procure pela opção que controla o modo DHCP e desative-a.
3. Depois de desativar o DHCP, você poderá configurar manualmente o IP.
4. No Gerenciador do Servidor, clique em "Local Server" no painel esquerdo.
5. Na seção "Properties", ao lado de "IP Address", clique em "IPv4".
6. Isso abrirá a janela "Local Area Connection Properties" ou "Internet Protocol Version 4 (TCP/IPv4) Properties".
7. Na janela de propriedades, selecione a opção "Use the following IP address.".
8. Insira o endereço IP estático desejado no campo "IP Address", a máscara de sub-rede no campo "Subnet mask" e o gateway padrão no campo "Default gateway".
9. Clique em "OK" para aplicar as alterações e fechar a janela.
Após configurar o IP estático, você poderá acessar o servidor por meio do endereço IP que você definiu.
![config IP](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20114103.png)

# 3. IIS (web) & FTP
## 3.1 O são IIS & FTP?
O IIS (Internet Information Services) é um servidor web desenvolvido pela Microsoft para sistemas operacionais Windows, proporcionando uma plataforma robusta para hospedar sites, aplicativos e serviços na web. Como componente central do Windows Server, ele suporta uma variedade de protocolos de comunicação, incluindo HTTP, HTTPS, FTP, SMTP, entre outros.

Por outro lado, o FTP (File Transfer Protocol) é um protocolo padrão de rede usado para transferir arquivos entre um cliente e um servidor em uma rede TCP/IP. Ele possibilita operações como upload, download, exclusão e renomeação de arquivos em servidores remotos

## 3.2 Instalação dos serviços ISS e FTP
1. Abra o Dashboard do Server Manager e clique em "Manage", em seguida, selecione "Add roles and features". Isso iniciará o assistente para adicionar funções e recursos. <br>
![manage 1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20114418.png)<br>
2. Na aba "Installation Type", escolha "Role-based or feature-based installation" e clique em "Next".<br>
![pass1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20114505.png)<br>

3. Na aba "Server Selection", escolha "Select a server from the server pool", selecione o servidor desejado e clique em "Next".
4. 4 - Na aba "Server Roles", selecione "Web Server (IIS)" e clique em "Next". Isso abrirá uma nova página (Add Roles and Features Wizard) para adicionar as funcionalidades necessárias para instalar o Servidor Web. Na página "Add Roles and Features Wizard", marque "Include management tools (ifapplicable)" e clique em "Add Features".<br>
![pass2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20114702.png)<br>
5. Na aba "Role Services", selecione os serviços mostrados abaixo e clique em "Next".<br>
![serviços](https://github.com/joanacristinacs/Windows-Server-/blob/main/adds.png)<br>
6. Na aba "Confirmation", clique em "Install" para iniciar a instalação.
7. Após a instalação, verifique se todas as instalações foram concluídas com sucesso e, em seguida, clique em "Close".<br>
![conclusao2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20115623.png)<br>
8. De volta ao Dashboard do Server Manager, você verá que o item "IIS" foi adicionado ao menu lateral esquerdo.
9. Para verificar se o Servidor Web está funcionando corretamente, abra o navegador e acesse o localhost (http://127.0.0.1/). Isso exibirá o site padrão do IIS.<br>
![naveg](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20144758.png)

## 3.3 Adicionando um novo site
- No Dashboard do Gerenciador do Servidor, clique no menu superior "Tools" e, em seguida, clique em "Internet Information Service (IIS) Manager". Isso abrirá a página de Gerenciamento do Serviço IIS (Internet Information Service (IIS) Manager).<br>
![ISS](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20150427.png)<br>
![add website](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20145802.png)
- Na pasta que foi criada adicione o arquivo index.html do seu site

## 3.4 Configurando Restrições de IP e Domínio no IIS
O IIS inclui recursos de segurança como Restrições de Endereço IP e de Domínio, que permitem aos administradores controlar o acesso a sites e aplicativos web hospedados. Essas configurações possibilitam permitir ou bloquear solicitações de acesso com base em endereços IP específicos, intervalos de IPs ou nomes de domínio.
1. Clique em "IP Address and Domain Restrictions". <br>
![PASS1 DOM](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20150427.png) <br>
3. Na página "IP Address and Domain Restrictions", clique em "Add Allow Entry...". Insira a faixa de IP que você configurou anteriormente na rede local (por exemplo, 192.168.0.0). Isso garante que os computadores dessa faixa de rede podem acessar o Servidor Web. 
Na mesma pagina clique em "Add Deny Entry...". Insira a faixa de IP que você deseja bloquear o acesso ao Servidor Web (por exemplo, 0.0.0.0). Isso garante que outros computadores não podem acessar o Servidor Web. <br>
![DOM PASS 2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20151630.png)

## 3.5 Configurando FTP

Quando instalamos o servidor web anteriormente, também configuramos o servidor FTP. Agora, vamos proceder com a configuração desse serviço.

1. Na página de Gerenciamento do Serviço IIS (Internet Information Service (IIS) Manager). Clique em "Sites" no menu lateral esquerdo. Em seguida, clique em "Add FTP Site...". Isso abrirá o assistente para adicionar um novo site FTP. <br>
![SITES](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20151818.png) <br>
2. No menu "Site Information", adicione o nome e o diretório do novo site FTP e prossiga clicando em "Next".<br>
![nome](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20152138.png)<br>
3. No menu "Binding and SSL Settings", marque a opção "Start FTP site automatically". No menu Binding, selecione a opção "All unassigned" como endereço IP e no menu SSL, marque a opção "No SSL" se você não possui um certificado SSL. Em seguida, clique em "Next".<br>
![no ssl](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20152153.png)<br>
4. No menu "Authentication and Authorization Information", marque as opções "Anounymous" e "Basic" no menu Authentication. No menu Authorization, permita que todos os usuários tenham acesso selecionado a opção "All users" e marque as opções de permissões "Read" e "Write" para permitir leitura e gravação. Em seguida, clique em "Finish". <br>
![permis](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20152237.png) <br>
Pronto! Os serviços de IIS e FTP estão configurados corretamente.

# 4. Compartilhamento de arquivos

A funcionalidade de compartilhamento de arquivos do Windows Server 2016 é crucial para empresas e organizações gerenciarem e compartilharem dados de maneira eficiente e segura. Este serviço utiliza o protocolo SMB (Server Message Block) para permitir que usuários em uma rede acessem arquivos e pastas armazenados no servidor. Com o Windows Server 2016, os administradores podem configurar permissões detalhadas, controlar o acesso e garantir a segurança dos dados compartilhados.

Vamos agora apresentar como instalar e configurar este serviço.

## 4.1 Instalação
1. Abra o Dashboard do Server Manager e clique em "Manage", em seguida, selecione "Add roles and features". Isso iniciará o assistente para adicionar funções e recursos.<br>
![abrir](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20153117.png) <br>
2. Na aba "Installation Type", escolha "Role-based or feature-based installation" e clique em "Next". <br>
![escolher](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20153156.png) <br>
3. Na aba "Server Selection", escolha "Select a server from the server pool", selecione o servidor desejado e clique em "Next". <br>
![pool](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20153243.png) <br>
4. Na aba "Server Roles", marque as opções abaixo (adicione as features necessárias) e, em seguida, clique em "Next". <br>
![add](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20153802.png) <br>
5. Na aba "Confirmation", clique em "Install" para iniciar a instalação. <br> 
![conf](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20154120.png) <br>
6. Após a instalação, confirme se todas as instalações foram bem-sucedidas e, em seguida, clique em "Close".
7. De volta ao Dashboard do Gerenciador do Servidor (Server Manager), você verá que foi adicionado o item "File Server Resource Manager" no menu superior "Tools". Também foi adicionado os itens "Shares", "iSCSI" e "Work Folders" no menu "File and Storage Services" do Gerenciador do Servidor.

## 4.2 Configurando a restrição de arquivos executáveis
1. No Dashboard do Gerenciador do Servidor, clique no menu superior "Tools" e, em seguida, clique em "Internet Information Service (IIS) Manager". Isso abrirá a página de Gerenciador do Servidor de Arquivos (File Server Resource Manager). Clique em "File Screen Templates", localizado em "File Screening Management", no menu lateral esquerdo. <br>
![pass1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20154706.png) <br>
2. Selecione a opção "Active screening" em Screening type e, em "File groups", escolha "Executable Files". Depois, clique em "Edit...". Isso abrirá um assistente para configurar as propriedades do grupo de arquivos executáveis. No campo "Files to include", insira o nome ou a extensão dos arquivos que o servidor deve bloquear e clique em "Add" (por exemplo: *.sh e *.macho). Após adicionar todos os arquivos ou extensões que você deseja bloquear, clique em "OK". <br>
![pass3](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20155516.png) <br>
3. Clique em "OK" para confirmar as alterações. Isso abrirá um tela para você selecionar como quer aplicar as mudanças feitas no template, marque a opção "Apply template to all derived file screens" para aplicar as mudanças em todos os arquivos derivados.
![pass4](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20155713.png)

## 4.3 Configurando pasta compartilhada
1. No diretório C:, crie uma pasta chamada share para o compartilhamento e no Dashboard do Gerenciador do Servidor, clique no item "File and Storage Services" do menu lateral esquerdo e, em seguida, clique em "Shares", Clique em "to create a file share, start the New Share Wizard". Isso abrirá um assistente de compartilhamento.
2. Na aba "Select Profile", selecione a opção "SMB Share - Advanced" e clique em "Next". <br>
![share](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20160825.png) <br>
3. Na aba "Share Location", marque a opção "Type a custom path" e clique em "Browse..." para escolher a pasta que será compartilhada, selecione a pasta “share” que criamos para compartilhar e clique em "Next". <br>
![folder](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20161514.png) <br>
4. Na aba “Share name” digite um nome e uma descrição para sua pasta compartilhada e clique em “Next”.
5. Na aba “Other settings” marque os itens “Allow caching of share” e “Encrypt data access" e clique em “Next”. <br>
![opc](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20161606.png) <br>
6. Na aba “Permissions” clique em “Customize permissions….” Uma nova janela será aberta para podermos configurar regras de acesso a essa pasta compartilhada. Vou dá acesso apenas para os usuários Administradores. <br>
![perm](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20161636.png) <br>
7. Clique em “Disable inheritance” e selecione “Remove all inherited permissions from this object”. Com isso, retiramos as regras aplicadas por padrão. <br>
![remove](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20161801.png) <br>
8. Vamos adicionar primeiro o acesso para os Administradores clicando em “Add”. Clique no link superior “Select a principal” e adicione o grupo “Administrators”, depois clique em “OK”.
9. Na seção de permissões marque todas as opções disponíveis para os administradores. <br>
![adm](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20162014.png) <br>
10. Na aba “Confirmation” clique em Create, por fim na janela View results clique em Close, a pasta criada. <br>
![confirm](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20162225.png) <br>
Ao acessar o IP do servidor pelo Windows Explorer nos computadores dos Administradores, será possível visualizar a pasta compartilhada. <br>
![](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20162257.png)  <br>

# 5. Servidor de impressão
O serviço de impressão do Windows Server 2016 é fundamental para a administração centralizada de impressoras em um ambiente de rede. Ele proporciona uma solução robusta para gerenciar impressoras e filas de impressão de maneira eficiente.

Vamos agora aprender como instalar e configurar este serviço.

## 5.1 Instalação
1. Abra o Dashboard do Server Manager e clique em "Manage", em seguida, selecione "Add roles and features". Isso iniciará o assistente para adicionar funções e recursos. <br> 
![1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20162500.png) <br>
2.  Na aba "Installation Type", escolha "Role-based or feature-based installation" e clique em "Next".
![2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20162530.png) <br> 
3.  Na aba "Server Selection", escolha "Select a server from the server pool", selecione o servidor desejado e clique em "Next".
4.  Na aba "Server Roles", marque a opção "Print and Document Services" e adicione as features necessárias. Em seguida, clique em "Next". <br>
![4](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20163152.png) <br>
5. Na aba "Role Services", marque a opção "Print Server" e clique em "Next".
6. Na aba "Confirmation", clique em "Install" para iniciar a instalação.
7. Na aba "Results", confirme se todas as instalações foram bem-sucedidas e clique em "Close".
8. De volta ao Dashboard do Server Manager, você verá que foi adicionado o item "Print Management" no menu superior "Tools". Também foi adicionado o item "Print Services" no menu lateral esquerdo. <br>
![tools](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20163731.png) <br>

## 5.2 Adicionando uma impressora
1. No Server Manager, clique em “Tools” e escolha "Print Management”, uma nova janela será exibida. Na barra lateral, expanda “Print Servers” clique com o botão direito em Impressoras e selecione “Add Printer…” <br>
![1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20163855.png) <br>
2. Na janela Printer Installation selecione “Add a TCP/IP or Web Services Printer by IP address or hostname” e clique em “Next”. <br>
![2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164010.png) <br>
3. Na janela Printer Address digite o IP do servidor em “Host name or IP address” e em “Port name”. Clique em “Next”. <br>
![3](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164157.png) <br>
4. Na janela Additional port information required selecione “Standard”. Deixe a opção padrão e clique em “Next”. <br>
![4](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164230.png) <br>
5. Na janela Printer Installation selecione a marca e o modelo. <br>
![5](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164406.png) <br>
6. Na janela Printer Name and Sharing Settings dê um nome para sua impressora em “Printer Name” e um nome para usar como compartilhamento em “Share Name”. <br>
7. Confirme as informações da impressora que você deseja instalar e clique em "Next". <br>
![6](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164443.png) <br>
Ao acessar o IP do servidor pelo Windows Explorer nos computadores dos usuários, será possível visualizar as impressoras instaladas.

# 6. DHCP
O Dynamic Host Configuration Protocol (DHCP) é um protocolo de rede que permite aos administradores automatizar a atribuição de endereços IP e outras configurações de rede a dispositivos em uma rede. No Windows Server 2016, o serviço DHCP é uma ferramenta essencial que simplifica a administração de redes de médio a grande porte, garantindo que os dispositivos possam se comunicar eficientemente.

Nesta etapa será apresentado sua instalação e configuração.

## 6.1 Instalação
1 - Siga os passos do vídeo para instalação, os passos são bem semelhantes às instalações de serviços que fizemos anteriormente.
2 - Na página "Results", confirme se todas as instalações foram bem-sucedidas e clique em "Complete DHCP configuration". Isso abrirá um assistente de configuração pós-instalação do DHCP e na página "Description", clique em "Commit".

## 6.2 - Criando um novo escopo DHCP
1. No Server Manager, acesse o menu “Tools” e escolha a opção DHCP. Isso abrirá uma nova janela. Expanda o nome do servidor DHCP, clique com o botão direito do mouse em IPv4 e selecione a opção “New Scope…” <br>
![part1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20164905.png)<br>
![part2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184158.png)
2. Na página "Scope Name", digite o nome e uma descrição do escopo. Em seguida, clique em "Next". <br>
![3](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184318.png) <br>
3. Na janela IP Address Range especifique o intervalo de endereços IP para seus clientes DHCP. <br>
![4](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184424.png) <br>
4. Na página "Add Exclusions and Delay", clique em "Next" (Se você quer excluir um intervalo de endereços IP da distribuição, digite o início e o fim desse intervalo).

5. Na página "Lease Duration", digite o período de tempo em que cada dispositivo vai ficar com aquele endereço no servidor. Em seguida, clique em "Next". <br>
![5](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184524.png) <br>
6. Na página "Configure DHCP Options", marque a opção "Yes, I want to configure these options now" e clique em "Next". <br>
![6](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184546.png) <br>
7. Na página "Router (Default Gateway)", digite o endereço IP do gateway padrão da rede e clique em "Add" . <br>
![7](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20184647.png) <br>
8. Na janela WINS Servers insira os nomes e endereços IP de todos os servidores WINS usados em sua implantação. Se os servidores WINS não estiverem presentes na sua implantação, clique em “Next” para pular esta etapa. 

9. Use a janela Activate Scope para ativar o escopo DHCP. Selecione “Yes, I want to activate this scope now” para permitir que seu servidor DHCP comece imediatamente a atribuir endereços IP aos clientes e clique em “Next”.

10. Clique em “Finish” para sair do assistente.
DHCP instalado com sucesso no nosso servidor.

# 7. Active Directory Domain Service (AD DS)
O Active Directory Domain Services é um serviço de diretório desenvolvido pela Microsoft, integrado aos sistemas operacionais Windows Server. Ele oferece um conjunto de recursos essenciais para o gerenciamento centralizado de redes, incluindo autenticação de usuários, administração de políticas de segurança, compartilhamento de recursos e gerenciamento de objetos de rede.

## 7.1 Instalação
1. Siga os passos do vídeo para instalação, os passos são bem semelhantes às instalações de serviços que fizemos anteriormente. <br>
![1](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20185200.png) <br>
2. Na aba "Deployment Configuration", marque a opção "Add a new florest" e digite o nome raiz do domínio. Em seguida, clique em "Next". <br>
![2](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20185526.png) <br>
3. Na aba "Domain Controller Options", configure uma senha para caso precise usar o modo de restauração do AD. Em seguida, clique em "Next". <br>
![3](https://github.com/joanacristinacs/Windows-Server-/blob/main/Captura%20de%20tela%202024-06-16%20190027.png) <br>
4. Na aba "DNS Options", clique em "Next".
5. Na aba "Additional Options", clique em "Next".
6. Na aba "Paths", clique em "Next".
7. Na aba "Review Options", confirme suas configurações e clique em "Next".
8. Na aba "Prerequisites Check", clique em "Install".
9. Após concluir a instalação, o Windows Server exibirá uma tela informando que o computador será reiniciado e quando o computador terminar de reiniciar, você notará uma diferença na tela de login.
10. De volta ao Dashboard do Gerenciador do Servidor (Server Manager), você verá que foi adicionado mais itens no menu superior "Tools". Também foi adicionado os itens "AD DS" e "DNS" no menu lateral esquerdo.

## 7.2 Inserindo Unidades Organizacionais
1. No Dashboard do Server Manager, clique no menu superior "Tools" e, em seguida, clique em "Active Directory Users and Computers". Isso abrirá a página "Active Directory Users and Computers".
2. Clique com o botão direito no nome do domínio, localizado no menu lateral esquerdo, e selecione "New" -> "Organizational unit". Isso abrirá uma janela para criar uma nova unidade organizacional.
3. Digite o nome da unidade e clique em "OK".

## 7.3 Criando um novo usuário e adicionando-o a uma unidade organizacional
1. Na página "Active Directory Users and Computers", clique com o botão direito no nome da unidade organizacional que você deseja adicionar um usuário, localizado no menu lateral esquerdo, e selecione "New" > "User". Isso abrirá uma janela para adicionar um novo usuário.
2. Digite o nome, o sobrenome e o login do usuário. Em seguida, clique em "Next".
3. Digite uma senha para o usuário e marque a opção "User must change password at next logon" para o usuário mudar a senha quando ele fizer seu primeiro acesso. Em seguida, clique em "Next".

Dessa forma, configuramos o Active Directory Domain Services, criamos unidades organizacionais e adicionamos usuários a elas.