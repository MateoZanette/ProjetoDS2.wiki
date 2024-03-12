## Membros:
* Anshu Li 10417673
* Mariana Okamoto 10418069
* Mateo Zanette 10417980
* Karina Jin Ah Kim 10418282


# TG1
## Cenário de negócio, concepção do sistema e modelo de caso de uso 

Cenário de negócio / Concepção: 
### 1. O problema ou oportunidade percebida;
 Oportunidade de disponibilizar uma plataforma que reúne informações de diversas competições.
### 2. A razão ou justificativa para esta demanda; 
 O motivo para essa demanda é a busca por um meio que facilite a experiência para o organizador e para o participante.
### 3. A descrição sucinta do produto de software que será produzido; 
 Um sistema que permite a divulgação dos dados de eventos, como descrição, forma de inscrição, data e local. O sistema também comunica para os usuários possíveis atualizações e novos torneios. 
### 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto; 
 Os clientes são as pessoas que querem organizar os eventos e os usuários são as pessoas que querem participar desses eventos.
### 5. Identifique os principais critérios de qualidade para o produto.
 Organização e clareza das informações.

## Modelo de caso de uso:
### 1. Identificar casos de uso de negócio por ator (cumprir metas do usuário); 
*  Atores: Organizador; Usuário.
*  Organizador(Ator Pai): Logar no Sistema; Criar Torneio; Editar Torneio; Fechar Torneio. 
*  Usuário(Ator Filho): Logar no Sistema; Realizar Inscrição; Acompanhar Torneios.
### 2. Descrever os casos de uso de forma resumida; 
*  Logar no Sistema: Realiza o login no sistema(nome/ telefone/ email), para obter acesso à seus eventos e/ou inscrições
*  Criar Torneio: Cria um novo torneio, classificado por data, local e categoria. Também apresenta um texto descritivo.
*  Editar Torneio: Edita as informações do torneio escolhido.
*  Fechar Torneio: Marca o evento como encerrado, tirando-o da visualização de eventos disponíveis.
*  Realizar Inscrição: Realiza a inscrição no evento escolhido (dados pessoais, tipos de torneios)
*  Acompanhar Torneios: Permite acompanhar os torneios em andamento dos quais está inscrito.
### 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa; 
* Pré Condição: O organizador precisa estar logado.
* Fluxo Principal:
* O organizador cria um novo torneio.
* O sistema pede para selecionar a categoria
* O organizador escolhe a categoria do torneio.
* O sistema cria esse torneio e pede para adicionar as informações sobre o torneio
* O organizador adiciona a descrição, es
colhe o local do torneio, escolhe as datas e horários do torneio.(Um dia ou vários dias, período de tempo） e outras informações relativas ao torneio.）
* O sistema pede a confirmação do usuário.
* O organizador confirma a criação do torneio.
* O sistema grava os dados e exibe o torneio como “aberto” para a visualização dos usuários.
* O sistema encerra o caso de uso

### 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1. 
![Sistema_de_Torneios](https://github.com/LimitForm1/ProjetoDS2/assets/126169000/024807df-fd39-4884-9776-f7d35a816c73)

