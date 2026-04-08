Tecnologia em Análise e Desenvolvimento de Sistemas

Setor de Educação Profissional e Tecnológica - SEPT

Universidade Federal do Paraná - UFPR

---

*DS151 - Desenvolvimento para Dispositivos Móveis*

Prof. Alexander Robert Kutzke

# Prática - TokTok Game

Utilize o projeto já existente nesse repositório e implemente a seguinte aplicação:

<img src="images/game.gif" width="200px" alt="Exemplo de funcionamento do App" />

A aplicação consiste em um jogo no qual o usuário deve tocar o máximo de vezes, durante um período determinado de tempo, em um ícone, em movimento, na tela. 

Sempre ao final de uma partida (15 segundos) a pontuação do usuário deve apresentada. Nesse momento o usuário deve ter opções para jogar novamente ou voltar ao início. 

## Layout

<img src="images/home1.png" width="200px" alt="Exemplo de funcionamento do App" />
<img src="images/jogo1.png" width="200px" alt="Exemplo de funcionamento do App" />
<img src="images/jogo2.png" width="200px" alt="Exemplo de funcionamento do App" />
<img src="images/resultado.png" width="200px" alt="Exemplo de funcionamento do App" />

## Detalhes de funcionamento

Na versão final do aplicativo, o ícone deve mudar de posição em duas ocasiões:

1) Ao toque do usuário;
2) A cada intervalo de tempo determinado por uma frequência.

A frequência inicial de mudança automática de posição do ícone deve ser de 1 segundo.

A cada toque do usuário, a frequência de mudança automática deve ser incrementada em 10%. Ou seja, o ícone deve se mover 10% mais rápido a cada toque do usuário.

## Critérios de Avaliação

A avaliação será composta pela implementação de 3 etapas:

- (35 pontos) Primeira etapa - pontuação sem temporizador:
  - Tela de jogo sem temporizador; 
  - Contabilizar cada toque como um ponto;
  - Ícone deve mudar de posição a cada toque;
- (65 pontos) Segunda etapa - pontuação com temporizador e tela de resultado:
  - Implementação do jogo completo.

## Temporizador

Para implementação do temporizador, nenhuma biblioteca ou componente de terceiros poderá ser utilizado.

Como sugestão, utilize os métodos nativos `setTimeout` e `setInterval`.

## Dimensões da tela

Existem diversos métodos para descobrir o tamanho da tela (ou de um componente específico). Dentre eles, talvez o mais simples seja utilizar o evento `onLayout` de uma `<View>`. Nesse evento é possível acessar o parâmetro com informações sobre a `View` em questão. Dentre essas informações, temos a altura e a largura (em pontos) do componente. O código abaixo mostra um exemplo desse uso:

```jsx
<View onLayout={(e) => 
    console.log(e.nativeEvent.layout.width)
    console.log(e.nativeEvent.layout.height)
  }}
>
    // Conteúdo View ...
</View>
```

Vale notar que o evento `onLayout` será executado assim que o layout do componente for calculado (junto da renderização).

Mais informações aqui: https://reactnative.dev/docs/view#onlayout

## Lembrando

```
npm ci
expo start
```

## Sequencia sugerida de passos para implementação

### Passo 1: Configuração de Rotas e Navegação Inicial
Defina a estrutura de navegação utilizando o **Expo Router**. Crie os arquivos necessários na pasta `app/` para representar as três telas do sistema: Início, Jogo e Pontuação. No arquivo de layout, configure o componente `Stack` para gerenciar o empilhamento dessas telas.

### Passo 2: Captura de Identidade na Home
Na tela inicial, implemente um campo de entrada de texto (`TextInput`) para que o usuário informe seu nome. Utilize o estado para controlar este valor. O botão "Iniciar" deve realizar a navegação para a tela de jogo, passando o nome do usuário como um parâmetro de rota. Impeça a navegação caso o nome esteja vazio.

### Passo 3: Mapeamento da Área de Jogo
Na tela de jogo, utilize uma `<View>` que ocupe o espaço disponível para a interação. Implemente o evento `onLayout` nessa `View` para capturar e armazenar as dimensões reais (largura e altura) do contêiner. Esses valores serão fundamentais para garantir que o alvo não apareça fora dos limites visíveis.

### Passo 4: O Alvo e o Posicionamento Aleatório
Crie um componente para o alvo (Bolinha). Desenvolva uma função auxiliar que gere coordenadas `(x, y)` aleatórias. Esta função deve receber as dimensões da área de jogo capturadas no passo anterior e o tamanho do alvo, garantindo que o objeto seja gerado inteiramente dentro dos limites da `View`.

### Passo 5: Lógica de Movimento Automático
Utilize o hook `useEffect` em conjunto com `setInterval` para fazer o alvo mudar de posição automaticamente. Defina um estado para a "frequência" (iniciando em 1000ms). Certifique-se de limpar o intervalo (`clearInterval`) sempre que o efeito for reexecutado ou o componente for desmontado para evitar vazamentos de memória.

### Passo 6: Interatividade e Progressão de Dificuldade
Implemente a lógica de toque no alvo. Ao ser pressionado, o jogo deve:
1. Incrementar a pontuação do usuário.
2. Gerar uma nova posição imediata para o alvo.
3. Reduzir o tempo do intervalo atual em 10% (aumentando a velocidade do próximo movimento automático).

### Passo 7: O Temporizador de Partida
Crie um segundo `useEffect` dedicado exclusivamente à contagem regressiva do tempo (15 segundos). Quando o tempo chegar a zero, altere um estado de "status" do jogo para indicar o fim da partida. Isso deve interromper o movimento do alvo e as interações de toque.

### Passo 8: Interface de Resultado
Desenvolva uma renderização condicional para quando o jogo terminar. Exiba o nome do usuário, a pontuação final e forneça dois botões:
1. **Recomeçar:** Deve resetar os estados de pontos, tempo e frequência para os valores iniciais.
2. **Encerrar:** Deve retornar o usuário para a tela inicial utilizando `router.replace`.

### Passo 9: Integração com a API (Persistência)
Configure uma instância do **Axios** apontando para o endereço do seu `json-server`. No momento em que o jogo atingir o estado de finalização, realize uma requisição `POST` para o endpoint `/scores` enviando o objeto com o nome do usuário e a pontuação obtida.

### Passo 10: Tela de Ranking (Leaderboard)
Na tela de pontuação, utilize o `useEffect` para buscar os dados do servidor ao carregar o componente. A requisição `GET` deve utilizar parâmetros de busca da API para retornar os dados ordenados pela maior pontuação. Exiba os resultados utilizando uma `FlatList`, tratando estados de carregamento e listas vazias.

---

### Leituras Recomendadas

* [Documentação Expo Router: Passagem de Parâmetros](https://docs.expo.dev/router/reference/search-parameters/)
* [React Native: Referência da View (onLayout)](https://reactnative.dev/docs/view#onlayout)
* [MDN: setInterval e clearInterval](https://developer.mozilla.org/pt-BR/docs/Web/API/setInterval)
* [Axios: Guia de Instâncias e Requisições POST](https://axios-http.com/docs/instance)
