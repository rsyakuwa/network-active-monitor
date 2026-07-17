# Monitor de Ativos de Infraestrutura - Varredura e Conectividade Real

Um dashboard em tempo real desenvolvido em C# (.NET) utilizando Windows Forms para monitoramento contínuo de ativos de infraestrutura de rede corporativa. A ferramenta foi desenhada sob os princípios de **Disponibilidade** (Tríade CID) e alinhada ao **Controle 1 do CIS Controls** (Inventário e Controle de Ativos de Hardware).

## 🛡️ Contexto de Governança e Cibersegurança
"Você não pode proteger o que não sabe que existe." Em cenários de auditoria e operações de segurança (SOC), manter a visibilidade do estado de conectividade dos ativos é crucial para mitigar riscos de *Shadow IT* e incidentes de indisponibilidade. Este dashboard automatiza a verificação contínua consumindo uma listagem padronizada de hosts.

## 📈 Histórico de Evolução (Upgrades)

O projeto passou por um ciclo de melhorias contínuas para transformar um protótipo educacional em um utilitário de rede ativo e funcional:

1. **Fase 1: A Concepção (Simulação Estática)**
   - **Como começou:** O sistema nasceu com uma interface gráfica simples (`Form` e `DataGridView`) contendo uma matriz fixa de dados congelada no próprio código (Hardcoded). O loop de interface precisou ser ajustado com `Application.Run` para garantir a persistência da tela. O comportamento simulava a varredura alterando cores textualmente.
  ![Demonstração do Monitor de Ativos](assets/network-active-monitor.jpeg)
   
2. **Fase 2: Desacoplamento e Redes Reais (I/O e ICMP)**
   - **O Upgrade:** Substituição dos dados fixos por um mecanismo de leitura de arquivo externo (`servidores.txt`) em um caminho absoluto unificado (`C:\Temp`), facilitando a integração com relatórios gerados por CMDBs.
   - **Conectividade Ativa:** A simulação foi descartada e substituída por disparos reais de pacotes ICMP através da classe `System.Net.NetworkInformation.Ping`. Foi implementado o tratamento de erros robusto com `try-catch` para capturar falhas de rede/DNS sem derrubar a aplicação.
3. **Fase 3: Monitoramento Contínuo (Automação em Tempo Real)**
   - **O Upgrade:** A varredura, que antes dependia do clique manual a cada verificação, foi automatizada através de um temporizador (`System.Windows.Forms.Timer`) configurado para rodar em ciclos contínuos de 5 segundos.
   - **Controles de Estado:** Adicionados botões de controle de fluxo (*Iniciar* e *Parar Monitoramento*) acoplados a um indicador visual de estado. A lógica interna da tabela foi otimizada com a retenção do índice de seleção ativo do analista (`_tabela.CurrentRow`) para impedir perda de foco visual durante a atualização automática da tela.
  
   ![Demonstração do Monitor de Ativos](assets/network-active-monitor_VFinal.png)

## 🚀 Funcionalidades Atuais
- **Monitoramento Dinâmico:** Ciclo de varredura automatizado via Timer a cada 5s.
- **Conectividade Real (ICMP):** Validação ativa via protocolo de Ping com timeout responsivo.
- **Leitura Centralizada:** Consumo dinâmico de dados no padrão delimitado por vírgula.
- **Tratamento de Exceções:** Proteção robusta contra caminhos inválidos ou IPs mal formatados.
- **Interface Visual Responsiva:** Feedback de cores dinâmicas (Verde para ONLINE, Vermelho para OFFLINE, Amarelo para FALHA DE REDE).

## 🛠️ Tecnologias Utilizadas
- C# / .NET 8.0 (ou superior)
- Windows Forms GUI Architecture

## 🔧 Como Utilizar
1. Garanta que a pasta `C:\Temp` exista no sistema de arquivos.
2. Crie ou utilize o arquivo `servidores.txt` na pasta `C:\Temp` estruturado no formato `Nome,IP` (um por linha):
   ```text
   GoogleDNS,8.8.8.8
   CloudflareDNS,1.1.1.1
