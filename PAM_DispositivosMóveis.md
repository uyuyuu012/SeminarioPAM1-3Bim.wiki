Alexsandro Damasceno dos Santos 

Alvaro Andrade Santos 

## Felipe Mendes Reinoso 

Guilherme Passos Torres Tamashiro Seiki 

Leonardo Furlan Tavares 

## **DISPOSITIVOS MÓVEIS: DEFINIÇÃO E HARDWARE** 

**SÃO PAULO** 

**2026** 

Alexsandro Damasceno dos Santos 

Alvaro Andrade Santos 

Felipe Mendes Reinoso 

Guilherme Passos Torres Tamashiro Seiki 

Leonardo Furlan Tavares 

## **DISPOSITIVOS MÓVEIS: DEFINIÇÃO E HARDWARE** 

Trabalho apresentado à ETEC Professor Basilides de Godoy no curso de Desenvolvimento de sistemas, como parte dos requisitos para obtenção de menção. 

Orientador: Prof. Nilson Jose Alcides 

## **SÃO PAULO** 

**2026** 

## **SÚMARIO** 

|**INTRODUÇÃO..............................................................................................................4**|
|---|
|**1**<br>**Definição e evolução histórica...........................................................................5**|
|**1.1**<br>**O que são dispositivos móveis..........................................................5**|
|**1.2**<br>**Histórico................................................................................................5**|
|**1.3**<br>**Categorias.............................................................................................5**|
|**2**<br>**Processamento e Memória (O "Cérebro").........................................................6**|
|**2.1**<br>**System on a Chip.................................................................................6**|
|**Componentes principais do SoC.............................................................6**|
|**Benefícios do SoC.....................................................................................6**|
|**2.2**<br>**CPU e GPU............................................................................................7**|
|**CPU.............................................................................................................7**|
|**GPU.............................................................................................................8**|
|**2.3**<br>**Memórias..............................................................................................9**|
|**Memoria RAM.............................................................................................9**|
|**Armazenamento interno...........................................................................9**|
|**Tipos de armazenamento em Celulares..................................................9**|
|**3**<br>**Conectividade e Sensores................................................................................11**|
|**3.1**<br>**Módulos de Rede................................................................................11**|
|**3.2**<br>**Sensores.............................................................................................11**|
|**4**<br>**Tela, Bateria e Periféricos.................................................................................12**|
|**4.1**<br>**Tecnologias de Display.....................................................................12**|
|**4.2**<br>**Taxas de Atualização e Resolução...................................................12**|
|**4.3**<br>**Bateria e Energia................................................................................13**|
|**Capacidade e Tipos de Bateria..............................................................13**|
|**Carregamento Rápido e Eficiência........................................................13**|



|**4.4**<br>**Câmeras e Áudio................................................................................14**|
|---|
|**Câmeras...................................................................................................14**|
|**Sistemas de Áudio..................................................................................14**|
|**CONCLUSÃO.............................................................................................................15**|
|**REFERÊNCIAS...........................................................................................................16**|



4 

## **INTRODUÇÃO** 

Os dispositivos móveis estão cada vez mais presentes no cotidiano, sendo utilizados para comunicação, entretenimento, estudos, trabalho e diversas outras atividades. Com a evolução da tecnologia, aparelhos como smartphones, tablets e smartwatches passaram a reunir grande capacidade de processamento e diferentes recursos em dispositivos compactos e portáteis. 

Para compreender como esses dispositivos conseguem realizar tantas funções, é necessário conhecer os componentes responsáveis pelo seu funcionamento. Este trabalho apresenta a definição e a evolução dos dispositivos móveis, abordando seus principais componentes de hardware, como SoC, CPU, GPU, memória, sistemas de conectividade, sensores, telas, baterias, câmeras e sistemas de áudio. Dessa forma, busca-se compreender como esses elementos trabalham em conjunto para proporcionar o desempenho e os recursos encontrados nos dispositivos atuais. 

