# SSMais
O SSMais é um aplicativo do Django que visa realizar o gerenciamento de reservas de um serviço na Web.
O objetivo principal deste aplicativo é permitir a reutilização de recursos que geralmente são usados no software de agendamento, como o próprio agendamento, pesquisa e registro de serviços.

# Como utilizar:

1. Instalando a aplicação: 

``` pip install ssmais ```

2. Adicionando "ssmais" para o seu INSTALLED_APPS configurando-se assim::

    INSTALLED_APPS = [
        ...
        'ssmais.search_scheduling',
    ]


3. Run `python3 manage.py migrate` para aplicar as migrações do ssmais.

4. Inicie o servidor de desenvolvimento e entre em http://127.0.0.1:8000/admin/
   para ciar o ssmais (você precisa ter o admin ativado).
