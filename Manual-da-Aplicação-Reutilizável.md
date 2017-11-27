# SSMais
O SSMais é um aplicativo do Django que visa realizar o gerenciamento de reservas de um serviço na Web.
O objetivo principal deste aplicativo é permitir a reutilização de recursos que geralmente são usados no software de agendamento, como o próprio agendamento, pesquisa e registro de serviços.

# Como utilizar

1. Instalando a aplicação:  ``` pip install ssmais ```

2. Adicionando "ssmais" para o seu INSTALLED_APPS configurando-se assim::

    INSTALLED_APPS = [
        ...
        'ssmais.search_scheduling',
    ]


3. Run `python3 manage.py migrate` para aplicar as migrações do ssmais.

4. Inicie o servidor de desenvolvimento e entre em http://127.0.0.1:8000/admin/
   para ciar o ssmais (você precisa ter o admin ativado).

# Importando classes ao código cliente
<p align="justify">É possível utilizar grande parte das classes sem a necessidade de estendê-las, no entanto em alguns casos é necessário que isso seja realizado. Grande parte das classes já estão implementadas de forma a facilitar o desenvolvimento, portanto, não é necessário estendê-las.</p> 

* Para importar *models* utilize o seguinte trecho de código:
```
from ssmais.search_scheduling.models import Class
``` 

* Para importar *views* utilize o seguinte trecho de código:
```
from ssmais.search_scheduling.views import Class
``` 

* Para importar *forms* utilize o seguinte trecho de código:
```
from ssmais.search_scheduling.forms import Class
``` 

# PyPI
A versão mais estável do pacote se encontra em : [https://pypi.python.org/pypi/ssmais](https://pypi.python.org/pypi/ssmais)