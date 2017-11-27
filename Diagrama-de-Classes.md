**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 23/10/2017 | 1.0 | Versão inicial do diagrama de classes | Ronyell Henrique |
| 23/10/2017 | 2.0 | Versão proposta do diagrama de classes | Allan Nobre |
| 23/10/2017 | 3.0 | Padrões de Projeto | Ronyell Henrique |
| 27/10/2017 | 4.0 | Segunda versão do Diagrama de Classes | João Paulo e Ronyell Henrique |

## Diagrama de Classes 

### Versão 1 do Diagrama de Classes

![](https://i.imgur.com/jessYgd.jpg)

### Versão 2 do Diagrama de Classes

[[images/class_diagram_v2.png]]

## Padrões de Projeto

### Decorator

<p align="justify">O padrão de projeto <i>Decorator</i> é um padrão que visa a personalização ou a adição de funcionalidades em tempo de execução, dessa maneira, ele permite adicionar comportamentos a diferentes objetos em tempo de execução. O <i>decorator</i> será utilizado para busca de serviços que serão feitas pelo cliente.</p>

**Onde foi encontrado:**
<p align="justify">O <i>Decorator</i> foi encontrado no <i>framework</i> como ponto de extensão necessário, onde o caso base é acoplado da melhor forma para o cliente. Por exemplo, a pesquisa base poderia ser o nome do produto, os <i>decorators</i> são anexados ao <i>SearchDecorator</i> para anexar funcionalidades em tempo de execução, como anexação de uma pesquisa baseada no tamanho. No <i>framework</i> esse padrão representa pontos de extensão (<i>hotspot</i>) para a adição de pesquisas personalizadas.</p>

### Strategy

<p align="justify">O <i>Strategy</i> é um padrão de projeto utilizado para intercambiar algoritmos, independentemente dos clientes que os utilizam. A utilização do <i>Strategy</i> se deu a partir da necessidade de estratégias diferentes para execução de uma determinada tarefa, que são baseadas em elementos distintos, mas que no geral fazem o mesmo trabalho, claro que com resultados, geralmente, diferentes.</p>

> <p align="justify">Frameworks caixa-preta são baseados em componentes de software. A extensão da arquitetura é feita a partir de interfaces definidas para componentes. Os recursos existentes são reutilizados e estendidos por meio de: definição de um componente adequado a uma interface específica e integração de componentes em um framework que utiliza padrões de projeto como o Strategy (Gamma 94).</p>

**Onde foi encontrado:**
<p align="justify">O <i>Strategy</i> foi identificado na parte <i>core</i> do projeto (<i>frozen spot</i>), onde as implementações das estratégias de escalonamento dos serviços providos por um determinado fornecedor podem ser feitas de forma geral, não especificando o tempo alocado por um determinado recurso, ou de forma específica, utilizando um determinado recurso e escalonando a reserva em um tempo específico.</p>

### Composite

<p align="justify"> Assim como no projeto I existiu a necessidade da utilização do <i>composite</i> no projeto de  <i>framework</i> também observou-se a necessidade. Como o <i>framework</i> Django tem sua implementação de <i>models</i>, mapeando-as para tabelas relacionais no banco de dados, não foi possível utilizar o purismo do <i>composite</i>. Além disso, existem alguns métodos padrões já implementados pelas <i>models</i> no Django, como o save, o updade e o delete, é possível sobrescrevê-las, e em alguns casos isso foi necessário, mas no <i>composite</i> não se fez necessário.</p>

**Onde foi encontrado:**
<p align="justify">A implementação está relacionada as <i>models</i> de Serviços. Observou-se a necessidade de um hierarquia de serviços onde um desses detém uma coleção de outros serviços. Dessa forma foram criadas as <i>models</i> <i>Service</i> e o serviço <i>Combo</i>, onde este contém uma coleção dos outros serviços e, também, é extensão de <i>Service</i> . Portanto, a partir desse contexto foi usado o <i>composite</i>. No <i>framework</i> esse padrão representa pontos de extensão(<i>hotspot</i>) para a adição de serviços específicos.</p>


## Referências
> <p align="justify">UniCamp. Framework Baseado em Componentes. Disponível em:< http://www.dca.fee.unicamp.br/projects/sapiens/Reports/ExplorAnot2/componentFramework.htm > Acesso em: 29 de Outubro de 2017</p>