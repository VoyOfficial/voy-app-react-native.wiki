# Bem-Vindo a documentação de Padrões para Testes Automatizados

Como a proposta é realizar o desenvolvimento orientado a testes (TDD), além do foco na arquitetura, focaremos também nos testes. Afinal, queremos um produto seguro e nada melhor do que um aplicativo desenvolvido com testes bem feitos.

Mas para termos um aplicativo com testes bem feitos, ou seja, legíveis, de fácil manutenção e padronizado. Precisamos entender alguns conceitos e padrões para usar em nossos testes, tentarei trazer os essenciais e resumir um pouco.

### Primeiro irei listar algumas caracteristicas essencias que seus testes unitários devem ter:
* Seus testes devem ser independentes, um testes não deve afetar o outro;
* Escreva sempre testes unitários contendo o cenário feliz, mas principalmente os cenários indesejados, assim você garante que a funcionalidade foi completamente testada;
* Caso você não consiga achar uma forma de testar a funcionalidade, em vez de da um "jeitinho", talvez por enquanto não seja o momento exato de testar. Melhor não escrever do que gerar um falso positivo;
* Dê um título descritivo para o seu teste, mas não tão longo;
* E um dos pontos principais é, seu código do teste é tão importante quanto o código de produção. Ou seja, ele precisa ser legível e de fácil manutenção.

## Então agora irei falar um pouco sobre práticas comuns e padrões que você encontrará em bons testes unitários:

### Pasta:Arquivo

Esse é um padrão que eu particularmente gosto de usar. Esse padrão pode ser usado para "descrever" o seu teste, então para você entender de forma fácil o escopo daquele teste, onde ele se encontra é comum utilizarmos a pasta/camada em seguida do nome do arquivo.

```
describe('Data: GetMyPlansDatabase', () => {})
```

### SUT

SUT significa System Under Test, ou “Sistema Sob Teste”, em tradução livre. É um termo usado para se referir à classe, função, componente etc. que está sendo testada no teste atual.

Para refatorar nossos testes unitários, é comum além de termos o SUT, termos também o _makeSut_ que é uma função usada para gerar o nosso sut e variáveis, funções etc., que podem ser reutilizadas.

```ts
const makeSut = () => {
  const getDatabase = new GetDatabaseSpy();

  const sut = new GetMyPlansDatabase(getDatabase);

  return { sut, getDatabase };
};
```
### Test double (Dublês de teste)

Os dublês de teste vem do mesmo conceito utilizados na produção de filmes. A proposta é que não utilizemos classes de produção, funções que podem ser utilizadas pelos nosso sut's. Ou seja, utilizaremos classes que simulam a funcionalidade da classe de produção.

Para isso, existem alguns tipos de dublês que você deve conhecer:

* Dummy objects are passed around but never actually used. Usually they are just used to fill parameter lists.
* Fake objects actually have working implementations, but usually take some shortcut which makes them not suitable for production (an [InMemoryTestDatabase](https://martinfowler.com/bliki/InMemoryTestDatabase.html) is a good example).
* Stubs provide canned answers to calls made during the test, usually not responding at all to anything outside what's programmed in for the test.
* Spies are stubs that also record some information based on how they were called. One form of this might be an email service that records how many messages it was sent.
* Mocks are pre-programmed with expectations which form a specification of the calls they are expected to receive. They can throw an exception if they receive a call they don't expect and are checked during verification to ensure they got all the calls they were expecting.

Aqui você pode observar um dublê de teste sendo usado no makeSut, o `RemoteConfigSpy`, servindo como espião para as interações presentes no RemoteConfig.

```ts
const makeSut = () => {
  const remoteConfigSpy = new RemoteConfigSpy();
  const sut = new GetStatusAddPlanRemoteConfig(remoteConfigSpy);

  return { sut, remoteConfigSpy };
};
```

Chegando ao final, esse não é um assunto geral sobre testes unitários e padrões, mas é um exemplo de como podemos testar a nossa UI/View, utilizando os conceitos e padrões já mencionados. Além de necessitar de um _lib_ para simular a renderização da view, hoje em dia comumente utilizamos a `@testing-library/react-native`.

```tsx
describe('UI: Welcome', () => {
  test('should is enabled switch with success', () => {
    const buttonAction = () => {};
    const { getByTestId } = makeSut(buttonAction, true);
    const componentsSwitch = getByTestId('components_switch_id');

    expect(componentsSwitch.props.value).toBe(true);
  });

  test('should not is enabled the switch', () => {
    const buttonAction = () => {};
    const { getByTestId } = makeSut(buttonAction);
    const componentsSwitch = getByTestId('components_switch_id');

    expect(componentsSwitch.props.value).toBe(false);
  });

  test('should call function that enable the switch', () => {
    const buttonAction = () => {};
    const componentsToggle = jest.fn();
    const { getByTestId } = makeSut(buttonAction, false, componentsToggle);
    const componentsSwitch = getByTestId('components_switch_id');

    fireEvent(componentsSwitch, 'onValueChange', true);
    expect(componentsToggle).toHaveBeenCalledTimes(1);
  });
});

const makeSut = (
  buttonAction = () => {},
  toggleEnabled = false,
  componentsToggle = () => {},
) => {
  const sut = render(
    <WelcomeView
      buttonAction={buttonAction}
      componentsToggle={componentsToggle}
      toggleEnabled={toggleEnabled}
    />,
  );

  return sut;
};
```

Os exemplos dos testes unitários aqui presentes, foram tirados dos projetos abaixo, ao qual você pode buscar referências específicas e exemplos:

* [AnimeApp](https://github.com/MarlonBeloMarques/animeApp-tdd-cleanArch)
* [PlanSelfApp](https://github.com/MarlonBeloMarques/PlanSelfApp)
