**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 23/11/2017 | 1.0 | Introdução | Ronyell Henrique |
| 23/11/2017 | 2.0 | Empacotamento | Ronyell Henrique |

## 1. Introdução
<p align="justify"> O objetivo da reutilização de código é evitar o trabalho repetitivo com o intuito de maximizar a produtividade. Portanto, a reutilização visa reaproveitar código já existente diminuindo o desperdício de tempo. No Django o empacotamento é feito usando o processo descrito abaixo.</p>

## 2. Arquivos
<p align="justify">No Django o empacotamento de aplicações reutilizaveis envolve alguns arquivos de configuração que são obrigatórios:</p>

* README.rst
* LICENSE
* setup.py
* MANIFEST.in

### 2.1 README.rst
<p align="justify">Esse arquivo descreve o objetivo da aplicação reutilizável e como ela pode ser utilizada, passo a passo.</p>

```
    ====
    Nome da aplicação
    ====

    Descrição da aplicação reutilizável

    Como utilizar a aplicação
    ----------------------------

    1. Forma de importar a aplicação
      INSTALED_APPS = [
        ...
        'aplicação'
      ]

    2. Forma de acessar a aplicação via url (Caso seja necessário)

      url(r'.^aplicação/', include('aplicação.urls')),

    3. Aplicando as migrações `python3 manage.py migrate`.

    4. Visualizar a estrutura da modelo no admin http://127.0.0.1:8000/admin/
        (é necessário ativar o Admin).

    5. Visitar http://127.0.0.1:8000/aplicação/ para visualizar a aplicação importada.
```

### 2.2 LICENSE
<p align="justify">A licença é a escolha do mantenedor do <i>software</i>, mas é obrigatório para que este possa ser distribuído.</p>

### 2.3 setup.py
<p align="justify">É o arquivo que, de fato, realiza a configuração para construir e instalar a aplicação. Ele define o nome do app, a versão as dependências necessárias e algumas outras definições técnicas.</p>

```
from pip.req import parse_requirements
import os
from setuptools import find_packages, setup

with open(os.path.join(os.path.dirname(__file__), 'README.rst')) as readme:
    README = readme.read()

# allow setup.py to be run from any path
os.chdir(os.path.normpath(os.path.join(os.path.abspath(__file__), os.pardir)))

# parse_requirements() returns generator of pip.req.InstallRequirement objects
install_reqs = parse_requirements('requirements.txt', session='hack')

# reqs is a list of requirement
# e.g. ['django==1.5.1', 'mezzanine==1.4.6']
requires = [str(ir.req) for ir in install_reqs]


setup(
    name='Embeleza-Mais',
    version='0.1',
    packages=find_packages(),
    include_package_data=True,
    license='BSD License',  # example license
    description='A simple Django app to conduct Web-based polls.',
    long_description=README,
    url='https://www.example.com/',
    author='Your Name',
    author_email='yourname@example.com',
    install_requires=requires,
    classifiers=[
        'Environment :: Web Environment',
        'Framework :: Django',
        'Framework :: Django :: X.Y',  # replace "X.Y" as appropriate
        'Intended Audience :: Developers',
        'License :: OSI Approved :: BSD License',  # example license
        'Operating System :: OS Independent',
        'Programming Language :: Python',
        # Replace these appropriately if you are stuck on Python 2.
        'Programming Language :: Python :: 3',
        'Programming Language :: Python :: 3.4',
        'Programming Language :: Python :: 3.5',
        'Topic :: Internet :: WWW/HTTP',
        'Topic :: Internet :: WWW/HTTP :: Dynamic Content',
    ],
)
```

### 2.4 MANIFEST.in
<p align="justify">Apenas módulos e pacotes Python são inseridos no empacotamento, caso seja necessário a adição de arquivos com outras extensões devem ser incluidos nesse arquivo.</p>

```
  include requirements.txt
  include requirements-dev.txt
  recursive-include aplicacao/templates *
```

## 3. Empacotamento

### 3.1 Gerando o Pacote
<p align="justify">Para empacotar a aplicação é necessário executar o seguinte comando:</p>

```
python3 setup.py sdist
```

<p align="justify">Esse comando cria um diretório chamado dist e cria seu novo pacote.</p>


### 3.2 Utilizando o Pacote

<p align="justify">Para instalar o pacote utilize esse comando:</p>

```
pip install --user aplicacao/dist/aplicacao-0.1.tar.gz
```

<p align="justify">Para desinstalar o pacote utilize esse comando:</p>

```
pip uninstall aplicacao
```

## 4. Distribuição no PyPI
<p align="justify"> PyPI(Python Package Index) é um local de distribuição de pacotes voltado para aplicações python. Quem gerência esses pacotes é o pip.</p>

<p align="justify">Dependências necessárias para enviar para o PyPI:</p>

 * twine. Comando: ```pip install twine```

<p align="justify">Comando para empacotar o projeto:</p>

``` python3 setup.py bdist_wheel ```

<p align="justify">Comando para registrar no PyPI:</p>

``` twine upload dist/* ```

<p align="justify">Após isso é necessário logar-se ou criar uma conta no PyPI.</p>

## 5. Referências
> <p align="justify">Django. Tutorial avançado: Como escrever aplicações reutilizáveis. Disponível em: < https://docs.djangoproject.com/pt-br/1.11/intro/reusable-apps/ > Acesso em: 30 de outubro de 2017</p>

> <p align="justify">MASSENZIO,Marco. How to publish your own Python Package on PyPi < https://medium.freecodecamp.org/how-to-publish-a-pyton-package-on-pypi-a89e9522ce24 > Acesso em: 25 de novembro de 2017</p>