5 

## **1 DEFINIÇÃO E EVOLUÇÃO HISTÓRICA** 

## **1.1 O que são dispositivos móveis** 

Um dispositivo móvel nada mais é do que um pequeno computador feito para você levar para qualquer lugar. As três regras básicas desse tipo de aparelho são: ser leve e portátil, funcionar sem usar fios (conectado à internet ou ao Wi-Fi) e ter uma bateria para funcionar sem precisar ficar preso na tomada. 

## **1.2 Histórico** 

Anos 80 e 90 (Os "Tijolões"): Os primeiros celulares eram gigantes, pesados, a bateria durava pouco e só serviam para fazer chamadas de voz básicas. 

Anos 2000 (PDAs e celulares com teclado): Surgiram as telas coloridas, o envio de SMS, agendas digitais e celulares com teclados completos (como os antigos BlackBerry), voltados para trabalho e e-mails. 

Era Moderna (Smartphones e Dobráveis): Com a chegada das telas sensíveis ao toque (touchscreen), os celulares viraram centrais de aplicativos. Hoje em dia, já existem até os modelos com telas flexíveis que dobram ao meio. 

## **1.3 Categorias** 

Smartphones: Os celulares modernos que fazem de tudo: chamadas, fotos, navegação na internet e jogos. 

Tablets: Aparelhos com telas maiores, ótimos para ver vídeos, ler, estudar e trabalhar. 

Smartwatches: Relógios inteligentes que marcam passos, batimentos cardíacos e mostram as notificações do celular no seu pulso. 

Óculos de Realidade Aumentada e Virtual (AR/VR): Óculos tecnológicos que misturam o mundo real com elementos digitais ou criam um mundo 3D totalmente virtual para jogos e trabalho. 

6 

## **2 PROCESSAMENTO E MEMÓRIA (O "CÉREBRO")** 

## **2.1 System on a Chip** 

***** System on a Chip* (SoC) é uma tecnologia baseada no conjunto de vários componentes essenciais para o funcionamento de um computador em um circuito integrado. Contendo todos os componentes, exceto a fonte. 

## **Componentes principais do SoC** 

Unidade Central de Processamento (CPU): processador central do SoC e responsável por executar a maioria das tarefas genéricas, como cálculos; 

Unidade de Processamento Gráfico (GPU): lida com aplicações gráficas como softwares de renderização; 

Unidade de Processamento Neural (NPU): microprocessador especializado para agilizar e melhorar o desempenho nas tarefas de inteligência artificial no dispositivo, presente em aparelhos de alto desempenho; 

Processador de Sinal de Imagem (ISP): chip responsável em converter os dados brutos da câmera para imagens digitais otimizadas, processamento de imagens digitais. Sendo fotografias e vídeos. 

Processador Digital de Sinal (DSP): processador responsável por manipular sinais digitais, como áudio e vídeo 

Controladores: lidam com interfaces de entrada e saída do dispositivo, como conexões USB e HDMI; 

Modens e rádios: responsáveis pela comunicação sem fio, como acesso à internet, conexões Wi-Fi, Bluetooth e NFC(Comunicação de Campo Próximo) 

## **Benefícios do SoC** 

Menor uso de espaço: como os componentes utilizando menos espaço, permitem dispositivos mais finos e leves. 

7 

Melhor desempenho: pela integração dos componentes, a comunicação entre os processadores e memórias são facilitadas 

Menor consumo de energia: minimiza a necessidade de transferência de dados que consomem muita energia entre chips separados. 

## **2.2 CPU e GPU** 

## **CPU** 

Unidade de processamento central (CPU) é o cérebro de um telefone celular, dizendo ao dispositivo o que fazer e como fazer. A CPU é um conjunto de circuitos eletrônicos que executa o sistema operacional e os aplicativos, gerenciando outras operações. 

