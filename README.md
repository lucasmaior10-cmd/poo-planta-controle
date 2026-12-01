# Sistema de Controle e Supervisão de um Reservatório Térmico

Sistema distribuído de automação, controle e supervisão de um reservatório térmico didático, desenvolvido para a disciplina de **Programação Orientada a Objetos (POO)**. A aplicação é dividida em três processos independentes (Simulador da Planta em Python, Controlador em C++17 e Supervisório em Python/Streamlit) que se comunicam exclusivamente via *snapshots* JSON com escrita atômica.

---

## 1. Identificação e Descrição do Projeto

- **Nome do projeto:** Sistema de Controle e Supervisão de um Reservatório Térmico (`poo-planta-controle`)
- **Objetivo principal:** Monitorar e controlar automaticamente o **nível (%)** e a **temperatura (°C)** de um reservatório térmico por meio de dois atuadores (**bomba** e **aquecedor**), aplicando princípios de Programação Orientada a Objetos (encapsulamento, herança, polimorfismo, composição e SOLID) e padrões de projeto GoF (**Strategy**, **Command**, **Repository** e **Observer**).
- **Problema que busca resolver:** Garantir operação automática, segura e rastreável de um processo térmico com variáveis contínuas, evitando acionamentos desnecessários (*chattering*), assegurando intertravamentos em condições críticas, tolerando falhas de comunicação/arquivos e desacoplando completamente a interface gráfica da lógica de controle e da persistência histórica.
- **Contexto geral de funcionamento:**
  1. A **Planta** simula a dinâmica física do tanque e publica `dados/planta.json`.
  2. O **Controlador (C++)** lê e valida `planta.json`, verifica segurança/intertravamentos, executa a estratégia de controle ativa, grava `dados/comando_planta.json` e publica `dados/telemetria.json`.
  3. O **Supervisório (Python/Streamlit)** lê `telemetria.json`, persiste o histórico deduplicado em `dados/historico.db` (SQLite), notifica transições de alarmes (tela e e-mail) e permite que o operador envie novas configurações via `dados/solicitacao_operador.json`.
- **Integrantes e divisão de trabalho:**
  - **Hugo Machado** e **Lucas T. Reis**
  - A dupla trabalhou de forma colaborativa, revezando a implementação das entregas entre C++, Python e documentação, com revisão mútua constante do código de cada etapa. As principais decisões arquiteturais — como a adoção e modelagem dos padrões **Strategy**, **Command**, **Repository** e **Observer**, definição das faixas e regras de segurança — foram discutidas e alinhadas em conjunto via chamadas no Google Meet.

---

## 2. Tecnologias Utilizadas

| Tecnologia / Ferramenta | Versão / Padrão | Finalidade no Projeto |
|---|---|---|
| **C++ (`g++`)** | C++17 (`-std=c++17 -Wall -Wextra -Werror -pedantic`) | Implementação do **Controlador** de processo, regras de segurança, estratégias de controle, comandos e testes unitários C++. |
| **GNU Make** | Padrão Linux/WSL | Automação de compilação (`make build`), execução dos processos (`make planta`, `make controlador`, `make supervisor`), testes (`make test`) e cobertura (`make cobertura`). |
| **Python** | 3.12+ (testado em 3.12 na CI e 3.14 no WSL) | Simulador da planta (biblioteca padrão), interface supervisória, persistência SQLite, notificações, scripts auxiliares e runner de testes. |
| **nlohmann/json** | Header-only (vendored em `controlador/third_party/nlohmann/json.hpp`) | Parsing, validação de tipos e serialização JSON no controlador C++ (sem necessidade de instalação externa). |
| **Streamlit** | `>=1.41,<2` | Interface gráfica web (IHM) do Supervisório e testes automatizados de tela via `AppTest`. |
| **SQLite (`sqlite3`)** | Biblioteca padrão do Python | Banco relacional local (`dados/historico.db`) para persistência histórica deduplicada por `(sessao, ciclo)`. |
| **Pandas** | Dependência transitiva do Streamlit (uso opcional com fallback) | Formatação de `DataFrame` para tabelas e gráficos temporais no Supervisório. |
| **coverage** | `>=7.10,<8` | Medição de cobertura de linhas e ramificações do código Python (`make cobertura`). |
| **gcovr** / **gcov** | `gcovr >=8,<9` + `gcov` do GCC | Medição de cobertura de linhas, funções e ramificações do código C++ (`make cobertura`). |

