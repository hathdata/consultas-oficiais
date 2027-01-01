# Consultas oficiais por documento: dados abertos

**A inteligência do tempo real direto na sua operação. Toda consulta online, automatizada.**

A plataforma da [Hath Data](https://hathdata.com) hoje:

| Consultas | Prefeituras | Estados |
| --- | --- | --- |
| **21.785+** | **2.580** | **27** |

Até 01/01/2027, a plataforma respondeu 1.155.090 consultas e emitiu 373.485 documentos.

**Este repositório é uma seleção aberta do catálogo, não a cobertura inteira.** Ele reúne parte das consultas feitas em
órgãos oficiais pelo documento da empresa: certidões, situação cadastral, processos e listas oficiais. As cidades com
guia trazem as páginas oficiais (gov.br, jus.br, leg.br) que sustentam cada regra. O catálogo da plataforma está em
[hathdata.com/consultas](https://hathdata.com/consultas).

[Página com busca e filtro](https://hathdata.github.io/consultas-oficiais/) · [Catálogo no site](https://hathdata.com/consultas) · [Guias por cidade](https://hathdata.com/guias)

| Arquivo | O que tem | Registros nesta seleção |
| --- | --- | --- |
| [`dados/consultas.json`](dados/consultas.json) | consulta, órgão, esfera, UFs, dado de entrada, situação e página | 809 |
| [`dados/prefeituras.json`](dados/prefeituras.json) | cidade, UF, documentos, guia, página de API e fontes oficiais | 439 (415 em produção, 26 estados) |
| [`dados/fontes-oficiais.json`](dados/fontes-oficiais.json) | página oficial citada e as guias que a citam | 8.471 |
| [`dados/paginas.json`](dados/paginas.json) | seleção das páginas públicas do hathdata.com: título, tipo, data e consultas atendidas | 3.099 |

**Seleção aberta do catálogo**, por esfera e órgão: [`CATALOGO.md`](CATALOGO.md) e
[página com filtro](https://hathdata.github.io/consultas-oficiais/consultas.html). **Páginas do site** nesta seleção: [https://hathdata.github.io/consultas-oficiais/paginas.html](https://hathdata.github.io/consultas-oficiais/paginas.html).

Atualizado em 01/01/2027, todo dia, a partir de `https://hathdata.com/dados/abertos/`.

## Consultas desta seleção, por esfera

| Esfera | Consultas |
| --- | --- |
| Municipal | 293 |
| Judiciário | 272 |
| Federal | 135 |
| Estadual | 102 |
| Internacional | 7 |

## Páginas desta seleção, por tipo

| Tipo | Páginas |
| --- | --- |
| API de CND por cidade | 1.570 |
| Consulta por órgão | 652 |
| Guia de cidade | 579 |
| Guia e página de produto | 182 |
| CND estadual | 27 |
| Artigo | 25 |
| Integração RD Station CRM | 22 |
| Catálogo de consultas | 20 |
| Solução por público | 13 |
| Integração Omie | 7 |
| Consulta: comarca do TJMG | 1 |
| Home | 1 |

## Prefeituras em produção nesta seleção

A certidão municipal não tem regra nacional: cada prefeitura define o portal, a validade e o que pede. A guia de
cada cidade traz o passo a passo e a norma, com link para a fonte oficial.

| Cidade | UF | Documentos | Guia |
| --- | --- | --- | --- |
| Rio Branco | AC | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-rio-branco) |
| Maceió | AL | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-maceio) |
| Marechal Deodoro | AL | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-marechal-deodoro) |
| Penedo | AL | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-penedo) |
| Coari | AM | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-coari) |
| Iranduba | AM | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-iranduba) |
| Manacapuru | AM | CND e certidão imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-manacapuru) |
| Manaus | AM | Certidão Negativa de Débitos de Tributos Municipais; CND pela Inscrição Municipal (CMC); CND pela Matrícula do IPTU | [guia](https://hathdata.com/certidao-negativa-municipal-manaus) |
| Manicoré | AM | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-manicore) |
| Maués | AM | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-maues) |
| Tefé | AM | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-tefe) |
| Macapá | AP | Emissão de Certidão (CND); Certidão Nada Consta; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-macapa) |
| Santana | AP | Certidão Negativa de Débitos; Autenticidade de Documentos | [guia](https://hathdata.com/certidao-negativa-municipal-santana-ap) |
| Alagoinhas | BA | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-alagoinhas) |
| Barreiras | BA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-barreiras) |
| Bom Jesus da Lapa | BA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-bom-jesus-da-lapa) |
| Brumado | BA | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-brumado) |
| Campo Formoso | BA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-campo-formoso) |
| Casa Nova | BA | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-casa-nova) |
| Cruz das Almas | BA | CND, certidão imobiliária, cadastro mobiliário e mais 6 | [guia](https://hathdata.com/certidao-negativa-municipal-cruz-das-almas) |
| Euclides da Cunha | BA | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-euclides-da-cunha) |
| Feira de Santana | BA | Certidão Negativa de Débitos (empresa); Validação da Certidão de Débitos; Comprovante de Inscrição | [guia](https://hathdata.com/certidao-negativa-municipal-feira-de-santana) |
| Guanambi | BA | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-guanambi) |
| Irecê | BA | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-irece) |
| Itabuna | BA | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itabuna) |
| Itamaraju | BA | CND, cadastro mobiliário, ISS e nota fiscal e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-itamaraju) |
| Itapetinga | BA | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itapetinga) |
| Jacobina | BA | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-jacobina) |
| Jequié | BA | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-jequie) |
| Paulo Afonso | BA | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-paulo-afonso) |
| Salvador | BA | Certidão Negativa de Débitos; NFS-e (Nota Fiscal Eletrônica de Serviços) | [guia](https://hathdata.com/certidao-negativa-municipal-salvador) |
| Santa Luzia | BA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-luzia) |
| Santo Amaro | BA | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-santo-amaro) |
| Santo Antônio de Jesus | BA | CND, certidão imobiliária, cadastro mobiliário e mais 6 | [guia](https://hathdata.com/certidao-negativa-municipal-santo-antonio-de-jesus) |
| Senhor do Bonfim | BA | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-senhor-do-bonfim) |
| Acaraú | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-acarau) |
| Aquiraz | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-aquiraz) |
| Aracati | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-aracati) |
| Barbalha | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-barbalha) |
| Camocim | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-camocim) |
| Canindé | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-caninde) |
| Cascavel | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-cascavel) |
| Crateús | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-crateus) |
| Crato | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-crato) |
| Eusébio | CE | CND | [guia](https://hathdata.com/certidao-negativa-municipal-eusebio) |
| Fortaleza | CE | Certidão Negativa de Débitos; Certidão Negativa de Débitos de IPTU; Certidão Negativa de Débitos de ISS | [guia](https://hathdata.com/certidao-negativa-municipal-fortaleza) |
| Horizonte | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-horizonte) |
| Icó | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-ico) |
| Itapipoca | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itapipoca) |
| Juazeiro do Norte | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-juazeiro-do-norte) |
| Limoeiro do Norte | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-limoeiro-do-norte) |
| Maracanaú | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-maracanau) |
| Maranguape | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-maranguape) |
| Morada Nova | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-morada-nova) |
| Pacajus | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-pacajus) |
| Quixadá | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-quixada) |
| Quixeramobim | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-quixeramobim) |
| Russas | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-russas) |
| Sobral | CE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-sobral) |
| Tianguá | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-tiangua) |
| Trairi | CE | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-trairi) |
| Viçosa do Ceará | CE | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-vicosa-do-ceara) |
| Aracruz | ES | Certidão Negativa de Débitos (CNPJ) | [guia](https://hathdata.com/certidao-negativa-municipal-aracruz) |
| Cariacica | ES | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-cariacica) |
| Colatina | ES | CND, cadastro mobiliário, alvará e licenças e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-colatina) |
| Guarapari | ES | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-guarapari) |
| Serra | ES | Certidão Negativa de Empresa; Certidão Negativa de Imóvel | [guia](https://hathdata.com/certidao-negativa-municipal-serra) |
| São Mateus | ES | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-sao-mateus) |
| Vila Velha | ES | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-vila-velha) |
| Vitória | ES | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-vitoria) |
| Caldas Novas | GO | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-caldas-novas) |
| Catalão | GO | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-catalao) |
| Cristalina | GO | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cristalina) |
| Formosa | GO | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-formosa) |
| Goiânia | GO | Certidão Negativa de Débitos; Comprovante de Pagamento; Certidão Conjunta de Débitos Mobiliários (CAE) | [guia](https://hathdata.com/certidoes-prefeitura-de-goiania) |
| Itumbiara | GO | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-itumbiara) |
| Jataí | GO | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-jatai) |
| Luziânia | GO | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-luziania) |
| Planaltina | GO | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-planaltina) |
| Rio Verde | GO | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-rio-verde) |
| Santo Antônio do Descoberto | GO | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-santo-antonio-do-descoberto) |
| Senador Canedo | GO | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-senador-canedo) |
| Águas Lindas de Goiás | GO | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-aguas-lindas-de-goias) |
| Açailândia | MA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-acailandia) |
| Bacabal | MA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-bacabal) |
| Balsas | MA | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-balsas) |
| Barreirinhas | MA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-barreirinhas) |
| Caxias | MA | Certidão de Débitos Municipais; Validação de Certidão de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-caxias-ma) |
| Codó | MA | Certidão imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-codo) |
| Coroatá | MA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-coroata) |
| Grajaú | MA | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-grajau) |
| Imperatriz | MA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-imperatriz) |
| Paço do Lumiar | MA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-paco-do-lumiar) |
| Santa Luzia | MA | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-santa-luzia) |
| São José de Ribamar | MA | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-sao-jose-de-ribamar) |
| São Luís | MA | Certidão Negativa de Débitos; Certidão do Imóvel (inscrição imobiliária); Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-sao-luis) |
| Timon | MA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-timon) |
| Alfenas | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-alfenas) |
| Barbacena | MG | CND, certidão imobiliária, ISS e nota fiscal e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-barbacena) |
| Belo Horizonte | MG | Certidão Negativa de Débitos; Certidão de Quitação de IPTU e Taxas; Certidão de Quitação de ISS | [guia](https://hathdata.com/certidao-negativa-municipal-belo-horizonte) |
| Betim | MG | Certidão Negativa de Débitos; Certidão de Imóvel por Inscrição; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-betim) |
| Caratinga | MG | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-caratinga) |
| Cataguases | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cataguases) |
| Conselheiro Lafaiete | MG | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-conselheiro-lafaiete) |
| Contagem | MG | Certidão Negativa de Débitos; Certidão Negativa por Cadastro (IPTU ou Mobiliário); Autenticidade da Certidão Negativa | [guia](https://hathdata.com/certidao-negativa-municipal-contagem) |
| Coqueiral | MG | Certidão de Débitos Municipais (CNPJ); Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-coqueiral) |
| Divinópolis | MG | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-divinopolis) |
| Esmeraldas | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-esmeraldas) |
| Extrema | MG | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-extrema) |
| Formiga | MG | CND, certidão imobiliária, ISS e nota fiscal e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-formiga) |
| Ibirité | MG | CND, certidão imobiliária, validação de certidão e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-ibirite) |
| Ipatinga | MG | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-ipatinga) |
| Itabirito | MG | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-itabirito) |
| Itaúna | MG | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-itauna) |
| Manhuaçu | MG | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-manhuacu) |
| Mariana | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-mariana) |
| Montes Claros | MG | Certidão Negativa de Débitos; Certidão Negativa de Débitos do Imóvel; Autenticidade da CND | [guia](https://hathdata.com/certidao-negativa-municipal-montes-claros) |
| Muriaé | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-muriae) |
| Nova Lima | MG | Certidão Plena de Débitos Municipais; CND Imóvel; Autenticidade CND | [guia](https://hathdata.com/certidao-negativa-municipal-nova-lima) |
| Pará de Minas | MG | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-para-de-minas) |
| Passos | MG | CND, ISS e nota fiscal, alvará e licenças e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-passos) |
| Pouso Alegre | MG | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-pouso-alegre) |
| Ribeirão das Neves | MG | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-ribeirao-das-neves) |
| Santana da Vargem | MG | Certidão Negativa de Débitos; CND do Imóvel | [guia](https://hathdata.com/certidao-negativa-municipal-santana-da-vargem) |
| Santana do Paraíso | MG | Certidão Negativa de Débitos (CNPJ); Certidão Negativa de Débitos (Inscrição Econômica); Alvará de Localização e Funcionamento | [guia](https://hathdata.com/certidao-negativa-municipal-santana-do-paraiso) |
| Timóteo | MG | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-timoteo) |
| Três Corações | MG | CND | [guia](https://hathdata.com/certidao-negativa-municipal-tres-coracoes) |
| Três Pontas | MG | Certidão Negativa de Débitos; Autenticidade da CND; Certidão de Débitos do Imóvel | [guia](https://hathdata.com/certidao-negativa-municipal-tres-pontas) |
| Uberaba | MG | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-uberaba) |
| Uberlândia | MG | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-uberlandia) |
| Varginha | MG | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-varginha) |
| Campo Grande | MS | NFS-e (Nota Fiscal Eletrônica de Serviços) | [guia](https://hathdata.com/certidao-negativa-municipal-campo-grande) |
| Corumbá | MS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-corumba) |
| Ponta Porã | MS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-ponta-pora) |
| Três Lagoas | MS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-tres-lagoas) |
| Alta Floresta | MT | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-alta-floresta) |
| Barra do Garças | MT | CND, certidão imobiliária, cadastro mobiliário e mais 6 | [guia](https://hathdata.com/certidao-negativa-municipal-barra-do-garcas) |
| Cuiabá | MT | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-cuiaba) |
| Ipiranga do Norte | MT | Certidão Negativa de Débitos (CNPJ); Certidão de Dados do Econômico; Alvará de Funcionamento | [guia](https://hathdata.com/certidao-negativa-municipal-ipiranga-do-norte) |
| Lucas do Rio Verde | MT | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-lucas-do-rio-verde) |
| Nova Mutum | MT | CND, certidão imobiliária, ITBI e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-nova-mutum) |
| Sinop | MT | CND, certidão imobiliária, ITBI e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-sinop) |
| Tangará da Serra | MT | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-tangara-da-serra) |
| Abaetetuba | PA | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-abaetetuba) |
| Alenquer | PA | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-alenquer) |
| Altamira | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-altamira) |
| Ananindeua | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-ananindeua) |
| Barcarena | PA | Certidão de Débitos de Tributos (CNPJ) | [guia](https://hathdata.com/certidao-negativa-municipal-barcarena) |
| Benevides | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-benevides) |
| Cametá | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cameta) |
| Canaã dos Carajás | PA | Certidão Negativa de Débitos; Autenticidade de Documentos | [guia](https://hathdata.com/certidao-negativa-municipal-canaa-dos-carajas) |
| Dom Eliseu | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-dom-eliseu) |
| Igarapé-Miri | PA | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-igarape-miri) |
| Marituba | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-marituba) |
| Paragominas | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-paragominas) |
| Parauapebas | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-parauapebas) |
| Portel | PA | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-portel) |
| Santa Izabel do Pará | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-izabel-do-para) |
| São Félix do Xingu | PA | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-felix-do-xingu) |
| Bayeux | PB | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-bayeux) |
| Cabedelo | PB | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-cabedelo) |
| Campina Grande | PB | Certidão de Débitos (contribuinte); Certidão de Débitos do Imóvel; Autenticidade de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-campina-grande) |
| João Pessoa | PB | Certidão de Regularidade Fiscal (Pessoa); Validar Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-joao-pessoa) |
| Patos | PB | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-patos) |
| Sousa | PB | CND, certidão imobiliária, ITBI e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-sousa) |
| Abreu e Lima | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-abreu-e-lima) |
| Arcoverde | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-arcoverde) |
| Belo Jardim | PE | CND, certidão imobiliária, ITBI e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-belo-jardim) |
| Bezerros | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-bezerros) |
| Cabo de Santo Agostinho | PE | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-cabo-de-santo-agostinho) |
| Camaragibe | PE | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-camaragibe) |
| Carpina | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-carpina) |
| Caruaru | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-caruaru) |
| Escada | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-escada) |
| Garanhuns | PE | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-garanhuns) |
| Gravatá | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-gravata) |
| Igarassu | PE | Certidão Negativa Mercantil; Validar Certidão Mercantil; Histórico de Certidões Mercantis | [guia](https://hathdata.com/certidao-negativa-municipal-igarassu) |
| Ipojuca | PE | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-ipojuca) |
| Jaboatão dos Guararapes | PE | Certidão imobiliária, cadastro mobiliário, alvará e licenças e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-jaboatao-dos-guararapes) |
| Limoeiro | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-limoeiro) |
| Moreno | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-moreno) |
| Olinda | PE | CND, certidão imobiliária, ITBI e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-olinda) |
| Ouricuri | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-ouricuri) |
| Palmares | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-palmares) |
| Parnamirim | PE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-parnamirim) |
| Paudalho | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-paudalho) |
| Paulista | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-paulista) |
| Pesqueira | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-pesqueira) |
| Recife | PE | Certidão Negativa de Débitos; CPOM; NFS-e (Nota Fiscal Eletrônica de Serviços) | [guia](https://hathdata.com/certidoes-prefeitura-do-recife) |
| Salgueiro | PE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-salgueiro) |
| Santa Cruz do Capibaribe | PE | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-cruz-do-capibaribe) |
| Serra Talhada | PE | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-serra-talhada) |
| Surubim | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-surubim) |
| São Lourenço da Mata | PE | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-lourenco-da-mata) |
| Vitória de Santo Antão | PE | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-vitoria-de-santo-antao) |
| Picos | PI | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-picos) |
| Teresina | PI | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-teresina) |
| Almirante Tamandaré | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-almirante-tamandare) |
| Apucarana | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-apucarana) |
| Arapongas | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-arapongas) |
| Araucária | PR | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-araucaria) |
| Campo Largo | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-campo-largo) |
| Campo Mourão | PR | CND, certidão imobiliária, ITBI e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-campo-mourao) |
| Cascavel | PR | Certidão Negativa de Débitos; Certidão Negativa de Débitos do Imóvel; Certidão Negativa de Débitos do Cadastro Econômico | [guia](https://hathdata.com/certidao-negativa-municipal-cascavel) |
| Castro | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-castro) |
| Cianorte | PR | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-cianorte) |
| Colombo | PR | Certidão Negativa de Débitos; Certidão Negativa de Débitos do Imóvel; Certidão Negativa de Débitos do Cadastro Econômico | [guia](https://hathdata.com/certidao-negativa-municipal-colombo) |
| Curitiba | PR | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-curitiba) |
| Fazenda Rio Grande | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-fazenda-rio-grande) |
| Foz do Iguaçu | PR | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-foz-do-iguacu) |
| Guarapuava | PR | Certidão Negativa de Débitos; Certidão Imobiliária; Autenticidade da CND | [guia](https://hathdata.com/certidao-negativa-municipal-guarapuava) |
| Londrina | PR | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-londrina) |
| Marechal Cândido Rondon | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-marechal-candido-rondon) |
| Maringá | PR | Certidão Negativa de Débitos (Contribuinte); Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-maringa) |
| Medianeira | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-medianeira) |
| Palmas | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-palmas) |
| Paranaguá | PR | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-paranagua) |
| Paranavaí | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-paranavai) |
| Pinhais | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-pinhais) |
| Piraquara | PR | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-piraquara) |
| Ponta Grossa | PR | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-ponta-grossa) |
| Rolândia | PR | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-rolandia) |
| São José dos Pinhais | PR | Certidão Negativa de Débitos; Certidão Socioeconômica; Certidão Imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-sao-jose-dos-pinhais) |
| Telêmaco Borba | PR | Certidão Negativa de Débitos; Certidão de Débito do Imóvel; Certidão de Tributos Mobiliários (Cadastro Econômico) | [guia](https://hathdata.com/certidao-negativa-municipal-telemaco-borba) |
| União da Vitória | PR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-uniao-da-vitoria) |
| Araruama | RJ | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-araruama) |
| Barra Mansa | RJ | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-barra-mansa) |
| Barra do Piraí | RJ | ISS e nota fiscal, extrato de débitos e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-barra-do-pirai) |
| Cachoeiras de Macacu | RJ | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cachoeiras-de-macacu) |
| Campos dos Goytacazes | RJ | Certidão Negativa de Débitos (empresa); CND Imobiliária; Certidão de Quitação de ITBI | [guia](https://hathdata.com/certidao-negativa-municipal-campos-dos-goytacazes) |
| Duque de Caxias | RJ | Certidão Negativa de Débitos (CNPJ) | [guia](https://hathdata.com/certidao-negativa-municipal-duque-de-caxias) |
| Itaguaí | RJ | Certidão Negativa por CNPJ; Verificação de Autenticidade | [guia](https://hathdata.com/certidao-negativa-municipal-itaguai) |
| Itaperuna | RJ | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itaperuna) |
| Japeri | RJ | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-japeri) |
| Nilópolis | RJ | Certidão de Débitos Imobiliária; Veracidade da Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-nilopolis) |
| Niterói | RJ | Certidão de Débitos Municipais; Autenticidade da Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-niteroi) |
| Nova Iguaçu | RJ | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-nova-iguacu) |
| Queimados | RJ | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-queimados) |
| Resende | RJ | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-resende) |
| Rio Claro | RJ | CND | [guia](https://hathdata.com/certidao-negativa-municipal-rio-claro) |
| Rio de Janeiro | RJ | Certidão Negativa de Débitos; NFS-e (Nota Fiscal Eletrônica de Serviços); Certidão de Situação Fiscal do ISS | [guia](https://hathdata.com/certidao-negativa-municipal-rio-de-janeiro) |
| Seropédica | RJ | Certidão Negativa de Débitos; Certidão Negativa de Quitação Fiscal Imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-seropedica) |
| São Gonçalo | RJ | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-goncalo) |
| Teresópolis | RJ | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-teresopolis) |
| Caicó | RN | CND, certidão imobiliária, ITBI e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-caico) |
| Ceará-Mirim | RN | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-ceara-mirim) |
| Extremoz | RN | CND, certidão imobiliária, ITBI e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-extremoz) |
| Macaíba | RN | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-macaiba) |
| Mossoró | RN | CND, certidão imobiliária, cadastro mobiliário e mais 5 | [guia](https://hathdata.com/certidao-negativa-municipal-mossoro) |
| Natal | RN | Certidão de Débitos com a Fazenda Municipal; Certidão do CADIN Municipal; Certidão Imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-natal) |
| Parnamirim | RN | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-parnamirim) |
| Cacoal | RO | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-cacoal) |
| Ji-Paraná | RO | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-ji-parana) |
| Porto Velho | RO | CND, certidão imobiliária, alvará e licenças e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-porto-velho) |
| Rolim de Moura | RO | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-rolim-de-moura) |
| Vilhena | RO | CND, ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-vilhena) |
| Boa Vista | RR | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-boa-vista) |
| Alegrete | RS | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-alegrete) |
| Alvorada | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-alvorada) |
| Bagé | RS | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-bage) |
| Bento Gonçalves | RS | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-bento-goncalves) |
| Cachoeira do Sul | RS | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-cachoeira-do-sul) |
| Camaquã | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-camaqua) |
| Campo Bom | RS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-campo-bom) |
| Capão da Canoa | RS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-capao-da-canoa) |
| Carazinho | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-carazinho) |
| Cruz Alta | RS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cruz-alta) |
| Erechim | RS | CND, cadastro mobiliário, ISS e nota fiscal e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-erechim) |
| Esteio | RS | CND, certidão imobiliária, cadastro mobiliário e mais 4 | [guia](https://hathdata.com/certidao-negativa-municipal-esteio) |
| Farroupilha | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-farroupilha) |
| Gravataí | RS | CND, certidão imobiliária, ITBI e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-gravatai) |
| Guaíba | RS | CND, certidão imobiliária, ITBI e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-guaiba) |
| Ijuí | RS | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-ijui) |
| Montenegro | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-montenegro) |
| Novo Hamburgo | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-novo-hamburgo) |
| Passo Fundo | RS | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-passo-fundo) |
| Pelotas | RS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-pelotas) |
| Porto Alegre | RS | Certidão Negativa de Débitos; Autenticidade da Certidão Geral de Débitos; Comprovante de Inscrição do ISSQN | [guia](https://hathdata.com/certidao-negativa-municipal-porto-alegre) |
| Rio Grande | RS | Certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-rio-grande) |
| Santa Maria | RS | CND, certidão imobiliária, extrato de débitos e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-maria) |
| Santa Rosa | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-rosa) |
| Santo Ângelo | RS | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-santo-angelo) |
| Uruguaiana | RS | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-uruguaiana) |
| Venâncio Aires | RS | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-venancio-aires) |
| Viamão | RS | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-viamao) |
| Araranguá | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-ararangua) |
| Balneário Camboriú | SC | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-balneario-camboriu) |
| Biguaçu | SC | Certidão Negativa de Débitos; Guias de ISS e Alvará | [guia](https://hathdata.com/certidao-negativa-municipal-biguacu) |
| Blumenau | SC | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-blumenau) |
| Brusque | SC | Certidão Negativa de Débitos; Certidão Negativa de Débitos do Imóvel; Autenticidade de Certidão Negativa | [guia](https://hathdata.com/certidao-negativa-municipal-brusque) |
| Camboriú | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-camboriu) |
| Canoinhas | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-canoinhas) |
| Chapecó | SC | Certidão Negativa de Tributos Municipais; Certidão de Débitos de Imóvel; Certidão de Cadastro Mobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-chapeco) |
| Concórdia | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-concordia) |
| Criciúma | SC | Certidão Negativa de Débitos; Validação de Documentos | [guia](https://hathdata.com/certidao-negativa-municipal-criciuma) |
| Florianópolis | SC | Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-florianopolis) |
| Garopaba | SC | Guias de ISS e Alvará; Certidão Negativa de Débitos; Certidão Negativa de Débitos do Imóvel | [guia](https://hathdata.com/certidao-negativa-municipal-garopaba) |
| Gaspar | SC | Certidão Negativa de Débito Geral | [guia](https://hathdata.com/certidao-negativa-municipal-gaspar) |
| Imbituba | SC | Certidão Negativa de Débitos; Autenticidade de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-imbituba) |
| Indaial | SC | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-indaial) |
| Itajaí | SC | Certidão Negativa de Débitos; Consulta Validade CND | [guia](https://hathdata.com/certidao-negativa-municipal-itajai) |
| Itapema | SC | Certidão de Débito | [guia](https://hathdata.com/certidao-negativa-municipal-itapema) |
| Içara | SC | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-icara) |
| Jaraguá do Sul | SC | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-jaragua-do-sul) |
| Joinville | SC | Certidão Negativa de Débitos; Consulta de Débitos (parcelas em aberto e guia) | [guia](https://hathdata.com/certidao-negativa-municipal-joinville) |
| Lages | SC | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-lages) |
| Laguna | SC | Certidão Negativa de Contribuinte; Certidão Negativa de Econômico; Validação de Documentos | [guia](https://hathdata.com/certidao-negativa-municipal-laguna) |
| Navegantes | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-navegantes) |
| Palhoça | SC | Certidão Negativa de Débitos; Guias de IPTU | [guia](https://hathdata.com/certidao-negativa-municipal-palhoca) |
| Praia Grande | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-praia-grande) |
| Rio do Sul | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-rio-do-sul) |
| São Bento do Sul | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-bento-do-sul) |
| São Carlos | SC | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-carlos) |
| São Francisco do Sul | SC | Certidão Negativa de Débitos (CNPJ); Autenticidade de Certidão; Extrato de Débito (login gov.br) | [guia](https://hathdata.com/certidao-negativa-municipal-sao-francisco-do-sul) |
| São José | SC | Certidão Negativa de Débitos; Guias de ISS e Taxas | [guia](https://hathdata.com/certidao-negativa-municipal-sao-jose) |
| Tubarão | SC | CND e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-tubarao) |
| Videira | SC | CND, certidão imobiliária, ITBI e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-videira) |
| Aracaju | SE | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-aracaju) |
| Estância | SE | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-estancia) |
| Lagarto | SE | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-lagarto) |
| Nossa Senhora do Socorro | SE | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-nossa-senhora-do-socorro) |
| São Cristóvão | SE | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-sao-cristovao) |
| Atibaia | SP | Certidão Negativa de Imóvel; Validação de Documentos | [guia](https://hathdata.com/certidao-negativa-municipal-atibaia) |
| Barueri | SP | Certidão de Débitos ISS/Taxas | [guia](https://hathdata.com/certidao-negativa-municipal-barueri) |
| Bauru | SP | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-bauru) |
| Bebedouro | SP | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-bebedouro) |
| Bertioga | SP | Certidão Negativa de Contribuinte; Certidão Negativa de Empresa; Validar Autenticidade | [guia](https://hathdata.com/certidao-negativa-municipal-bertioga) |
| Boituva | SP | Cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-boituva) |
| Botucatu | SP | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-botucatu) |
| Bragança Paulista | SP | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-braganca-paulista) |
| Caieiras | SP | Certidão Negativa de Tributos Mobiliários; Certidão Negativa de Débitos Imobiliário; Autenticidade das Certidões | [guia](https://hathdata.com/certidao-negativa-municipal-caieiras) |
| Campinas | SP | Certidão Negativa de Débitos; CPOM | [guia](https://hathdata.com/certidao-negativa-municipal-campinas) |
| Campo Limpo Paulista | SP | Cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-campo-limpo-paulista) |
| Caraguatatuba | SP | Certidão Devedor; Certidão Imobiliária; Certidão Mobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-caraguatatuba) |
| Catanduva | SP | CND por Inscrição Municipal; CND de Imóvel Urbano | [guia](https://hathdata.com/certidao-negativa-municipal-catanduva) |
| Caçapava | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-cacapava) |
| Cotia | SP | Certidão de Débitos Mobiliária; Ficha do Cadastro Mobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-cotia) |
| Cruzeiro | SP | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-cruzeiro) |
| Cubatão | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-cubatao) |
| Diadema | SP | Certidão de Débitos Contribuinte Geral; Autenticação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-diadema) |
| Embu-Guaçu | SP | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-embu-guacu) |
| Fernandópolis | SP | CND, certidão imobiliária e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-fernandopolis) |
| Ferraz de Vasconcelos | SP | Certidão Negativa do Mobiliário; Certidão Negativa do Imobiliário; Autenticidade das Certidões | [guia](https://hathdata.com/certidao-negativa-municipal-ferraz-de-vasconcelos) |
| Franca | SP | Ficha da Situação Cadastral de Empresa; Rol Nominal Mobiliário; Certidão de Valor Venal | [guia](https://hathdata.com/certidao-negativa-municipal-franca) |
| Guaratinguetá | SP | Certidão imobiliária, extrato de débitos e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-guaratingueta) |
| Guarulhos | SP | Certidão Negativa de Débitos; Certidão de Cadastramento Mobiliário; Comprovante de Inscrição e de Situação Cadastral | [guia](https://hathdata.com/certidao-negativa-municipal-guarulhos) |
| Hortolândia | SP | Certidão Negativa de Débitos; Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-hortolandia) |
| Ibiúna | SP | Certidão Negativa de ISS; Certidão Negativa de IPTU; Autenticidade | [guia](https://hathdata.com/certidao-negativa-municipal-ibiuna) |
| Indaiatuba | SP | Certidão de Valor Venal; Certidão Negativa de Débitos; Certidão de Débitos Imobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-indaiatuba) |
| Itapevi | SP | Certidão Negativa da Empresa; Certidão Negativa de Imóvel; Consultar Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itapevi) |
| Itapira | SP | Certidão imobiliária, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itapira) |
| Itaquaquecetuba | SP | Certidão Negativa da Empresa; Certidão Negativa de Imóvel; Certidão de Valor Venal | [guia](https://hathdata.com/certidao-negativa-municipal-itaquaquecetuba) |
| Itu | SP | Certidão Negativa de Débitos; Certidão por Cadastro (mobiliário ou imobiliário); Validação de Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-itu) |
| Jacareí | SP | Certidão de Débitos Mobiliários; Veracidade da Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-jacarei) |
| Jandira | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-jandira) |
| Jaú | SP | CND, certidão imobiliária, cadastro mobiliário e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-jau) |
| Jundiaí | SP | Certidão Negativa de Débitos Municipais (CNPJ); Certidão Negativa de Débitos Mobiliários (ISSQN/Alvará/Multa); Certidão de Contribuinte Mobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-jundiai) |
| Limeira | SP | Certidão Negativa de Débitos Mobiliários; Validação de Documentos Emitidos | [guia](https://hathdata.com/certidao-negativa-municipal-limeira) |
| Mairiporã | SP | Certidão imobiliária, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-mairipora) |
| Mauá | SP | Certidão Negativa Débito Geral; Certidão Negativa Mobiliário; Certidão Negativa do Imóvel | [guia](https://hathdata.com/certidao-negativa-municipal-maua) |
| Mococa | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-mococa) |
| Mogi das Cruzes | SP | Certidão Negativa de Empresa; Certidão Negativa de Imóvel; Validar Autenticidade | [guia](https://hathdata.com/certidao-negativa-municipal-mogi-das-cruzes) |
| Osasco | SP | Cadastro Mobiliário de Contribuinte (CMC); Certidão de Tributos Municipais pela Inscrição; Certidão de Não-Inscrição | [guia](https://hathdata.com/certidao-negativa-municipal-osasco) |
| Paulínia | SP | CND, cadastro mobiliário, extrato de débitos e mais 1 | [guia](https://hathdata.com/certidao-negativa-municipal-paulinia) |
| Pindamonhangaba | SP | CND, certidão imobiliária, cadastro mobiliário e mais 3 | [guia](https://hathdata.com/certidao-negativa-municipal-pindamonhangaba) |
| Poá | SP | Certidão Negativa de Tributos Mobiliários; Autenticidade das Certidões | [guia](https://hathdata.com/certidao-negativa-municipal-poa) |
| Praia Grande | SP | Certidão de Débitos Mobiliários; Autenticidade das Certidões | [guia](https://hathdata.com/certidao-negativa-municipal-praia-grande) |
| Registro | SP | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-registro) |
| Ribeirão Preto | SP | Certidão de Situação Cadastral; Pesquisa de Certidões; Certidão Negativa de Débitos | [guia](https://hathdata.com/certidao-negativa-municipal-ribeirao-preto) |
| Rio Claro | SP | Certidão Negativa de Débitos Mobiliários; Certidão Negativa de Imóvel; Validar Certidão | [guia](https://hathdata.com/certidao-negativa-municipal-rio-claro) |
| Santa Bárbara d'Oeste | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-santa-barbara-d-oeste) |
| Santana de Parnaíba | SP | Certidão do Cadastro Mobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-santana-de-parnaiba) |
| Santo André | SP | Certidão de Regularidade Fiscal Mobiliária e Imobiliária; Certidão de Cadastro Mobiliário; Certidão de Débitos, Cadastro (pelo documento) | [guia](https://hathdata.com/certidao-negativa-municipal-santo-andre) |
| Santos | SP | Certidão de Inexistência de Firma; Certidão de Tributos Mobiliários; Certidão de Existência de Firma | [guia](https://hathdata.com/certidao-negativa-municipal-santos) |
| Sumaré | SP | CND, certidão imobiliária, cadastro mobiliário e mais 2 | [guia](https://hathdata.com/certidao-negativa-municipal-sumare) |
| Suzano | SP | Certidão de Débito; Certidão de Débito por Mobiliário | [guia](https://hathdata.com/certidao-negativa-municipal-suzano) |
| São Bernardo do Campo | SP | Certidão Negativa de Débitos; Certidão Negativa Imobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-sao-bernardo-do-campo) |
| São Caetano do Sul | SP | Certidão Negativa da Empresa; Certidão Negativa de Imóvel; Certidão de Valor Venal | [guia](https://hathdata.com/certidao-negativa-municipal-sao-caetano-do-sul) |
| São Paulo | SP | Dívida Ativa (CCM); AIT; AIT (Últimos 36 meses) | [guia](https://hathdata.com/certidao-negativa-municipal-sao-paulo) |
| São Roque | SP | CND, cadastro mobiliário e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-sao-roque) |
| Taboão da Serra | SP | Certidão Negativa do Mobiliário; Autenticidade das Certidões | [guia](https://hathdata.com/certidao-negativa-municipal-taboao-da-serra) |
| Taubaté | SP | Certidão de Débitos do Devedor; Certidão Imobiliária; Certidão Mobiliária | [guia](https://hathdata.com/certidao-negativa-municipal-taubate) |
| Araguaína | TO | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-araguaina) |
| Gurupi | TO | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-gurupi) |
| Palmas | TO | Certidão de Situação Fiscal; Certidão de Lançamento do Imóvel; Certidão de Decadência | [guia](https://hathdata.com/certidao-negativa-municipal-palmas) |
| Porto Nacional | TO | ISS e nota fiscal e validação de certidão | [guia](https://hathdata.com/certidao-negativa-municipal-porto-nacional) |

A seleção com as cidades sob demanda está em [`dados/prefeituras.json`](dados/prefeituras.json) e na
[página do projeto](https://hathdata.github.io/consultas-oficiais/).

## Como usar

```bash
curl -s https://hathdata.com/dados/abertos/prefeituras.json | jq '.prefeituras[] | select(.uf == "MG") | .cidade'
```

```python
import pandas as pd, requests
dados = requests.get("https://hathdata.com/dados/abertos/consultas.json").json()
df = pd.DataFrame(dados["consultas"])
df.groupby("esfera").size()
```

## Regras dos dados

- É uma seleção: os registros daqui não medem a cobertura da plataforma.
- Só consultas feitas pelo **CNPJ** ou pela inscrição da empresa.
- Fonte só de domínio **oficial** (gov.br, jus.br, leg.br, mp.br). Nada de blog, fórum ou concorrente.
- Nenhum dado de contribuinte: a lista descreve as consultas, não o resultado delas.
- "Em produção" quer dizer que a consulta já roda no catálogo da Hath; "sob demanda" entra por mapeamento.

## Licença e citação

Dados sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR). Pode usar, inclusive comercialmente,
citando a fonte com link:

> Fonte: Hath Data, Consultas oficiais por documento (https://hathdata.com).

Há um [`CITATION.cff`](CITATION.cff) para gerar a citação pelo próprio GitHub.

## Sobre a Hath Data

A [Hath Data](https://hathdata.com) automatiza consultas em órgãos oficiais e entrega o PDF e os dados no ERP, no CRM ou por API,
com monitoramento. [Consultas](https://hathdata.com/consultas) · [API de CND](https://hathdata.com/api-cnd) ·
[Guias](https://hathdata.com/guias) · [LinkedIn](https://www.linkedin.com/company/hath-data/)