CPU é o gerenciador que transforma entrada de dados em saída de informações como resultados de cálculos. Esta unidade pode realizar várias funções simultaneamente, como um cérebro humano, explicando a comparação ao um cérebro. Significando que também regula. 

## **Componentes da CPU** 

Como abordado anteriormente, CPU é um conjunto de circuitos eletrônicos que executam operações para o sistema operacional e aplicações. 

Unidade de Controle (UC): coordena o fluxo de dados para a CPU e gerencia o processo de informações. Possui um decodificador de informações que interpreta essas informações da memória e converte em micro-operações para a CPU executar. 

Unidade Aritmética/Lógica (ULA): essa unidade realiza operações básicas de aritmética (adição, subtração, divisão e multiplicação), e operações lógicas (AND, OR, NOT) nos dados, conforme instruções da UC. 

Unidade de memória: lida com tarefas relacionadas a memória, como gerenciamento do fluxo de dados e supervisão do trabalho da memória cache. Essa 

8 

unidade possuí as instruções necessárias para o processamento de dados e oferecem salvaguardas de proteção de memória. 

Cache: pequena memória em que são alocados dados temporários que serão processados, por causa da velocidade, sendo superior a da memória RAM. 

Registradores: registradores são uma forma de memória permanente, permitindo a CPU exercer instruções de forma eficiente. 

Clock: garante que a CPU se mantém altamente sincronizada. Sendo controlado emitindo pulsos elétricos em intervalos regulares. A velocidade é conhecida como frequência do clock, medida em Hertz (Hz). 

## **Funcionamento** 

A CPU é regida pela unidade de controle, sendo sincronizado pelo clock do computador. A CPU funciona de acordo com um ciclo estabelecido, exigindo um certo número de repetições das seguintes instruções do computador. Seguindo uma ordem de execução: 

Busca: as buscas ocorrem recuperando dados da memória RAM. 

Decodificação: o decodificador converte as instruções binárias para sinais elétricos para outras partes da CPU 

Execução: acontece quando o dispositivo interpreta e executa o conjunto de instruções que foi dado. 

## **GPU** 

A Unidade de Processamento Gráfico é um circuito especializado em cálculos matemáticos rápidos. Geração de imagens, vídeos e aprendizado de máquinas são tarefas que exigem operações matemáticas aplicadas em grandes conjuntos de dados. A  GPU permiti que várias dessas operações sejam executadas em paralelo, aumentando a eficiência de processamento de tarefas com computação intensa. 

9 

## **2.3 Memórias** 

## **Memoria RAM** 

Random Acess Memory é o espaço em que o sistema guarda temporariamente os dados e programas que estão sendo usados naqueles momentos, para o processador ter um acesso rápido. O objetivo da memória RAM é deixar o sistema mais ágil e possibilitar multitarefas sem lentidão. A memória RAM possui as seguintes características 

Capacidade (GB): quanto maior a quantidade de gigabytes de RAM, maior a capacidade de dados que o dispositivo consegue gerenciar simultaneamente. 

Velocidade: é mais rápida que o armazenamento em disco, ideal para alta performance. 

Volatilidade: ao desligar, os dados da RAM são perdidos, pois não há mais circulação de energia elétrica e sendo uma memória de curto prazo. 

## **Armazenamento interno** 

Armazenamento interno se refere a memória permanente do dispositivo, responsável de guardar o sistema operacional, aplicações e outros arquivos. 

Armamento interno é comparável a base do funcionamento do aparelho estável do aparelho, sendo um arquivo definitivo, mantendo todos os dados seguros mesmo quando o aparelho está desligado. 

## **Tipos de armazenamento em Celulares** 

Universal Flash Storage (UFS): é uma interface de armazenamento de alto desempenho que requer baixo consumo de energia para manter as informações. Processando em modo full-duplex, processando simultaneamente dados de entrada e saída, eliminando gargalos 