---

## 3. Arquitetura do Projeto

O sistema adota **separação estrita em três processos isolados** sem memória compartilhada, seguindo o princípio de **escritor único por arquivo** em `dados/`:

```text
+-----------------------+              planta.json             +-------------------------+
|   Simulador (Python)  | ───────────────────────────────────► |    Controlador (C++)    |
|  planta/simulador.py  | ◄─────────────────────────────────── |   controlador/main.cpp  |
+-----------------------+          comando_planta.json         +-------------------------+
                                                                            │
                                   solicitacao_operador.json                │ telemetria.json
                                 ┌────────────────────────────┐             ▼
                                 │                            │  +-------------------------+
                                 └───────────────────────────►│  |   Supervisório (Python) |
                                                                 |    supervisor/app.py    |
                                                                 |  SQLite · Observer · UI |
                                                                 +-------------------------+
```

### Principais Módulos, Classes e Responsabilidades

#### Subsistema Planta (`planta/simulador.py` — fornecido)
- **`Planta`:** Simula nível (`[0, 100]%`) e temperatura (`[0, 100]°C`) com ruído estocástico e resposta aos atuadores:
  - Nível: $\Delta \text{nível} = 3.0 \cdot (\text{bomba}/100) - 1.0 + \text{ruído}[-0.2, 0.2]$. Equilíbrio com bomba $\approx 33.33\%$.
  - Temperatura: $\Delta T = 1.5 \cdot (\text{aquecedor}/100) - 0.04 \cdot (T - 20) + \text{ruído}[-0.1, 0.1]$. Teto térmico com aquecedor em $100\%$: $20 + 1.5/0.04 = 57.5^\circ\text{C}$.
  - *Timeout* de segurança: após **5 ciclos** sem novo `id` válido, zera ambos os atuadores (`motivo_seguro: "comando_expirado"`).

#### Subsistema Controlador (`controlador/` — C++17)
- **Domínio (`controlador/dominio/`):**
  - `Medicao`: encapsula e valida valores finitos em `[0, 100]`.
  - `Atuacao`: encapsula percentuais de `bomba` e `aquecedor` em `[0, 100]`.
  - `Alarme`: representa um alarme ativo (`codigo`, `mensagem`, `severidade`).
  - `Aquisicao`: faz parse e validação estrita de `planta.json` (versão `1`, sessão não vazia, ciclo positivo, tags `LT-01`/`TT-01`, unidades `%`/`C`, status `operando`).
  - `Telemetria`: agrega `Aquisicao` + lista de `Alarme` para serializar `telemetria.json`.
- **Padrão Strategy (`controlador/estrategias/`):**
  - `IEstrategiaControle`: interface abstrata com `nome()`, `calcular()` e `resetar()`.
  - `EstrategiaFaixaHisterese` (`"histerese"`): atuação binária (0% ou 100%) com **banda morta** (preserva o estado anterior dentro da faixa operacional).
  - `EstrategiaProporcionalModulada` (`"modulada"`): atuação contínua proporcional ao erro em relação ao centro da faixa operacional, com equilíbrio da bomba em `33.3%`.
- **Padrão Command (`controlador/comandos/`):**
  - `IComando`: interface abstrata com `id()`, `sessao()`, `valorBomba()`, `valorAquecedor()`, `foiConfirmado(ultimoComando)` e `gerarJson()`.
  - `ComandoAtuacao`: comando operacional normal gerado pela estratégia ativa com `id` incremental positivo.
  - `ComandoSeguranca`: comando prioritário emitido pelo `GerenciadorSeguranca` em situações críticas.
