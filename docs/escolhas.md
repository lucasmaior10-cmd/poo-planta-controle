# Justificativas das Decisões de Projeto

Este documento apresenta as principais decisões tomadas durante o desenvolvimento do projeto, destacando os motivos das escolhas realizadas pela equipe e os benefícios esperados em relação à flexibilidade, segurança, organização e manutenção do sistema.

## 1. Flexibilidade na escolha da estratégia de controle

Foi implementada uma funcionalidade adicional que permite ao operador selecionar, diretamente pelo supervisório, qual estratégia de controle será utilizada pelo controlador.

Essa decisão foi tomada pensando na possibilidade de utilização do sistema em diferentes contextos industriais. Um tanque de chocolate líquido, por exemplo, pode possuir necessidades de controle diferentes de um tanque de óleo ou combustível, como tambem pensando nos atuadores como bombas e aquecedores, que podem ser mantidos ligados por longos periodos de tempo ou se devem ser poupados, ligando e desligando apenas quando nescessario.

Dessa forma, a escolha da estratégia não fica limitada a uma decisão fixa do controlador, permitindo adaptar o comportamento do sistema às necessidades de cada aplicação.

## 2. Utilização de faixas operacionais

Optamos por utilizar limites mínimos e máximos para configurar o nível e a temperatura, em vez de trabalhar inicialmente com um único ponto de referência (*setpoint*).

Posteriormente, decidimos reaproveitar essas mesmas faixas na estratégia proporcional modulada, utilizando a média entre os limites como ponto de referência.

Essa abordagem evita a necessidade de configurar parâmetros adicionais e mantém uma interface de operação mais simples e consistente.

## 3. Aplicação do padrão Strategy

As estratégias de controle foram implementadas em classes independentes, permitindo adicionar novos algoritmos futuramente sem precisar modificar a estrutura principal do controlador.

Essa escolha também permite que diferentes aplicações industriais utilizem estratégias distintas conforme suas necessidades, mantendo a flexibilidade e facilitando a manutenção do sistema.

## 4. Aplicação do padrão Command

O padrão Command foi utilizado para encapsular as ordens enviadas aos atuadores em objetos próprios.

Essa decisão permite separar a lógica que calcula a atuação da responsabilidade de transformar essa decisão em um comando válido, identificado e rastreável.

Além disso, foi implementado um mecanismo de confirmação por meio do identificador `ultimo_comando`, pois a emissão de um comando não garante que a planta realmente o recebeu e executou.

Assim, o controlador consegue acompanhar a confirmação das ordens e evitar problemas relacionados ao envio repetido de comandos.

## 5. Configuração e atualização das solicitações

Foi implementada uma comunicação adicional entre o supervisório e o controlador por meio de arquivos JSON, permitindo enviar configurações de operação e selecionar estratégias.

Decidimos que uma nova configuração somente seria aplicada na próxima medição válida recebida da planta. Isso garante que as decisões de controle sejam tomadas utilizando dados atualizados, evitando aplicar novas configurações sobre medições antigas ou inconsistentes.

## 6. Alarmes configuráveis e intertravamentos

Foram implementados quatro alarmes independentes para nível e temperatura, permitindo habilitar ou desabilitar cada um conforme a aplicação industrial.

Essa flexibilidade foi pensada para que o sistema possa atender a diferentes tipos de reservatórios. Por exemplo, um tanque que não pode ficar vazio precisa manter a proteção de nível mínimo ativa, enquanto outro processo pode não possuir essa mesma exigência.

Também foram implementados intertravamentos com prioridade sobre as estratégias normais de controle. A intenção é garantir que condições de segurança sejam respeitadas independentemente da estratégia selecionada pelo operador.

Um exemplo é impedir o funcionamento do aquecedor quando o nível do líquido está muito baixo, evitando o risco de aquecimento sem líquido suficiente.

## 7. Histerese nos alarmes

A histerese foi utilizada para evitar oscilações frequentes no estado dos alarmes causadas por pequenas variações nas medições da planta.

Como o simulador apresenta ruídos aleatórios nas leituras, um alarme poderia ficar alternando rapidamente entre ativo e inativo quando o valor estivesse próximo do limite configurado.

Com a utilização de limites diferentes para ativação e rearme, o sistema ganha maior estabilidade, evitando acionamentos desnecessários e notificações repetitivas.

## 8. Comportamento seguro diante de falhas de aquisição

Decidimos que o controlador não deveria continuar realizando atuações utilizando a última medição disponível quando fosse identificada uma falha ou inconsistência na aquisição dos dados.

Essa escolha considera que uma leitura antiga pode não representar mais as condições reais da planta. Utilizá-la para controlar os atuadores poderia provocar decisões incorretas e colocar o processo em risco.

Por isso, diante dessas situações, o sistema adota um comportamento seguro, evitando gerar comandos baseados em informações não confiáveis.

## 9. Proteção administrativa do supervisório

Foi implementada uma proteção por senha para permitir alterações nos parâmetros críticos dos alarmes e nas configurações de notificação por e-mail.

Essa decisão foi tomada porque a configuração dos alarmes e dos mecanismos de segurança representa uma responsabilidade importante na operação de um equipamento industrial.

Assim, procuramos restringir essas alterações a pessoas autorizadas, evitando modificações acidentais ou realizadas por operadores sem a devida autorização.

## 10. Aplicação dos padrões Repository e Observer

O padrão Repository foi utilizado para organizar o acesso ao banco de dados SQLite, isolando as operações de persistência da interface gráfica. Essa separação facilita a manutenção e evita que as operações SQL fiquem espalhadas pelo código do supervisório.

O padrão Observer foi utilizado para organizar o tratamento das notificações de alarmes, permitindo que diferentes componentes reajam às mudanças de estado.

A implementação das notificações por e-mail foi incorporada como uma funcionalidade adicional, buscando ampliar a utilidade do supervisório. Para evitar o envio excessivo de mensagens, os e-mails são disparados somente quando ocorre uma mudança no estado do alarme, e não a cada ciclo de atualização