eMMC: a sigla significa "cartão multimídia embutido", esse é um tipo de memória flash que evolui a tecnologia presente nos cartões de memória MMC. 

10 

NVMe: é um protocolo de comunicação otimizado para o acesso a dispositivo de armazenamento como os SSDs. Sendo possível gerenciar mais de 60 mil lista de tarefas e cada lista pode suportar mais de 60 mil comandos. 

11 

## **3 CONECTIVIDADE E SENSORES** 

## **3.1 Módulos de Rede** 

Os celulares possuem tecnologias que permitem a comunicação sem fio e sensores que ajudam o aparelho a perceber o ambiente. O Wi-Fi (Wireless Fidelity) conecta o celular à internet por meio de ondas de rádio, enquanto o Bluetooth permite a conexão com dispositivos próximos, como fones e caixas de som. O NFC (Near Field Communication ou Comunicação por Campo de Proximidade) realiza comunicação a curta distância e é muito usado em pagamentos por aproximação. Já o GPS (Global Positioning System ou Sistema de Posicionamento Global) utiliza sinais de satélites para determinar a localização do celular. 

As redes celulares, como 4G e 5G (o 5G é a quinta geração por isso o nome), permitem acessar a internet e realizar chamadas sem depender do Wi-Fi. O 5G oferece maior velocidade, menor latência e capacidade para conectar mais dispositivos. No futuro, tecnologias como o 6G poderão melhorar ainda mais essas características. 

## **3.2 Sensores** 

Os celulares também possuem diversos sensores. O acelerômetro detecta movimentos e mudanças de aceleração, enquanto o giroscópio detecta rotações e ajuda em jogos e aplicativos de realidade aumentada. O sensor de proximidade identifica quando algo está perto da tela, sendo usado, por exemplo, para desligá-la durante chamadas. 

A biometria permite identificar o usuário por características físicas. O leitor de impressão digital reconhece a digital cadastrada, enquanto o reconhecimento facial utiliza características do rosto. Dessa forma, os sensores e módulos de comunicação trabalham juntos para que o celular possa se comunicar, identificar sua localização, perceber movimentos e interagir com o mundo físico. 

12 

## **4 TELA, BATERIA E PERIFÉRICOS** 

A tela é a principal interface de interação entre o usuário e o celular, sendo responsável por exibir a interface gráfica e atuar como a principal forma de interagir com o dispositivo. 

## **4.1 Tecnologias de Display** 

LCD (Liquid Crystal Display): é uma tecnologia de tela baseada em cristais líquidos que não emitem luz própria, exigindo uma camada de iluminação traseira constante (backlight). Já que o painel está sempre iluminado, a reprodução da cor preta exibe um aspecto acinzentado, fazendo com que fundos escuros consumam mais energia. 

OLED (Organic Light-Emitting Diode) e AMOLED: são telas formadas por diodos orgânicos onde cada pixel emite sua própria luz de forma completamente independente. O AMOLED é uma variação do OLED desenvolvida principalmente para dispositivos móveis. Ele permite que os pixels sejam completamente desligados para exibir a cor preta, resultando em um maior contraste e uma grande economia de energia ao exibir imagens escuras. 

## **4.2 Taxas de Atualização e Resolução** 

Resolução: determina a quantidade de pixels presentes no painel, definindo a nitidez do que é exibido. Modelos comuns usam resoluções como Full HD e Quad HD. Quanto maior a densidade de pixels (PPI), mais definidos são os textos e as imagens. 

Taxas de atualização: medida em Hertz (Hz), ela indica o número de vezes que a tela atualiza a imagem por segundo. Enquanto o padrão histórico era de 60Hz, painéis de 90Hz e 120Hz tornaram-se populares por entregarem transições, rolagens de página e animações muito mais fluidas, embora exijam maior processamento e consumam mais eletricidade. 

13 

## **4.3 Bateria e Energia** 

O componente responsável por fornecer e armazenar a energia elétrica que mantém o dispositivo e todos os seus processadores e sensores em funcionamento. 