- **Serviços (`controlador/servicos/`):**
  - `GerenciadorSeguranca`: avalia os 4 alarmes críticos com histerese de rearme e aplica intertravamentos físicos.
  - `ValidadorSolicitacao`: lê e valida `dados/solicitacao_operador.json`; preserva a configuração anterior em caso de ausência, erro de sintaxe ou violação de faixa.
  - `PublicadorJson`: gravação atômica em disco via arquivo temporário (`.tmp`) + `std::filesystem::rename`.
  - `ControladorProcesso`: orquestra leitura, detecção de nova sessão, idempotência de ciclo repetido, aplicação de solicitação do operador, hierarquia de decisão (**Intertravamento > Segurança/Fallback > Estratégia**) e publicação atômica.

#### Subsistema Supervisório (`supervisor/` — Python)
- **Padrão Repository (`supervisor/repositorio_historico.py`):**
  - `RegistroHistorico` e `RepositorioHistorico`: isolam todo acesso SQLite (`dados/historico.db`). Tabela `historico` com `PRIMARY KEY (sessao, ciclo)` e `INSERT OR IGNORE`, garantindo idempotência nas consultas e exportação CSV.
- **Padrão Observer (`supervisor/observador_base.py`, `monitor_alarmes.py`, `notificador_tela.py`, `notificador_email.py`):**
  - `MonitorAlarmes` (*Subject*): detecta transições por borda (ativação e normalização), evitando envio repetitivo (*anti-spam*).
  - `IAlarmeObserver`: interface abstrata com `notificar_ativacao(evento)` e `notificar_normalizacao(evento)`.
  - `NotificadorTela`: buffer circular em memória para exibição na IHM.
  - `NotificadorEmail`: suporta modo **Mock** (grava em `dados/notificacoes_email.log`) e modo **Real** via SMTP (TLS porta 587 ou SSL porta 465).
- **Interface e Autenticação (`supervisor/app.py`, `autenticacao.py`):**
  - Coletor em *background* (`_iniciar_coletor_background` a cada `0,4s` via `@st.cache_resource`) para evitar perda de ciclos intermediários no banco SQLite.
  - Painel **Operação ao Vivo** (Monitoramento + Histórico de Ciclos) via `st.fragment` com intervalo configurável (`1s` a `120s`, padrão `5s`), **Configuração** (faixas e estratégia) e **Administração** (protegido por senha `adm123`).

### Justificativa dos Padrões de Projeto e Alternativas Mais Simples

| Padrão | Problema Resolvido | Classes Participantes | Alternativa Mais Simples (e por que não foi usada) |
|---|---|---|---|
| **Strategy** | Trocar o algoritmo de controle em tempo de execução sem alterar o loop do controlador. | `IEstrategiaControle`, `EstrategiaFaixaHisterese`, `EstrategiaProporcionalModulada`, `ControladorProcesso` | Um `if/else` dentro de `ControladorProcesso::executarCiclo()`. Não foi usada pois violaria o Princípio Aberto/Fechado (OCP) e dificultaria testar políticas isoladamente. |
| **Command** | Encapsular ordens de atuação com identidade (`id` + `sessao`), separando decisão de transporte e reconciliando confirmação (`ultimo_comando`). | `IComando`, `ComandoAtuacao`, `ComandoSeguranca` | Passar um `struct` simples `{bomba, aquecedor}` direto para serialização JSON. Não foi usada pois mistura geração de ID, regra de confirmação e formato de contrato em funções soltas. |
| **Repository** | Desacoplar SQLite, deduplicação (`PRIMARY KEY (sessao, ciclo)`) e geração de CSV da interface Streamlit. | `RepositorioHistorico`, `RegistroHistorico` | Executar `sqlite3.connect()` diretamente dentro de `supervisor/app.py`. Não foi usada pois acoplaria SQL à UI e impediria testar persistência sem rodar Streamlit. |
| **Observer** | Notificar múltiplos canais (tela e e-mail) apenas nas transições de alarme (borda de subida/descida), evitando spam a cada ciclo. | `MonitorAlarmes`, `IAlarmeObserver`, `NotificadorTela`, `NotificadorEmail`, `EventoAlarme` | Chamar funções de tela e `smtplib` diretamente no loop de leitura da telemetria. Não foi usada pois dificultaria adicionar novos canais e misturaria controle de estado de borda com lógica de apresentação. |

