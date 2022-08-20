# Bem-Vindo a documentação de Padrão de Commits e Fluxo de Trabalho

Essa documentação tem como intuito lhe orientar sobre o fluxo de trabalho que iremos seguir e também falarmos um pouco sobre o padrão de commits adtoado.

### Antes de começarmos, segue referências sobre:
> *O **Gitflow** é um modelo alternativo de ramificação do Git que consiste no uso de ramificações de recursos e várias ramificações primárias.  (fonte: [https://www.atlassian.com/br/git/tutorials/comparing-workflows/gitflow-workflow](https://www.atlassian.com/br/git/tutorials/comparing-workflows/gitflow-workflow))*
>

## Sobre o Fluxo de Trabalho

Muitas empresas costumam utilizar o fluxo de trabalho Gitflow e nós também vamos. A proposta é que a equipe consiga atuar em suas demandas de tal forma que não ocorra conflitos entre as mesmas.

De forma resumida, a branch **main** é a nossa branch de produção enquanto a **develop** é a que está em processo de desenvolvimento. Mas para que cada um consiga andar com as suas branchs específicas, teremos as branchs de **feature** que sempre nascerão de develop. Segue imagem abaixo que ilustra a proposta do Gitflow.

Antes, somente se atente ao padrão que utilizaremos para criar nossas branchs de **feature**, deve-se seguir o padrão: ***camada/funcionalidade***.

- Ex: **domain/signUp**, **data/login**

![image](https://user-images.githubusercontent.com/43052397/182693475-83438eb4-11f6-4e78-aabd-4fa87d057d7f.png)

## Sobre o Padrão de Commits

Conforme o aplicativo vai tendo novas funcionalidades, mais commits serão feitos e assim por diante. Para que possamos encontrar as implementações das features de forma fácil, precisamos seguir alguns padrões. Para isso, vamos utilizar um [cli](https://github.com/commitizen/cz-cli) para facilitar esse processo.

Como faço para utilizar esse cli? Em vez de rodar `git commit` você vai rodar `git cz`.

![image](https://user-images.githubusercontent.com/43052397/182711476-f31c3cc9-a4b1-4160-bd34-579d7b1cef75.png)

