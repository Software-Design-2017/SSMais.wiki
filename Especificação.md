**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 29/10/2017 | 1.0 | Introdução | João Paulo |
| 29/10/2017 | 2.0 | Posicionamento | João Paulo |
| 29/10/2017 | 3.0 | Envolvidos | João Paulo |
| 29/10/2017 | 4.0 | Visão Geral do Produto(5.1) | João Paulo |
| 29/10/2017 | 5.0 | Descrição do Usuário | Igor Gabriel e João Paulo |
| 29/10/2017 | 6.0 | Recursos do Produto | Ronyell Henrique |
| 29/10/2017 | 7.0 | Justificativa | Thiago Nogueira |
| 29/10/2017 | 8.0 | Níveis de Reutilização | Thiago Nogueira |
| 29/10/2017 | 8.0 | Core | Marcelo Augusto |

# Índice
[1. Introdução](#1-introdução)    
[2. Tipo do Framework](#2-tipo-do-framework)    
&nbsp;&nbsp;[2.1. Justificativa](#21-justificativa)   
[3. Spots](#3-spots)   
&nbsp;&nbsp;[3.1. Hot Spots](#31-hot-spots)   
&nbsp;&nbsp;[3.2. Frozen Spots](#32-frozen-spots)   
[4. Core](#4-core)   
[5. Níveis de Reutilização](#5-níveis-de-reutilização)     

# **1. Introdução**

<p align = "justify">Para esta fase do projeto iremos desenvolver um framework de gerenciamento e agendamentos de serviços.</p>
<p align = "justify">Consideramos a realização do mesmo interessante pois esta funcionalidade está presente em diversas aplicações como por exemplo, em aplicações de clínicas de saúde. Além disso, essa funcionalidade está presente em nosso projeto da primeira fase da disciplina, o que demonstra a sua utilidade em diversas aplicações.</p>
<p align = "justify">Como será realizada a sua construção e as principais características arquiteturais do mesmo será representada nos tópicos a seguir.</p>

# **2. Tipo do Framework**

<p align = "justify">Foi definido, pelos integrantes, que framework desenvolvido será do tipo Caixa Cinza, que é um híbrido entre o tipo caixa branca e o caixa preta.</p>

<p align = "justify">O framework caixa branca possui sua reutilização provida por pontos flexíveis, normalmente, usando o conceito de herança e alguns padrões de projeto específicos. Este tipo de framework possui sua orientação a hot spots.</p>

<p align = "justify">Os recursos existentes em um framework caixa-branca são reutilizados e estendidos a partir de: herança de classes do framework e sobrecarga (overriding) de métodos "hook" pré-definidos. Métodos "hook" são definidos em interfaces ou classes abstratas e devem necessariamente ser implementados por uma aplicação. Os padrões de projeto (design patterns) utilizados são o Command, o Observer e o Template Method [Gamma 94].</p>

<p align = "justify">Já um framework de caixa preta tem sua reutilização provida por composição, sendo menos flexível. Estes são baseados em componentes de software. A extensão da arquitetura é feita a partir de interfaces definidas para componentes. Os recursos existentes são reutilizados e estendidos por meio de: definição de um componente adequado a uma interface específica e integração de componentes em um framework que utiliza padrões de projeto como o Strategy [Gamma 94]. Normalmente a utilização do mesmo é provida por composição.</p>

<p align = "justify">Logo, o framework de caixa cinza é um misto entre os dois. Tendo sua reutilização provida por meio de hot spots e de composições.</p>

  ### **2.1. Justificativa**

<p align = "justify">A equipe optou por realizar um framework do tipo caixa cinza por permitir uma flexibilidade em seu uso mantendo uma certa rigidez que é necessária em algumas partes do framework.</p>

<p align = "justify">A equipe se reuniu e fez um levantamento de aplicativos mais utilizados, tanto em plataformas mobile, quanto em plataformas web e notou que muitos deles possuíam uma característica em comum, possuíam serviços relacionados a busca e agendamento. Os sistemas que foram identificados que possuíam as essas características foram o <i>Uber</i>, <i>Airbnb</i> e Trivago. Vendo um potencial mercado que utilizaria o <i>framework</i> para busca e agendamento o grupo decidiu realizar o segundo trabalho nesta área.</p>

<p align = "justify"> Um outro aspecto que auxiliou na escolha do tema para o <i>framework</i> foi a experiência dos membros da equipe com as matérias da faculdade. Nos diversos projetos que foram realizados ou estão sendo realizados nas demais matérias foi levantado que em sua maioria teriam a funcionalidade de busca e agendamento.
 Alguns projetos como o Coda Mais, Embeleza Mais, Merenda Mais e Receituário Médico seriam beneficiados caso houvesse um <i>framework</i> para implementar está funcionalidade.</p>

<p align = "justify">Considerando os possíveis locais de sua utilização, torna-se necessária a capacidade de adaptação para a realidade da aplicação que está sendo desenvolvida.Pois por exemplo, o agendamento de um determinado serviço médico ocorre de maneira diferente de um agendamento de um serviço de beleza.Mas mesmo assim algumas coisas não mudam no agendamento, tendo funções iguais, o que torna necessário que haja a rigidez.
</p>

# **3. Spots**

  ### **3.1. Hot Spots**

<p align = "justify">Os hot spots representam as partes do framework que são específicas dos sistemas individuais, sendo projetadas para serem genéricas e cabendo as aplicações que utilizam o framework adaptá-las às necessidades da aplicação.</p>

<p align = "justify">Os hot spots identificados em nosso framework podem ser visualizados no diagrama de classes.Os mesmos estão representados na cor vermelha.</p>

  ### **3.2. Frozen Spots**

<p align = "justify">Já os frozen spots definem uma arquitetura geral, definindo o comportamento dos componentes básicos bem como os relacionamentos entre eles. Estes permanecem físicos no <i>framework</i>, e também são conhecidos como core.</p>

<p align = "justify">Os frozen spots identificados em nosso <i>framework</i> podem ser visualizados no diagrama de classes. Os mesmos estão representados na cor azul.</p>


# **4. Core**

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/core.png)

<p align = "justify">Logo acima podemos ver um exemplo de <i>framework</i> caixa preta, sendo ele um <i>framework</i> que provê reutilização através de serviços.</p>

<p align = "justify">Esse <i>framework</i> permite permite uma variabilidade nas aplicações através de uma combinação, conforme demanda, para os serviços necessários.</p>

<p align = "justify">Ele pode ser implementado utilizando o padrão de projeto <i>Strategy</i>, onde as estratégias já estão prontas, bastando consumi-las da forma como estão. Essa parte se faz necessária no nosso <i>framework</i> principalmente no agendamento de serviços onde já se existe um <i>Strategy</i> aplicado.</p>

<p align = "justify">O Strategy foi identificado na parte core do projeto (frozen spot), onde as implementações das estratégias de escalonamento dos serviços providos por um determinado fornecedor podem ser feitas de forma geral, não especificando o tempo alocado por um determinado recurso, ou de forma específica, utilizando um determinado recurso e escalonando a reserva em um tempo específico.</i>

# **5. Níveis de Reutilização**

 * <p align = "justify">Linhas ou famílias de produto</p>
   <p align = "justify">A linha de produtos está relacionada a uma solução em comum para resolver um problema de aplicações com um domínio diferente, permitindo a customização para os casos específicos.Esse caso se encaixa perfeitamente no que foi proposto pela equipe.</p>

 * <p align = "justify">Componentes</p>
   <p align = "justify">Os componentes são utilizados na aplicação por trazerem uma maior modularização.Permitindo a existência de módulos com foco em preocupações mais específicas.</p>

 * <p align = "justify">Serviços</p>
   <p align = "justify">A comunicação interna é realizada por meio de requisições a todo o momento, utilizando-se da ideia de serviços.</p>