---

## 4. Estrutura de Diretórios

```text
poo-planta-controle/
├── Makefile                          # Compilação C++, execução, testes e cobertura
├── ETAPA_ATUAL                       # Etapa corrente do projeto (03)
├── requirements.txt                  # Dependência de execução do supervisório (streamlit)
├── requirements-dev.txt              # Dependências completas (execução + coverage + gcovr)
├── AI_LOG.md                         # Registro cronológico do uso de IA pela equipe
├── README.md                         # Documentação técnica do projeto
├── .coveragerc                       # Configuração de cobertura Python
├── .github/workflows/testes.yml      # Pipeline de CI (GitHub Actions)
│
├── planta/                           # Simulador físico fornecido (Python padrão)
│   └── simulador.py
│
├── controlador/                      # Aplicação Controlador (C++17)
│   ├── main.cpp                      # CLI (--dados, --uma-vez, --intervalo, --ajuda)
│   ├── dominio/                      # Entidades e objetos de valor (Medicao, Atuacao, Alarme, Aquisicao, Telemetria)
│   ├── estrategias/                  # Padrão Strategy (IEstrategiaControle, Histerese, Modulada)
│   ├── comandos/                     # Padrão Command (IComando, ComandoAtuacao, ComandoSeguranca)
│   ├── servicos/                     # GerenciadorSeguranca, ValidadorSolicitacao, PublicadorJson, ControladorProcesso
│   └── third_party/nlohmann/json.hpp # Biblioteca JSON C++ embutida
│
├── supervisor/                       # Aplicação Supervisório (Python / Streamlit)
│   ├── app.py                        # IHM Streamlit + coletor em background + validação
│   ├── autenticacao.py               # Verificação de senha administrativa (adm123)
│   ├── repositorio_historico.py      # Padrão Repository (SQLite + CSV)
│   ├── observador_base.py            # Interface IAlarmeObserver + EventoAlarme
│   ├── monitor_alarmes.py            # Subject do Observer (detecção por borda)
│   ├── notificador_tela.py           # Observador concreto para UI
│   └── notificador_email.py          # Observador concreto de e-mail (SMTP TLS/SSL + Mock)
│
├── tools/                            # Utilitários CLI e automação
│   ├── testar.py                     # Runner unificado do make test
│   ├── cobertura.py                  # Runner do make cobertura
│   ├── inspecionar.py                # Leitor CLI de planta.json / telemetria.json
│   ├── enviar_comando.py             # Envio manual de comando à planta
│   └── enviar_solicitacao.py         # Envio CLI de solicitação do operador
│
├── tests/                            # Suíte de testes automatizados
│   ├── test_planta.py                # Testes de contrato da planta (fornecidos)
│   ├── test_controlador.py           # Testes de integração do controlador (fornecidos)
│   ├── test_supervisor.py            # Testes da IHM via AppTest (fornecidos)
│   ├── autorais_supervisorio.py      # Testes autorais Python (Repository, Observer, Auth, Validação)
│   └── cpp/                          # Testes autorais C++
│       ├── autorais_medicao.cpp
│       ├── autorais_aquisicao.cpp
│       ├── autorais_estrategias.cpp
│       ├── autorais_comandos.cpp
│       └── autorais_seguranca.cpp
│
└── docs/                             # Documentação de arquitetura, contratos e diagramas
    ├── ARQUITETURA.md
    ├── CONTRATO.md
    ├── UML.md
    ├── diagrama_classes.svg
    ├── escopo.md
    ├── requisitos.md
    ├── TESTES.md
    ├── STATUS.md
    └── GUIA_ENTREVISTA.md
```

---

## 5. Funcionalidades Implementadas

Todas as funcionalidades previstas nas Etapas 00 a 04 encontram-se **concluídas** e integradas:

- **Aquisição e validação estrita (`Aquisicao`):** rejeita arquivos ausentes, JSON malformado, `versao != 1`, `ciclo <= 0`, tags/unidades incompatíveis, valores não finitos ou fora de `[0, 100]`, retornando código diferente de zero sem corromper `telemetria.json`.
- **Controle automático com duas estratégias intercambiáveis (`Strategy`):**
  - *Histerese (`"histerese"`):* liga em `100%` abaixo do mínimo, desliga em `0%` acima do máximo e mantém o estado na banda morta. Faixas padrão: Nível `[40, 70]%`, Temperatura `[30, 50]°C`.
  - *Modulada (`"modulada"`):* calcula potência contínua proporcional ao erro em relação ao centro da faixa.
- **Rastreamento de comandos (`Command`):** emissão de `id` incremental positivo, detecção de mudança de sessão, idempotência para ciclo repetido e verificação via `ultimo_comando`.
- **Segurança e alarmes com histerese de rearme (`GerenciadorSeguranca`):**
  - `NIVEL_MUITO_BAIXO`: ativa em $\le 15\%$, rearma em $\ge 20\%$ (intertravamento: `bomba = 100%`, `aquecedor = 0%`).
  - `NIVEL_MUITO_ALTO`: ativa em $\ge 85\%$, rearma em $\le 80\%$ (intertravamento: `bomba = 0%`).
  - `TEMP_MUITO_BAIXA`: ativa em $\le 15^\circ\text{C}$, rearma em $\ge 18^\circ\text{C}$ (somente alarme).
  - `TEMP_MUITO_ALTA`: ativa em $\ge 75^\circ\text{C}$, rearma em $\le 70^\circ\text{C}$ (intertravamento: `aquecedor = 0%`).
- **Configuração via operador (`solicitacao_operador.json`):** validação na UI (`_validar_configuracao` impede alarmes dentro ou nas bordas da faixa operacional) e revalidação no controlador C++ (`ValidadorSolicitacao`, preservando a última configuração válida em caso de erro).
- **Supervisório Streamlit:**
  - Métricas em tempo real (nível, temperatura, bomba, aquecedor, idade da medição com limite de obsolescência `OBSOLESCENCIA_SEGUNDOS = 10.0`s), tabela de sensores, gráficos com linhas de referência e aba de histórico de ciclos com download CSV.
  - Coletor em segundo plano (`0,4s`) + atualização visual configurável (`1s` a `120s`, padrão `5s`).
  - Painel administrativo protegido pela senha `adm123` para configurar limites/habilitação de alarmes, configurar notificações por e-mail (Mock em `dados/notificacoes_email.log` ou SMTP TLS/SSL) e testar disparo/normalização simulada de alarmes em memória.

*Não há funcionalidades parciais ou pendentes de entrega na arquitetura base.*

---

## 6. Requisitos do Sistema (Correspondência com `docs/requisitos.md`)

### Requisitos Funcionais (implementados e verificados)
- **RF-01:** Executar planta, controlador C++ e supervisório em processos separados comunicando-se via JSON em `dados/`.
- **RF-02:** Adquirir duas grandezas (`LT-01` nível em `%`, `TT-01` temperatura em `C`) e comandar dois atuadores (`bomba`, `aquecedor`).
- **RF-03:** Disponibilizar interface de política (`IEstrategiaControle`) com duas estratégias distintas (`EstrategiaFaixaHisterese` e `EstrategiaProporcionalModulada`).
- **RF-04:** Validar entrada da planta e tratar falhas (arquivo ausente, JSON inválido, unidade/tipo errado, ciclo repetido, reinício de sessão).
- **RF-05:** Implementar alarmes críticos com fronteira/rearme explícitos, intertravamentos e diagnóstico de aquisição obsoleta (`> 10s`).
- **RF-06:** Exibir em Streamlit medições, unidades, atuação observada, confirmação de comando, alarmes, idade, gráficos e histórico SQLite deduplicado com exportação CSV.
- **RF-07:** Permitir configuração de faixas, estratégia e alarmes pelo operador via `solicitacao_operador.json` validado pelo controlador.

