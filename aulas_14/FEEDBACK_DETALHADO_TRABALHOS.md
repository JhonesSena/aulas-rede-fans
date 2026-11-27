# 📊 FEEDBACK TÉCNICO E NOTAS DOS TRABALHOS — PLANTA REAL FANS
*(Auditoria de Engenharia focada na Análise Real das Imagens e Topologias)*

**Atividade:** Modelagem da Infraestrutura da Faculdade FANS no Cisco Packet Tracer  
**Turma:** Redes de Computadores (Turma 02)  
**Professor:** Jhones Sena  
**Premissa Homologada:** Autorizado o uso de 1 PC representativo para a bancada do LAB 1 (`1 PC = 21 PCs`). A avaliação analisa estritamente a arquitetura de comutação, roteamento e serviços demonstrados nas imagens.

---

### 1. Pedro
- **Arquivo:** `Pedro.png`
- **Nota:** **9,0 / 10**
- **Pontos Fortes na Imagem:**
  - Projeto extremamente limpo, simétrico e bem organizado.
  - Criou o `SW-DISTRIBUICAO` central no topo e switches dedicados para cada setor (`SW-COORD-DIR`, `SW-SEC-FIN`, `SW-LAB01`, `SW-CAM-SEG`).
  - Preocupou-se em incluir Access Point para os alunos e switch próprio para as câmeras de monitoramento (CFTV).
  - Usou a representação sintética de 1 PC com a legenda `PCLAB1 - 21 PCs`, garantindo excelente clareza visual.
- **Pontos a Melhorar (Correção Técnica da Imagem):**
  - **Falta de Roteador / Gateway Inter-VLAN:** Todos os switches são Layer 2 (Catalyst 2960). Não há nenhum roteador na imagem. Sem um roteador com *Router-on-a-Stick*, setores em VLANs diferentes não conseguem se comunicar nem acessar a internet.
  - **Servidores no Core:** Conectou os servidores diretamente no switch central sem redundância física.

---

### 2. Matheus Pereira, Vinicius e Phellipe Harry
- **Arquivo:** `Matheus Pereira,Vinicius,Phellipe Harry.png`
- **Nota:** **9,0 / 10**
- **Pontos Fortes na Imagem:**
  - **Hierarquia Estruturada com Switch Core:** Criaram o `sw-core` dedicado centralizando os servidores e distribuindo os uplinks para os switches de acesso (`sw-lab-01`, `sw-lab-02`, `sw-lab-03` e `sw-fans`).
  - **Zoneamento Cromático Exemplar:** Caixas coloridas delimitando Servidores (azul), Laboratórios (verde), CPD (amarelo) e Salas/Setores (laranja).
  - **Estações da Direita Conectadas:** Os computadores das salas (`PC6` a `PC10`) convergem de forma organizada em estrela para o switch `sw-fans`.
- **Pontos a Melhorar (Correção Técnica da Imagem):**
  - **Loop Físico de Camada 2 (Triângulo de Switches):** Há uma ligação em anel fechado entre `sw-core`, `sw-lab-03` e `sw-fans`. Sem STP ativamente gerenciado para bloquear um dos enlaces redundantes, esse circuito fecha tempestade de broadcast (*Broadcast Storm*).
  - **Modem da Cantina Desconectado:** O `DSL-Modem-PT modem-cantina` foi inserido no layout ao lado do CPD, mas ficou sem cabo Ethernet conectado.
  - **Ausência de Roteador L3:** Todos os nós são switches Catalyst 2960 (Camada 2). Faltou um Roteador com subinterfaces (Router-on-a-Stick) para interligar as VLANs dos laboratórios e do setor administrativo.

---

### 3. Wdson
- **Arquivo:** `wdson.jpg`
- **Nota:** **8,0 / 10**
- **Pontos Fortes na Imagem:**
  - Grande foco em cobertura sem fio: planejou múltiplos pontos de acesso para cobrir alunos e financeiro.
  - Mapeou setores vitais como reprografia, lanchonete e NAAP.
- **Pontos a Melhorar (Correção Técnica da Imagem):**
  - **A Falácia do "Duplo NAT":** Espalhou roteadores residenciais inteiros (PT8200 via porta WAN) onde deveriam ser simples Access Points corporativos em bridge. Isso isola os alunos e bloqueia o acesso a impressoras e servidores locais.
  - **Switches Centrais em Cascata Simples:** Interligou dois switches de distribuição em série sem link redundante (ponto único de falha).
  - **Impressoras Desconectadas:** Três impressoras ficaram soltas no diagrama sem cabo Ethernet ligado.

---

### 4. André
- **Arquivo:** `andre_horizontal.png`
- **Nota:** **7,5 / 10** (Trabalho Básico / Esboço Simples)
- **Pontos Observados na Imagem:**
  - Tentativa de localização espacial: desenhou linhas pretas para tentar delimitar as salas da faculdade.
  - Centralizou os switches setoriais no `Switch5` próximo ao servidor.
- **Pontos Críticos e Correções:**
  - **Topologia Muito Incompleta:** Desenhou apenas 4 ou 5 PCs genéricos espalhados, sem mapear os setores reais da FANS (Secretaria, Coordenação, Labs).
  - **Dispositivos Soltos:** Módulos sem fio (`WirelessEndDevice`) e sensor IoT (`Ceiling Sprinkler IoT0`) jogados na tela sem cabo de rede ou associação.
  - **Cabos em Diagonal:** Cabos cruzando o layout em linha reta sem organização de infraestrutura, canaletas ou esteiramento.
  - **Roteador Genérico:** Usou um roteador doméstico/simplificado (PT8200) sem configuração corporativa de subinterfaces ou VLANs.

---

### 5. Diego e João Victor
- **Arquivo:** `Diego, João Victor.png`
- **Nota:** **9,2 / 10** (Destaque em Complexidade e Dispositivos)
- **Pontos Fortes na Imagem:**
  - O projeto mais completo da sala em número de equipamentos: telefones IP (7960), projetores das salas de aula, cantina, reprografia e servidores dedicados.
  - Excelente dedicação técnica e riqueza de detalhes.
- **Pontos a Melhorar (Correção Técnica da Imagem):**
  - **Link Vermelho no Roteador (Estado Down):** O link entre o Roteador 2911 FANS e o switch central está em **Down (vermelho)**. Faltou digitar no console Cisco IOS: `interface Gi0/0` -> `no shutdown`.
  - **Sobrecarga do Switch Central:** Quase todos os equipamentos e switches convergem em um único switch em estrela maciça (Flat Network), sem switches de distribuição intermediários.

---

### 6. João Augusto 🥇 (Projeto Campeão de Arquitetura)
- **Arquivo:** `joaaugusto.png`
- **Nota:** **9,8 / 10**
- **Pontos Fortes na Imagem:**
  - **Hierarquia Impecável:** Roteador (Borda) -> Switch de Distribuição -> Switches Setoriais -> Endpoints.
  - **Roteamento Totalmente Operacional:** O Roteador 2911 está com **link VERDE (Up/Up)**, demonstrando que aplicou o comando `no shutdown` e ativou a interface com sucesso!
  - **Detalhamento Máximo:** Optou por conectar os 21 computadores individuais na bancada do Lab 1, testando a capacidade de 24 portas do switch Catalyst 2960.
  - Servidores DNS/Web e Arquivos conectados no core.
- **Ponto de Evolução:**
  - Incluir um Access Point corporativo para a rede Wi-Fi dos alunos e o switch de CFTV.
