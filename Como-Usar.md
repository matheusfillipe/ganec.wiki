# Instruções Básicas

# Table of contents
1. [Introdução](#introduction)
2. [Cadastro](#cadastro)
    1. [Alunos](#alunos1)
    2. [Escolas](#escolas1)
3. [Edição](#editar)
    1. [Alunos](#alunos2)
    2. [Escolas](#escolas2)
4. [Zoneamento](#zonea)
5. [Exportar](#export)

## Introdução <a name="introduction"></a>
Esse programa serve para? ...
Explicar o que é um csv e como abrir no excel e como gerar

[//]: # (Isso é um comentário e abaixo é como adicionar uma imagem que esteja na pasta DOCS)
[//]: # ( Como usar markdown: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

![alt text](https://raw.githubusercontent.com/matheusfillipe/ganec/master/DOCS/main.png)
 



## Cadastro <a name="cadastro"></a>
O que cadastro significa?
Esta opção permite salvar no banco de dados do sistema as informações respectivas aos alunos ou escolas.
Antes de cadastrar algum aluno ou escola, é necessário que uma cidade seja informada e um arquivo de mapa(.osm) seja carregado.
O mapa pode ser baixado aqui:
https://www.openstreetmap.org/export#map=16/-18.9993/-46.3069

Para carregá-lo no programa, vá em:
Opções->Configurações->Escolher arquivo->(escolha o arquivo baixado no link acima)

Para salvar a cidade:
Opções->Configurações->Cidade:

### Alunos <a name="alunos1"></a>
Cadastro->Alunos ou Cadastro->importar csv-> Alunos e o formato do csv

### Escolas <a name="escolas1"></a>
Cadastro->Escolas ou Cadastro->importar csv-> Escolas e o formato do csv

## Edição <a name="editar"></a>
O que Editar significa?
Esta opção permite que as informações de um aluno e/ou escola possam ser alteradas e armazenada.
### Alunos <a name="alunos2"></a>
Cadastro->Aluno-> ..., ou na lista de busca

### Escolas <a name="escolas2"></a>
Cadastro->Escolas-> ...

## Zoneamento <a name="zonea"></a>
Tem que ter o arquivo maps.osm nas Opções->Configurações
Editar->Zonemaneto->Calcular rotas
Preferência em ordem crescente de idade, quando as vagas das escolas enchem pula para outra.
Rotas podem ser consultadas quando se clica no aluno e o checkbox para visualizar rotas alternativas. 
Azul, verde, amarelo, vermelho e outras em preto --> Ordem de distância.

## Exportar <a name="export"></a>
Arquivo-> Exportar Imagem ou csv da busca...
Por exemplo para Exportar todos os alunos de uma escola: Marque o checkbox da escola, todas as séries, Faça a busca, exportar csv. 