### Requisitos Não Funcionais (implementados e verificados)
- **RNF-01:** Compilação C++17 estrita sem warnings (`-Wall -Wextra -Werror -pedantic`).
- **RNF-02:** Escrita atômica (`tmp` + `rename`/`os.replace`) em todos os arquivos JSON compartilhados.
- **RNF-03:** Desacoplamento e aplicação dos padrões GoF **Strategy**, **Command**, **Repository** e **Observer**.
- **RNF-04:** Suíte automatizada de testes autorais C++ e Python integrada a `make test` e relatórios de cobertura via `make cobertura`.

---

## 7. Dependências e Requisitos de Instalação

### Softwares necessários no sistema operacional
- **Linux ou Windows com WSL (Ubuntu)**
- **Compilador C++17:** `g++` (GCC)
- **GNU Make:** `make`
- **Git:** `git`
- **Python 3.12+** (com `venv`/`pip`, ou `uv` como alternativa)

### Bibliotecas e arquivos de dependências no repositório

| Arquivo | Escopo | Conteúdo | Observação |
|---|---|---|---|
| `controlador/third_party/nlohmann/json.hpp` | **Execução (C++)** | Biblioteca JSON for Modern C++ | Já incluída no repositório; não requer instalação externa. |
| [`requirements.txt`](requirements.txt) | **Execução (Supervisório)** | `streamlit>=1.41,<2` | Instala o Streamlit (e traz `pandas`, `numpy`, `pyarrow` como dependências transitivas). A planta (`planta/simulador.py`) usa apenas biblioteca padrão Python. |
| [`requirements-dev.txt`](requirements-dev.txt) | **Desenvolvimento, Testes e Cobertura** | `-r requirements.txt`, `coverage>=7.10,<8`, `gcovr>=8,<9` | Necessário para rodar `make test ETAPA=03` (`AppTest` do Streamlit) e `make cobertura` (`coverage` + `gcovr`). |

> **Nota sobre o `Makefile` e `.venv`:** O [`Makefile`](Makefile) detecta automaticamente `.venv/bin/python` quando o ambiente virtual existe (`PYTHON ?= $(if $(wildcard .venv/bin/python),.venv/bin/python,python3)`). Assim, após criar `.venv`, comandos como `make test`, `make cobertura` e `make supervisor` funcionam diretamente sem flags adicionais.

### Variáveis de ambiente e arquivos de configuração
- **`POO_DADOS` (opcional):** sobrescreve o diretório padrão `dados/` no Supervisório (usada automaticamente nos testes `AppTest`).
- **`POO_CONTROLADOR` (opcional):** caminho do binário do controlador usado pelo runner `tools/testar.py`.
- **`ETAPA_ATUAL`:** arquivo na raiz indicando a etapa ativa (`03`).
- **`dados/` (criado em tempo de execução):** armazena `planta.json`, `comando_planta.json`, `telemetria.json`, `solicitacao_operador.json`, `historico.db` e `notificacoes_email.log`.

---

## 8. Instalação e Execução (Passo a Passo)

### 1. Clonar o repositório e acessar a pasta
```bash
git clone https://github.com/lucasmaior10-cmd/poo-planta-controle.git
cd poo-planta-controle
```

### 2. Criar o ambiente virtual e instalar as dependências
**Opção padrão (com `python3-venv` e `pip` disponíveis):**
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
```

**Opção alternativa para Ubuntu/WSL sem `python3-pip`/`python3-venv` (sem `sudo`):**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
~/.local/bin/uv venv .venv
~/.local/bin/uv pip install --python .venv/bin/python -r requirements-dev.txt
```

*(Caso queira instalar apenas o necessário para abrir o Supervisório sem ferramentas de cobertura, substitua `requirements-dev.txt` por `requirements.txt`.)*

### 3. Compilar o controlador C++
```bash
make build
```

### 4. Executar o sistema completo (3 terminais na raiz do projeto)
Abra três terminais WSL/Linux na pasta do projeto e execute um comando em cada:

```bash
# Terminal 1 — Simulador da Planta (1 ciclo/segundo)
make planta

# Terminal 2 — Controlador C++ (modo contínuo)
make controlador

# Terminal 3 — Supervisório Streamlit
make supervisor
```