# **Capacidade e Tipos de Bateria** 

Íon de lítio (Li-Ion): padrão na indústria atual, essas baterias são utilizadas por conseguirem armazenar alta densidade de energia em um espaço físico reduzido. Elas não apresentam o "efeito memória" (o chamado vício de bateria) e possuem uma taxa de autodescarga bastante baixa enquanto o aparelho está desligado. 

Capacidade em mAh (miliampere-hora): é a unidade de medida que indica a capacidade de armazenamento de energia da bateria. Em tese, um número maior de mAh significa que a bateria consegue fornecer energia por mais tempo. No entanto, a autonomia real depende diretamente da performance e do uso de energia dos outros componentes, além de como o aparelho é usado e suas configurações. 

# **Carregamento Rápido e Eficiência** 

Carregamento rápido: tecnologia que permite o envio de uma quantidade maior de energia (aumentando a voltagem ou a corrente) para o dispositivo, diminuindo o tempo conectado à tomada. Exige controladores de energia no próprio aparelho e no carregador para gerenciar a temperatura e evitar danos nas células de lítio. 

Eficiência energética: a duração da bateria depende grandemente da eficiência e de como o processador (SoC) e a tela gerenciam a energia. Processadores construídos em litografias menores e telas que adaptam sua taxa de atualização baseadas no conteúdo ajudam a prolongar o tempo de uso sem exigir baterias fisicamente maiores. 

14 

## **4.4 Câmeras e Áudio** 

Os periféricos multimídia são os responsáveis pela captura do ambiente externo e a reprodução de mídias, exigindo integração total com o hardware de processamento de imagem e som. 

# **Câmeras** 

Sensores: são chips de silício sensíveis à luz que convertem os fótons em sinais elétricos. Sensores fisicamente maiores têm a capacidade de absorver mais luz, o que melhora consideravelmente a qualidade e a nitidez da imagem capturada, reduzindo ruídos em ambientes escuros. 

Lentes: conjunto de elementos ópticos de vidro ou plástico que guiam e focam a luz diretamente no sensor fotográfico. As especificações das lentes determinam a abertura e a distância focal, permitindo diferentes tipos de captura, como as ultrawide (campo de visão amplo) e as teleobjetivas (foco a longas distâncias). 

# **Sistemas de Áudio** 

Alto-falantes e microfones: responsáveis pela entrada e saída de áudio. A maioria dos dispositivos modernos de alto desempenho utiliza som estéreo, acionando o alto-falante inferior e superior simultaneamente para criar a ilusão de profundidade. 

Cancelamento de ruído e DSP: os microfones trabalham em conjunto com o Processador Digital de Sinal (DSP) para identificar ruídos ambientes durante chamadas ou gravações e emitir frequências que anulam esses barulhos indesejados, isolando a voz do usuário. 

15 

## **CONCLUSÃO** 

Os dispositivos móveis passaram por uma grande evolução, deixando de ser aparelhos voltados principalmente para comunicação e tornando-se computadores compactos capazes de executar uma grande variedade de tarefas. Essa evolução foi possível graças ao desenvolvimento e à integração de diferentes componentes de hardware. 

Ao analisar elementos como SoC, CPU, GPU, memória, conectividade, sensores, telas, baterias, câmeras e sistemas de áudio, é possível perceber que o funcionamento de um dispositivo móvel depende da integração entre todos esses componentes. Cada parte possui uma função específica, mas seu desempenho está diretamente relacionado ao trabalho conjunto com as demais. Assim, compreender o hardware dos dispositivos móveis permite entender melhor como a tecnologia presente nesses aparelhos evoluiu e como ela possibilita os recursos utilizados atualmente. 

16 

## **REFERÊNCIAS** 

APPLE **. Baterias: por que íon de lítio?** Apple, [s. d.]. Disponível em: 

