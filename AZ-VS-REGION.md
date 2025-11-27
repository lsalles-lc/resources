Aws - Region e Availability Zones

* O que são Regions:
    Em definição, as regions são locais onde os recursos serão inicializados e utilizados, por exemplo, se definirmos que a região de São Paulo sera utilizada, então a regions na aws sera sa-east-X sendo assim, todos recursos utilizados serão provisionados nessa região, existem atualmente diversas regiões disponíveis, tais como:
    - sa-east-1
    - us-east-1
    - us-east-2
    - ca-central-1
    - eu-central-1
    
    Em resumo, a region a ser utilizada vai depender de como você deseja posicionar seu app/stack. Em muitos dos casos o aconselhável é selecionar a região mais próxima do seu público alvo. Elas são demograficamente distintas e sem conexão entre elas.
    
* O que são as Availability Zones(AZ):
    Seguindo o conceito de região, as AZ são basicamente zonas dentro dessas regions, elas são isoladas com o objetivo de trazer maior disponibilidade dentro de uma region, por exemplo, se você quer ter maior disponibilidade na região na-east  temos múltiplas AZs, como por exemplo:


each AZ is 60 miles away.

AZ ID
	Region
	Geography

use1-az1
	us-east-1
	Virginia, United States of America

use1-az2
	us-east-1
	Virginia, United States of America

use1-az3
	us-east-1
	Virginia, United States of America

use1-az4
	us-east-1
	Virginia, United States of America

use1-az5
	us-east-1
	Virginia, United States of America

use1-az6
	us-east-1
	Virginia, United States of America


Nesse caso temos opções para uma mesma region, criando uma cadeia maior de disponibilidade e uma maior confiabilidade.


Resumindo, as Regions se concentram em uma localização geográfica específica e as Availability Zones são localizações espalhadas dentro dessa Region.

fontes:
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html
https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html

For November 24th 
High availability amazon [WIP]
Fault isolation boundaries [WIP]