### 5. Verificar se está funcionando
- No **Terminal 1** e **Terminal 2**, observe os ciclos avançando, a confirmação de `ack`/`id` e as decisões de atuação.
- No **Terminal 3**, o Streamlit exibirá o endereço local (normalmente **`http://localhost:8501`**). Abra esse link no navegador para visualizar as métricas, gráficos, histórico e painéis de configuração/administração (senha admin: `adm123`).
- Você também pode inspecionar os *snapshots* JSON pelo terminal:
  ```bash
  .venv/bin/python tools/inspecionar.py --dados dados
  .venv/bin/python tools/inspecionar.py --dados dados --arquivo telemetria.json
  ```

---

## 9. Testes e Cobertura

### Como executar os testes
```bash
make test ETAPA=03
```

O comando compila os binários e executa `tools/testar.py`, validando **48 testes**:
- **5 executáveis autorais C++** (`tests/cpp/autorais_*.cpp`):
  - `autorais_medicao`: limites `[0, 100]` e rejeição de NaN/infinito/negativo em `Medicao`, `Atuacao` e `Alarme`.
  - `autorais_aquisicao`: parsing, rejeição de JSON/unidades inválidas, `Telemetria` e escrita atômica em `PublicadorJson`.
  - `autorais_estrategias`: comportamento de `EstrategiaFaixaHisterese` (banda morta) vs `EstrategiaProporcionalModulada` e polimorfismo.
  - `autorais_comandos`: `ComandoAtuacao` e `ComandoSeguranca`, IDs positivos incrementais, `foiConfirmado()` e formato JSON.
  - `autorais_seguranca`: disparo e histerese de rearme dos 4 alarmes críticos e prioridade dos intertravamentos.
- **12 testes da planta** (`tests/test_planta.py`): dinâmica determinística por seed, timeout de comando, id regressivo, sessão e escrita atômica.
- **5 testes do controlador** (`tests/test_controlador.py`): aquisição, falha em arquivo ausente/inválido, geração de `comando_planta.json` e idempotência no mesmo ciclo.
- **2 testes da interface Streamlit** (`tests/test_supervisor.py` via `AppTest`): exibição de leituras reais e avisos visíveis quando `telemetria.json` está ausente ou corrompido.
- **29 testes autorais Python** (`tests/autorais_supervisorio.py`): `RepositorioHistorico` (deduplicação SQLite e CSV), `MonitorAlarmes` + `NotificadorEmail` (borda de subida/descida e anti-spam), `NotificadorTela`, `autenticacao`, `EventoAlarme` e `_validar_configuracao` (trava de alarmes fora da faixa operacional).

### Como gerar os relatórios de cobertura
```bash
make cobertura ETAPA=03
```
Os relatórios são gerados em:
- **C++ (`gcovr`):** `build/relatorios/cpp/index.html` e `build/relatorios/cpp/resumo.json`
- **Python (`coverage`):** `build/relatorios/python/index.html` e `build/relatorios/python/resumo.json`

### Matriz de Testes e Lacunas Conhecidas

