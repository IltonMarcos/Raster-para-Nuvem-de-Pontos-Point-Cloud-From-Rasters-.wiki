# RASTERS PARA NUVEM DE PONTOS COLORIDA ( * COLORED POINT CLOUD FROM RASTERS)

Este é um procedimento simples para converter rasters(mds e ortofoto) em uma nuvem de pontos colorida usando os softwares livres utilizados no curso da www.geoone.com.br para processamento de imagens de drones.(*This is a simple procedure to convert rasters (DSM and orthophoto) into a colored point cloud using the free software used in the www.geoone.com.br course for drone image processing.)


***

* Este procedimento não restaura a nuvem de pontos original, devido o fato dos raster(especialmente o MDS) serem provenientes de uma estimativa da Nuvem de Pontos original. * (This procedure does not restore the original point cloud).

* Util para, por exemplo, fazer uma nova classificação da nuvem de pontos e obter um novo MDT, Curvas de Nível ou Modelo 3D a partir da nuvem de pontos(no CloudCompare). * (Useful for, for example, making a new classification of the point cloud and obtaining a new MDT, Contour Curves or 3D Model from the point cloud)


***


## 1. DO QUE VAMOS PRECISAR: (WHAT WE WILL NEED:)

a) **RASTER:** Modelo Digital de Superfície(MDS) (* Digital Surface Model (DSM))

b) **RASTER:** Ortofotomosaico(procedente do mesmo processamento do MDS)e com Compressão de valor “DEFLATE” (*Orthophotomosaic (from the same DSM processing) and with Value Compression “DEFLATE”)

c) **Softwares:** QGIS com o Plugin LasTools (WhiteBoxTools pode ser uma alternativa ao Lastools) e CloudCompare. (* QGIS with LasTools Plugin (WhiteBoxTools can be an alternative to Lastools) and CloudCompare.)
Como instalar o LasTools(*How to install LasTools): https://youtu.be/agPYxWtiyow

![QGIS CLOUDCOMPARE RASTERS MDS ORTOFOTO](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/do%20que%20precisamos.png)


## 2. PROCEDIMENTO( * PROCEDURE):


### a) MDS PARA NUVEM DE PONTOS( * DSM TO POINT CLOUD).

1. Importe o MDS para dentro do QGIS ( *Import the DSM into QGIS).

MENU: `Camada > Adicionar Camada > Adicionar Camada Raster` ( * MENU: `Layer > Add Layer > Add Raster Layer`)


![ABRIR RASTER NO QGIS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/abrir%20raster.png)


Clique nos 3 Pontinhos para buscar raster no computador( * Click on the 3 dots to search for raster on the computer:)


![ABRIR RASTER NO QGIS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/buscar%20raster.png)


Aponte para o arquivo ( * choose file):


![ABRIR RASTER NO QGIS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/apontar%20para%20o%20arquivo.png)


***** OUTRA MANEIRA É SIMPLESMENTE ARRASTAR O MDES PARA DENTRO DO QGIS(* ANOTHER WAY IS TO SIMPLY DRAG MDES INTO QGIS).


2. Extraia o arquivo de coordenadas XYZ de cada pixel do MDS ( * Extract the XYZ coordinates file of each pixel from the MDS)


No QGIS há várias formas de fazer isso, depois de vários testes, a que resultou em melhor performance foi a ferramenta do GRASS “r.out.xyz”.(*In QGIS there are several ways to do this, after several tests, the one that resulted in the best performance was the GRASS tool “r.out.xyz”).
Como Executá-la(*How to run it):

Na caixa de pesquisa de Ferramentas de Processamento do QGIS, digite: “r.out.xyz” e dê um clique duplo nela(* In the QGIS Processing Tools search box, type: “r.out.xyz” and double click on it): 

![ABRIR RASTER NO QGIS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/ferramenta%20routxyz.png)


Em “Input raster(s)”, clique nos 3 pontinhos, selecione o MDS e volte.(* In “Input raster(s)”, click on the 3 dots, select the DSM and go back.)

Em “Field separator”, vamos digitar “comma”(o separador será a vírgula).(*In “Field separator”, we will type “comma” (the separator will be the comma).)

