Nesta seção abordaremos a parte da **extrusora** da impressora, dividida no motor de extrusão e no bico extrusor.

# Motor de Extrusão
O motor de extrusão, responsável por deslocar o filamento de impressão, será feito a partir de um motor de passo, em conjunto com uma estrutura de fixação na impressora.

# Bico Extrusor
Para o bico extrusor, utilizaremos um módulo extrusor [HotEnd V6](https://e3d-online.dozuki.com/c/V6), que é constituído por um termistor, um cooler, um bico de 0,3mm, um bloco aquecedor de alumínio e uma mangueira para o filamento. Diversos outros projetos parecidos utilizam este mesmo componente, diante do preço acessível e da praticidade.

Algumas fotos do HotEnd:

<img alt="Hotend v6" src="https://github.com/AndersonGarrote/impressora_3D_DVD/blob/master/Imagens/hotend.jpg" width="350px"></img>

<img alt="Extrusora" src="https://github.com/AndersonGarrote/impressora_3D_DVD/blob/master/Imagens/extrusora.jpg" width="350px"></img>

<img alt="Mangueira" src="https://github.com/AndersonGarrote/impressora_3D_DVD/blob/master/Imagens/mangueira.jpg" width="350px"></img>

A imagem abaixo mostra as três principais partes do módulo, pelas quais o filamento deverá passar:

<img alt="Divisões da extrusora" src="https://github.com/AndersonGarrote/impressora_3D_DVD/blob/master/Imagens/extrusora_partes.jpg" width="350px"></img>

* Na primeira, em vermelho, temos o conector da mangueira, por onde o filamento é recebido após ser deslocado pelo motor da extrusora; 
* Na segunda, em verde, temos o local onde ocorrerá o derretimento, com a presença de um cooler para regular a temperatura;
* Na terceira, em azul, temos o bico, que realizará o deposito do material para a impressão. Aqui também está o termistor, que medirá a temperatura do componente.

Os filamentos indicados para esta versão do HotEnd são de 1,75mm. A temperatura máxima recomendada é de [285°C](https://e3d-online.dozuki.com/Wiki/Maximum_temperatures_for_the_V6). Ainda estamos realizando testes para descobrir qual o melhor material para realizar as impressões.
