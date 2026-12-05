# Modelo de Dados do PDM

Para apoiar a criação ou a configuração da base de dados das plantas do Plano Diretor Municipal (PDM), de acordo com o [Modelo de Dados do PDM em vigor](.), a Direção-Geral do Território (DGT) disponibiliza um conjunto de recursos, incluindo um modelo de base de dados no formato [GeoPackage](https://www.geopackage.org/) (GPKG), formato aberto da OGC.

Os recursos encontram-se disponíveis neste repositório GitHub e destinam-se a apoiar a implementação, a utilização e a manutenção do Modelo de Dados do PDM.

## Conteúdo do repositório

* `estilos` - ficheiros com a simbologia dos objetos geográficos para utilização no QGIS
* `info`
  * `compara_modelo_dados_pdm.md` - correspondência entre os campos das tabelas do anterior modelo de dados e do modelo atual
* `media` - imagens associadas à documentação do modelo de dados do PDM
* `modelo`
  * `PDM_modelo.qgs` - projeto QGIS modelo para a criação e utilização da base de dados (inclui a simbologia prevista no Catálogo de Simbologia)
  * `pdm_modelo_gpkg-catalogo.csv` - catálogo de objetos do modelo de dados
  * `pdm_modelo_gpkg.gpkg` - modelo da base de dados em formato GeoPackage
* `norma`
  * [`README.md`](norma/README.md) - informação sobre a disponibilização da Norma Técnica do PDM
* `plugin_qgis` - ficheiros relativos ao Plugin QGIS desenvolvido pela DGT
  * `ajuda` - ajuda do plugin (`ajuda.html` e imagens), consultada pelo plugin quando há ligação à internet
  * `LICENSE` - licença de utilização do plugin
  * `media` - imagens e vídeo da documentação do plugin
  * `pdm_importar_md.zip` - plugin para instalação no QGIS
  * `README.md` - instruções de instalação e utilização do plugin
  * `VERSION_INFO.json` - versões atuais do plugin, do GeoPackage modelo e do projeto modelo, usadas pelo plugin para verificar se há atualizações
* `sql`
  * `pdm_modelo_gpkg.sql` - estrutura da base de dados modelo, incluindo tabelas, vistas e triggers para o cálculo automático de áreas e comprimentos.
  * `pdm_modelo_postgres.sql` - estrutura da base de dados modelo para PostgreSQL/PostGIS.
  * `pdm_modelo_postgres_multi_dtcc.sql` - estrutura da base de dados modelo para PostgreSQL/PostGIS, com suporte à utilização por múltiplos DTCC.
* `LICENSE` - licença de utilização de software livre, GNU AGPLv3.
* `README.md` - documentação geral sobre o Modelo de Dados do PDM.

---

## Plugin QGIS

O Plugin desenvolvido pela DGT permite apoiar a criação das plantas do PDM de acordo com o Modelo de Dados em vigor, bem como a conversão de bases de dados de origem para a estrutura da base de dados modelo.

Mais informação sobre o Plugin QGIS, incluindo instruções de utilização e os ficheiros necessários à sua instalação, encontra-se disponível [aqui](plugin_qgis/).

---

## Estrutura da Base de Dados

### Tabelas

- `codigo_ine`  
  Lista os municípios e os respetivos códigos da divisão administrativa do Instituto Nacional de Estatística (código DTCC).
- `atribuir_municipio`  
  Identifica o município de trabalho do utilizador. Esta tabela contém um único registo e funciona como elemento de configuração, centralizando a identificação do território a que os dados se referem através do código DTCC. O respetivo código atua como chave estrangeira nas tabelas gráficas, garantindo a integridade referencial. Qualquer alteração ao registo é automaticamente refletida nas tabelas dependentes, assegurando a associação de todos os dados ao mesmo município.
- `objeto_planta`  
  Garante a integridade relacional das geometrias (tabelas gráficas) e alfanumérica (tabela `catalogo`) com as plantas do PDM (Ordenamento e Condicionantes), utilizando chaves compostas e restrições condicionais baseadas no tipo de planta.
- `catalogo`  
  Identifica os objetos que podem existir na base de dados, a natureza geométrica que cada objeto pode assumir e a sua organização em cada planta do plano.
- `objeto_ponto`  
  Contém os objetos espaciais do tipo **pontual**. Esta tabela possui um trigger para gerar automaticamente o UUID.
- `objeto_linha`  
  Contém os objetos espaciais do tipo **linear**. Esta tabela possui triggers para:
  - gerar UUID;
  - calcular automaticamente o comprimento (`comp_m`) em metros.
- `objeto_poligono`  
  Contém os objetos espaciais do tipo **poligonal**. Esta tabela possui triggers para:
  - gerar UUID;
  - calcular automaticamente a área (`area_m2`) em m².
- `ato_especifico`  
  Tabela de preenchimento exclusivo para os objetos da Planta de Condicionantes que tenham associada uma servidão ou restrição de utilidade pública constituída por ato específico.

## Diagrama da Base de Dados

![Diagrama da base de dados do PDM](media/pdm_diagrama_gpkg.png)

> [Abrir correspondência de campos entre modelo de dados e a versão anterior](info/compara_modelo_dados_pdm.md).

## Vistas auxiliares

Visam facilitar a consulta e utilização do plugin:

- `catalogo_ord`  
  Lista os objetos da planta de ordenamento.
- `catalogo_cond`  
  Lista os objetos da planta de condicionantes.
- `catalogo_ord_pt`  
  Lista os objetos da planta de ordenamento que possuem geometria pontual.
- `catalogo_ord_ln`  
  Lista os objetos da planta de ordenamento que possuem geometria linear.
- `catalogo_ord_pl`  
  Lista os objetos da planta de ordenamento que possuem geometria poligonal.
- `catalogo_cond_pt`  
  Lista os objetos da planta de condicionantes que possuem geometria pontual.
- `catalogo_cond_ln`  
  Lista os objetos da planta de condicionantes que possuem geometria linear.
- `catalogo_cond_pl`  
  Lista os objetos da planta de condicionantes que possuem geometria poligonal.

## Triggers de Cálculo Automático

- **Áreas (`area_m2`)**: calculadas automaticamente nas tabelas com geometrias poligonais.
- **Comprimentos (`comp_m`)**: calculados automaticamente nas tabelas com geometrias lineares.
- **Atualização automática** em caso de alteração da geometria.

## Observações Técnicas

- **Codificação:** UTF-8.
- **UUIDs:** gerados automaticamente nas tabelas geométricas.
- **Área:** armazenada em **m²**.
- **Comprimento:** armazenado em **metros**.

Algumas funcionalidades (como colunas `GENERATED ALWAYS`) requerem **SQLite ≥ 3.31**.