Em “XYZ File”, vamos nos 3 pontinhos, escolher em “Salvar Arquivo”, escolher a pasta e colocar o nome do arquivo com extensão . xyz. “Salvar”.(*In “XYZ File”, go to the 3 dots, choose “Save File”, choose the folder and put the file name with the extension . X Y Z. "To save".)

Enfim, clique em “Executar”(* Finally, click on “Run”)

![QGIS GRASSS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/rodar%20routxyz%20grass.png)


3) No CloudCompare, abra o arquivo gerado no procedimento anterior(* c) In CloudCompare, open the file generated in the previous procedure)

A maneira mais fácil é arrastá-lo para dentro do CloudCompare(* The easiest way is to drag it into CloudCompare.)


![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/Importar%20arquivo%20xyz%20para%20o%20CloudCompare.png)

Confira se as informações foram lidas corretamente e clique em “Apply All”.(* Check that the information was read correctly and click “Apply All”.)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/conferir%20se%20os%20dados%20est%C3%A3o%20lidos%20corretamente.png)

Aceite as transformações de Coordenadas clicando em “Apply to All”( * Accept the Coordinate transformations by clicking on “Apply to All”)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/aceite%20as%20transforma%C3%A7%C3%B5es%20de%20coordenadas.png)

Confira se a nuvem de pontos está correta(se tem as informações xyz - ferramenta “Point Picking” ) e se condiz com o MDS.( * Check if the point cloud is correct (if it has the xyz information - “Point Picking” tool) and if it matches the DSM.)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/point%20picking.png)

Salve a Nuvem de Pontos como .las ou .laz.( * Save the Point Cloud as .las or .laz.)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/salvar%20nuvem%20de%20pontos.png)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/salvar%20nuvem%20de%20pontos%202.png)


### b) COLORIZAÇÃO DA NUVEM DE PONTOS( * COLORIZING THE POINT CLOUD.).

De Volta ao QGIS, com o Plugin LasTools instalado, digite na caixa de Ferramentas de Processamento "lascolor". Dê um clique duplo nesta ferramenta para abrí-la)"( * Back in QGIS, with the LasTools Plugin installed, type in the Processing Tools box "lascolor". Double-click this tool to open it):

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/acionando%20lascolor.png)


Em “input LAS/LAZ file”, aponte para a nuvem de pontos que você gerou anteriormente( * In “input LAS/LAZ file”, point to the point cloud you generated earlier)

Em “Input ortho”, aponte para o ortofotomosaico. ( * Under “Input ortho”, point to the orthophotomosaic.)

Em “Output LAS/LAZ file [opcional]”, Escolha a pasta onde será salva a nuvem de pontos colorida. Digite o nome dela com a extensão pretendida(.las ou .laz). ( * In “Output LAS/LAZ file [optional]”, Choose the folder where the colored point cloud will be saved. Type her name with the desired extension (.las or .laz).)

![RASTER PARA NUVEM DE PONTOS](https://github.com/IltonMarcos/Raster-para-Nuvem-de-Pontos-Point-Cloud-From-Rasters-/blob/main/colorizando%20nuvem%20de%20pontos%20com%20ortofoto.png)



Terminando com sucesso esse processamento, você terá sua nuvem de pontos colorida. Então para comparação, arraste-a para dentro do Qgis, aguarde carregá-la e faça as comparações com o MDS e o ORTOFOTO que você já possui usando a ferramenta de identificação de feições e o plugin MAPSWIPE.
Caso não saiba como fazer isso, inscreva-se gratuitamente no Curso de QGIS da Geoone(https://geoone.com.br/cursos/curso_gratis) e assista ao vídeo do professor Leandro sobre o plugin (https://youtu.be/IOPsXHt8YI8)
( * By successfully completing this processing, you will have your colored point cloud. So for comparison, drag it into Qgis, wait for it to load and make comparisons with the DSM and ORTHOFOTO you already have using the feature identification tool and the MAPSWIPE plugin.
If you don't know how to do this, sign up for the Geoone QGIS Course for free (https://geoone.com.br/cursos/curso_gratis) and watch Professor Leandro's video about the plugin (https://youtu.be /IOPsXHt8YI8))