https://www.apple.com/br/batteries/why-lithium-ion/. Acesso em: 15 ago. 2026. 

ASUS **. O que é GPU? Saiba qual a sua importância** . ASUS Brasil, 19 fev. 2026. Disponível em: ASUS Brasil. Acesso em: 15 ago. 2026. 

ASUS. **O que é memória RAM e como ela impacta no desempenho do PC** . ASUS Brasil, 23 jan. 2026. Disponível em: ASUS Brasil. Acesso em: 15 ago. 2026. 

BRASIL ESCOLA. **GPS: Sistema de Posicionamento Global** . Brasil Escola, [s. d.]. Disponível em: Brasil Escola. Acesso em: 15 ago. 2026. 

BUSCAPÉ. **O que é giroscópio?** Buscapé, [s. d.]. Disponível em: Buscapé. Acesso em: 15 ago. 2026. 

CANALTECH. **Como funciona o carregamento rápido?** Canaltech, 1 nov. 2017. Disponível em: Canaltech. Acesso em: 15 ago. 2026. 

CANALTECH. **Como funciona o cancelamento de ruído dos fones de ouvido?** Canaltech, [s. d.]. Disponível em: Canaltech. Acesso em: 15 ago. 2026. 

CANALTECH. **Qual a diferença entre telas HD, Full HD e 2K?** Canaltech, [s. d.]. Disponível em: Canaltech. Acesso em: 15 ago. 2026. 

DESKTOP. **O que é Wi-Fi? Desktop** , [s. d.]. Disponível em: Desktop. Acesso em: 15 ago. 2026. 

EZURIO. **System-on-Module vs. System-on-Chip: what's the difference?** Ezurio, [s. d.]. Disponível em: Ezurio. Acesso em: 15 ago. 2026. 

HP. **NPU vs GPU: principais diferenças para PCs com IA** . HP Brasil, [s. d.]. Disponível em: HP Brasil. Acesso em: 15 ago. 2026. 

IBM. **Central Processing Unit (CPU).** IBM, [s. d.]. Disponível em: IBM. Acesso em: 15 ago. 2026. 

IBM. **What is a Neural Processing Unit (NPU)?** IBM, [s. d.]. Disponível em: IBM. Acesso em: 15 ago. 2026. 

17 

LENOVO. **How does a CPU work?** Lenovo, [s. d.]. Disponível em: Lenovo. Acesso em: 15 ago. 2026. 

LENOVO. **System on a Chip. Lenovo** , [s. d.]. Disponível em: Lenovo. Acesso em: 15 ago. 2026. 

QUALCOMM. **What is 5G?** Qualcomm, [s. d.]. Disponível em: Qualcomm. Acesso em: 15 ago. 2026. 

SAMSUNG. **What are the different types of camera lenses?** Samsung, [s. d.]. Disponível em: Samsung. Acesso em: 15 ago. 2026. 

SYNOPSYS. **What is Universal Flash Storage (UFS)?** Synopsys, [s. d.]. Disponível em: Synopsys. Acesso em: 15 ago. 2026. 

TECNOBLOG. **Armazenamento UFS: o que é e quais são as versões do padrão de memória flash** . Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **Como funciona a câmera de um celular?** Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é armazenamento interno? Conheça os principais tipos de memória interna** . Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é CPU, unidade central de processamento?** Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é mAh? Entenda a medida de capacidade da bateria.** Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é NVMe? Entenda a origem e as vantagens do protocolo para SSDs. Tecnoblog** , [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é um processador de sinal digital (DSP)?** Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **O que é um SoC (System on a Chip)?** Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

18 

TECNOBLOG. **O que é taxa de atualização? Entenda os Hertz (Hz) da sua tela** . Tecnoblog, [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

TECNOBLOG. **Qual a diferença entre telas LCD, OLED e AMOLED? Tecnoblog** , [s. d.]. Disponível em: Tecnoblog. Acesso em: 15 ago. 2026. 