| Objeto / Método | Comportamento Verificado | Casos (Comum / Fronteira / Falha) | Teste Responsável | Lacuna Conhecida |
|---|---|---|---|---|
| `Medicao`, `Atuacao` | Validação de valores e percentuais `[0, 100]` | Comum (`50`, `25`), fronteira (`0`, `100`), falha (`-1`, `101`, `NaN`) preservando estado | `tests/cpp/autorais_medicao.cpp` | Sem lacunas relevantes no domínio numérico. |
| `Aquisicao`, `Telemetria`, `PublicadorJson` | Parse estrito de `planta.json`, montagem de `telemetria.json` e escrita atômica | Comum (JSON canônico), falha (`{}`, `versao: 2`, unidade errada, `nivel > 100`), verificação de ausência de `.tmp` | `tests/cpp/autorais_aquisicao.cpp` | Falha de permissão em disco no `rename` não simulada em teste unitário. |
| `EstrategiaFaixaHisterese`, `EstrategiaProporcionalModulada` | Decisões distintas (bang-bang com banda morta vs proporcional contínua) e `resetar()` | Comum (fora/dentro da faixa), fronteira (centro da faixa, saturação `0%`/`100%`) | `tests/cpp/autorais_estrategias.cpp` | Constantes da modulada calibradas para o modelo didático da planta. |
| `ComandoAtuacao`, `ComandoSeguranca` | Encapsulamento de atuação, ID positivo, `foiConfirmado()` e `gerarJson()` | Comum (`id=1`), fronteira (`ultimo == id`), falha (`id <= 0` lança exceção) | `tests/cpp/autorais_comandos.cpp` | Não testa diretamente via interface `IComando*` polimórfica em vetor misto. |
| `GerenciadorSeguranca::avaliar` | 4 alarmes críticos, histerese de rearme e intertravamentos | Comum (normal), fronteira (`15%/20%`, `85%/80%`, `75°C/70°C`, `15°C/18°C`), `resetar()` | `tests/cpp/autorais_seguranca.cpp` | Combinações simultâneas extremas de múltiplas falhas exercitadas parcialmente. |
| `ControladorProcesso`, `ValidadorSolicitacao` | Loop completo CLI, idempotência, confirmação e fallback | Comum (ciclo novo), fronteira (mesmo ciclo não reemite), falha (JSON inválido / ausente) | `tests/test_controlador.py` | Caminhos de `ValidadorSolicitacao` com `solicitacao_operador.json` corrompido têm cobertura parcial em teste integrado. |
| `RepositorioHistorico` | Persistência SQLite, deduplicação `(sessao, ciclo)` e exportação CSV | Comum (insert/select), fronteira (100x mesmo ciclo = 1 linha, sessões distintas), falha (`None`/malformado) | `tests/autorais_supervisorio.py` | Falhas de I/O de disco no SQLite tratadas defensivamente sem simulação de erro de disco. |
| `MonitorAlarmes`, `NotificadorEmail`, `NotificadorTela` | Borda de subida/descida, anti-spam, buffer circular e log Mock | Comum (ativação + normalização), fronteira (N ciclos ativos = 1 e-mail), `resetar()` | `tests/autorais_supervisorio.py` | Envio SMTP real (rede externa) não executado na suíte automatizada (coberto pelo modo Mock). |
| `supervisor/app.py` (`_validar_configuracao`, `AppTest`) | Exibição de telemetria, aviso de erro e trava de alarmes fora da faixa operacional | Comum (leitura válida), fronteira (alarme na borda da faixa), falha (`telemetria.json` ausente/`{`) | `tests/test_supervisor.py`, `tests/autorais_supervisorio.py` | Submissões interativas dos formulários Streamlit e coletor em thread têm cobertura menor no `coverage` (~53% em `app.py`). |

---

## 10. Estado Atual e Limitações

- **Funcionalidades concluídas:** Todos os requisitos obrigatórios (aquisição C++, duas estratégias, padrão Command, alarmes e intertravamentos, persistência SQLite deduplicada, exportação CSV, notificações Observer com anti-spam, IHM Streamlit completa, configuração via `solicitacao_operador.json` e suíte de 48 testes).
- **Em desenvolvimento / Pendentes:** Nenhuma pendência funcional aberta na entrega `v1`.
- **Limitações técnicas conhecidas:**
  1. **Teto térmico do simulador fornecido:** na física de `planta/simulador.py`, com `aquecedor = 100%`, a perda térmica passiva ($0.04 \times (T - 20)$) equilibra o ganho ($+1.5^\circ\text{C}$) em **$57.5^\circ\text{C}$**, portanto o alarme padrão de `75°C` é validado nos testes unitários C++ ou ajustando o limite na aba Administração.
  2. **Amostragem por snapshot:** como a comunicação usa arquivos de estado único (`telemetria.json`), um processo leitor mais lento que a planta pode perder ciclos intermediários; para mitigar isso na IHM, o Supervisório utiliza um coletor em segundo plano a cada `0,4s`.
  3. **Envio SMTP real:** depende de credenciais válidas e acesso de rede externo ao servidor SMTP configurado; nos testes automatizados e sem credenciais, utiliza-se o modo Simulação (`dados/notificacoes_email.log`).
