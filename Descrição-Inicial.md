# Descrição Inicial

##Contexto:

O serviço de transporte alternativo **Uber** desencadeou descontentamento de taxistas em várias cidades do mundo. No Brasil, houveram manifestações em capitais como São Paulo, Rio de Janeiro e Brasília para que o aplicativo fosse proibido. O argumento dos que estão contra o aplicativo é que o serviço seria uma prática ilegal do serviço de táxi. A empresa, por sua vez, diz oferecer uma forma diferente de transporte, que ajuda a diminuir o transito e gerar renda.
Em meio a esta polêmica o grupo escolheu como tema a localização das regiões em que o Uber é mais aceito e as regiões menos aceitas no Brasil, de acordo com dados coletados pelo Twitter.

## Fonte dos dados:	
				
O trabalho será composto por dados retirados diretamente do **Twitter** por meio da API oficial que permite pré-processamento para retirar, por exemplo, os tweets que contém links, já que os mesmo são, em sua maioria, relacionados a notícias as quais tendem a ter um **conteúdo neutro**. Diferente de usuários físicos, perfil alvo do nosso estudo, que falam sobre sua **experiência e opinião** do aplicativo.
Para ter um volume relevante de dados, a coleta será feita semanalmente, já que o serviço só disponibiliza tweets salvos dos últimos 7 dias.

## Processamento e aplicação:		
			
Os tweets serão processados usando técnicas de **mineração de texto**, classificando-os em **“positivo” e “negativo”** de acordo com termos chave. Conhecendo a classificação e a localidade de cada tweet, tais dados serão sobrepostos, inicialmente, sobre o **mapa do país**, podendo diminuir a abstração, focando assim em estados ou cidades, como São Paulo e Rio de Janeiro.