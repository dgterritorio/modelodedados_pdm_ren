# Plugin QGIS para carregar dados para o Modelo de Dados do PDM

Para apoio aos utilizadores na criação de ficheiros GeoPackage de acordo com o Modelo de Dados do PDM, é disponibilizado gratuitamente pela Direção-Geral do Território (DGT) um plugin para o software livre [QGIS](https://qgis.org/).

Este plugin permite ao utilizador estruturar e importar, de forma interativa, dados geográficos existentes noutros formatos e com diferentes estruturas de informação, convertendo-os num ficheiro GeoPackage organizado de acordo com o modelo de dados definido.

## Instalação do Plugin QGIS

### 1. Descarregar o plugin

Descarregue a versão mais recente do plugin [`pdm_importar_md.zip`](pdm_importar_md.zip) a partir do [repositório GitHub](.) e guarde o ficheiro no computador.

- [Descarregar ficheiro `.zip`](https://github.com/dgterritorio/modelodedados_pdm_ren/raw/refs/heads/main/modelosdedados/pdm/plugin_qgis/pdm_importar_md.zip)

![Descarregar o plugin](media/download.png)

### 2. Abrir o QGIS

Abra o [QGIS](https://qgis.org/download/) utilizando uma versão igual ou superior a 3.44. O plugin é compatível com o QGIS 3.44 (Qt5) e com o QGIS 4.x (Qt6).

### 3. Instalar o plugin

No QGIS, instale o plugin `pdm_importar_md.zip` seguindo a sequência de passos apresentada na figura:

![Instalar o plugin no QGIS](media/instalar_plugin_qgis_pdm.png)

Após a instalação, o plugin fica disponível no menu `Plugins` e na Barra de ferramentas de plugins, conforme ilustrado na figura seguinte:

![Abrir o plugin no QGIS](media/abrir_plugin_qgis_pdm.png)

## Interface do plugin

A interface do plugin é composta por uma Barra de ferramentas e dois separadores: **Configuração/Mapeamento** e **Registo**.

![Interface do plugin PDM](media/interface_plugin_pdm.png)

- A **Barra de Ferramentas** localiza-se na parte superior esquerda da interface do plugin e reúne os botões de acesso rápido a funcionalidades de apoio à sua utilização, nomeadamente guardar e carregar configurações, descarregar o modelo, aceder à ajuda e verificar se há novas versões.
- O separador **Configuração/Mapeamento** permite converter dados de origem, provenientes de diferentes formatos e fontes de dados (GPKG, PostgreSQL/PostGIS, SHP, MPK, CSV e pastas GDB), para o modelo de dados do PDM, em formato GeoPackage. Está organizado em quatro caixas: **Modelo**, **Dados de origem**, **Mapeamento dos dados** e **Importação**. A conversão é realizada através do mapeamento de campos e de valores, de acordo com o Catálogo de Objetos, a Geometria dos Objetos e a Estrutura da Base de Dados Geográfica, previstos na Parte II e nos Anexos I e II da Norma Técnica do PDM.
- O separador **Registo** (Log) apresenta todas as mensagens geradas pelo plugin.

A descrição da Barra de Ferramentas e a explicação do modo de funcionamento de cada separador encontram-se apresentadas na Ajuda do plugin (botão ![Ícone da Ajuda](ajuda/img/mActionHelpContents.svg)).

---

## Utilização do Plugin QGIS

### Descarregar e abrir o modelo de dados

Para iniciar a utilização das opções e ferramentas de configuração e execução dos processos de importação e conversão dos dados, é necessário carregar o modelo de dados para a área de trabalho.

O carregamento do modelo de dados pode ser efetuado de duas formas distintas, consoante o objetivo do utilizador:

- **A.** Utilizar o modelo completo, incluindo as simbologias do Catálogo de Simbologia do PDM;
- **B.** Manter as camadas e configurações de visualização do utilizador, ou seja, trabalhar com a base de dados modelo sem utilizar as camadas e configurações de visualização definidas no projeto predefinido.

#### A. Utilizar o modelo completo

1. Instale o plugin `pdm_importar_md.zip`, descarregado do repositório GitHub, conforme descrito em [Instalação do Plugin QGIS](#instalação-do-plugin-qgis), e abra-o.
2. Clique no botão **Descarregar Modelo**, identificado pelo ícone ![Ícone para descarregar o modelo](media/zip.png), na Barra de Ferramentas do plugin.
3. Na janela **Guardar o Modelo PDM**, escolha a pasta onde pretende guardar o ficheiro `pdm_modelo.zip` e clique em **Guardar**.
4. Descompacte o ficheiro `pdm_modelo.zip`. Mantenha os ficheiros `PDM_modelo.qgs` e `pdm_modelo_gpkg.gpkg` na mesma pasta, para garantir o correto funcionamento do projeto.
5. Abra o projeto `PDM_modelo.qgs`.

![Ficheiros do modelo PDM](media/modelo_zip_pdm.png)

#### B. Manter as camadas e simbologias do utilizador

A importação de dados de origem para a base de dados modelo pode ser realizada sem abrir o projeto QGIS predefinido. O utilizador pode trabalhar com as suas próprias camadas e simbologias, independentemente das camadas e configurações de visualização definidas no projeto modelo, uma vez que a base de dados funciona de forma autónoma.

1. Siga os passos 1 a 4 da opção A para descarregar e descompactar o ficheiro `pdm_modelo.zip`.
2. Sem abrir o projeto `PDM_modelo.qgs`, no separador **Configuração/Mapeamento**, caixa **Modelo**, use **Selecionar GeoPackage** para escolher o ficheiro `pdm_modelo_gpkg.gpkg`.

### Importar dados para o modelo

Antes de proceder ao mapeamento dos objetos, verifique se os dados estão corretamente georreferenciados e utilizam o sistema de coordenadas oficial ETRS89 / Portugal TM06 (EPSG:3763).

Para realizar a importação de dados, consulte a Ajuda do plugin no botão ![Ícone da Ajuda](ajuda/img/mActionHelpContents.svg) e veja o vídeo de demonstração:

![Demonstração de utilização do plugin](media/plugin.gif)

Para acompanhar ao seu ritmo, [descarregue o vídeo](https://github.com/dgterritorio/modelodedados_pdm_ren/raw/refs/heads/main/modelosdedados/pdm/plugin_qgis/media/plugin.mp4) (MP4, 38,6 MB) e abra-o num leitor de vídeo, onde pode pausar, recuar e reduzir a velocidade.

Se abrir o plugin sem o modelo de dados carregado no projeto, aparece a seguinte mensagem:

> Nenhum GeoPackage com tabelas 'objeto_ponto', 'objeto_linha' ou 'objeto_poligono' foi encontrado. Por favor, carregue o modelo de dados no mapa antes de usar o plugin.

Nesse caso, abra o projeto `PDM_modelo.qgs` (opção A) ou use **Selecionar GeoPackage** (opção B).

### Outros exemplos

Veja como importar dados utilizando uma configuração JSON guardada:

![Importar uma configuração JSON](media/importar_json.gif)

[Descarregar o vídeo de importação de configuração JSON (MP4, 36,1 MB)](https://github.com/dgterritorio/modelodedados_pdm_ren/raw/refs/heads/main/modelosdedados/pdm/plugin_qgis/media/importar_json.mp4)
