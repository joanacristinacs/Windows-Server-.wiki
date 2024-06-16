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
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
