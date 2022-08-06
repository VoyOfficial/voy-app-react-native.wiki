# Bem-Vindo a documentação de Padrão de Desenvolvimento e Arquitetura

Essa documentação tem como objetivo te guiar durante o processo de desenvolvimento da aplicação. Aqui você poderá encontrar informações detalhadas sobre a Arquitetura que utilizaremos além de orientações para você escrever seu testes unitários.

### Antes de começarmos, vamos aprender um pouco sobre:

> *Desenvolvimento orientado a testes (**TDD**), também chamado de design orientado a testes, é um método de implementação de programação de software que é composto por teste de unidade, programação e refatoração no código-fonte. (fonte: [https://searchsoftwarequality.techtarget.com/definition/test-driven-development](https://searchsoftwarequality.techtarget.com/definition/test-driven-development))*
>

> ***Clean Architecture** é uma arquitetura de software proposta por Robert Cecil Martin (ou Uncle Bob, como é mais conhecido) que visa padronizar e organizar o código desenvolvido, favorecendo sua reutilização, bem como a independência tecnológica. (fonte: [https://www.zup.com.br/blog/clean-architecture-arquitetura-limpa](https://www.zup.com.br/blog/clean-architecture-arquitetura-limpa)) *
>

> *O padrão **MVP** é muito semelhante ao padrão MVC. Neste padrão de arquitetura “p” representa o apresentador. Então tem partes como MVC, mas aqui o controlador é substituído pelo apresentador, embora eles não desempenhem a mesma função. O apresentador pode abordar todos os eventos da interface do usuário em nome da exibição. Ele recebe a entrada dos usuários, prossegue com os dados no Modelo e, em seguida, transforma os resultados de volta na Exibição. (fonte: [https://medium.datadriveninvestor.com/model-view-presenter-mvp-5c3439227f83](https://medium.datadriveninvestor.com/model-view-presenter-mvp-5c3439227f83))*
>

## Sobre o Desenvolvimento

Muitos aplicativos começam a ser desenvolvidos de forma errada, sem documentação, testes etc., assim, quando finalmente pronto, temos um produto sem documentação, sem testes, ou seja, aos poucos se tornando obsoleto. Nosso proposta é fugir disso.

Pensando nisso, vamos seguir um conceito onde para cada feature, tenha-se uma tarefa antes sobre o desenho da arquitetura e a cada feature entregue, a mesma deve conter uma documentação e testes unitários, pensando sempre na manutenção do projeto. 

Outra proposta é que o desenvolvimento seja guiado ao contrato, por via do TDD, os desenvolvedores poderão seguir com o desenvolvimento sem necessariamente necessitar do BackEnd, apenas seguindo o contrato acordado entre o time de "Back" e Mobile.

## Sobre a Arquitetura

Por que Clean Architecture? Optamos por utilizar a Arquitetura Limpa principalmente para quebrar a necessidade de termos um BackEnd pronto. A ideia é que as frentes consigam se desenvolver de forma independente utilizando o TDD e o desenvolvimento baseado em contratos. Assim a equipe Mobile poderá seguir seu desenvolvimento de forma independente das camadas, sem necessariamente já termos o design das telas definidas.

O intuito desse tópico e dessa documentação em geral, não é ensinar a Clean Architecture, mas sim mostrar alguns padrões e referências, dicas.

Abaixo você pode observar a estrutura de pastas de um projeto utilizando a Clean Architecture:

![image](https://user-images.githubusercontent.com/43052397/183251826-4c8ae746-39ca-4303-941b-06998659f7ce.png)

Se pararmos para observar, você pode ver as camadas de **Domain**, **Data**, **Infra** e **Presentation**. Além dos seus useCases etc.

Aproveitando que estamos falando de Arquitetura, a organização dos nossos **testes** não devem ser diferente. E não devem ser diferente mesmo, a organização dos testes unitários devem ser dividídas conforme as pastas da Arquitetura, segue exemplo:

<img width="428" alt="Arquitetura de Testes" src="https://user-images.githubusercontent.com/43052397/183265837-ab2dc4c8-5c6a-4905-847e-b54bec7b3720.png">

Para mais detalhes sobre testes unitários, recomendo ver a documentação sobre padrões de testes automatizados.

Caso você queira se aprofundar aos detalhes da utilização da Clean Architecture, como implementação, padrões etc. Eu recomendo esses dois projetos:

* [AnimeApp](https://github.com/MarlonBeloMarques/animeApp-tdd-cleanArch)
* [PlanSelfApp](https://github.com/MarlonBeloMarques/PlanSelfApp)



