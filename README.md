## Qwik Framework

Desenvolvido pelo criador do Angular, o Qwik é um novo framework open-source voltado para o frontend, oferecendo maior eficiência e velocidade no carregamento de páginas. Ele entrega HTML com JavaScript minimizado, apresentando somente os elementos necessários para uma ótima experiência do usuário.
Por ter uma arquitetura “refinada”, o Qwik pode isolar os segmentos e “hidrata-los”, para que possam ser utilizados quando requeridos. 
Geralmente, os devs necessitam utilizar uma boa quantidade de JavaScript para fazer com que uma página web seja interativa. O Qwik permite que seja desenvolvido com uma execução eficiente e JavaScript otimizado. Eliminando tempo de carregamento lento, consumo de rede e inicialização lenta. 

## Como o Qwik está ultrapassando os outros frameworks?

# Maior experiência do usuário
O que você espera de um framework que permite que você construa um site EXTREMAMENTE RÁPIDO? Primeiro e mais importante, uma experiência incrível! Com o JavaScript, Qwik entrega produtos digitais otimizado para pontuações CWV independente da complexidade do seu projeto.
Também, o framework trabalha com busca de dados que evitam atrasos em cascata e sustenta a performance em dispositivos até com a rede instável.
# Integrações
Apesar de possuir um código minimizado, Qwik ainda pode fazer com que a sua página seja altamente funcional com suas integrações exclusivas. Você pode escrever sua aplicação em um provedor de hospedagem e implantá-lo em vários adaptadores, como Azure Cloudfare para Google Cloud Run. O Qwik suporta componentes UI e bibliotecas, incluindo QwikUI, Papanasi UI, Material UI, ChakraUI e Radix. Tudo isso com um comando “npx qwik add” e o Qwik lhe dará acesso a uma lista complete para as integrações.
# Interoperabilidade
Nada pode competir com o Qwik quando o assunto é interoperabilidade ou apenas comunicações entre os dispositivos. Você tem o Qwik-React, designado para hidratar os componentes de forma preguiçosa para acelerar sua aplicação React.
O framework permite que você se aproveite do ecossistema do React e migre para o Qwik para uma maior interoperabilidade.

## Por que utilizá-lo?

Utilizar o Qwik significa maior performance em uma aplicação web, otimizando carregamentos, pois aplicações feitas com Qwik, carregam quase que de forma instantânea, porque enviam somente HTML puro para o navegador e baixam JS apenas quando o usuário interage com a página. Vale ressaltar o conceito de “Zero Hidratação”, os frameworks tradicionais precisam reexecutar todo o JS no cliente, fazendo assim uma “hidratação” para tornar a página interativa, já o Qwik, elimina esse processo, enviando apenas o resumo do estado do servidor poupando tempo e processador. Uma boa observação é que o Qwik já possui o TypeScript por padrão, tornando muito mais fácil o uso deste framework. 
Portanto, ao criar uma aplicação moderna, o Qwik é a escolha perfeita, pois foi criado para ser executado em ambientes de edge computing, tornando-o perfeito para as aplicações modernas de alta performance. 

## Onde não utilizar?

O Qwik é focado em performance, ideal para sites que precisam de carregamento instantâneo. Porém, não se recomenda utilizá-lo em determinados cenários, onde sua arquitetura de carregamento sob demanda pode trazer desvantagens ou quando o ecossistema maduro é mais importante.
Geralmente estes cenários o Qwik não passa a ser a primeira opção de uso:
# Aplicações pesadas em JavaScript de inicialização
Dashboards, ferramentas internas ou aplicações complexas com muitos componentes interativos abertos de uma vez. 
O Qwik é muito eficaz ao carregar pouco JS incialmente, mas se uma página precisa baixar e executar muito código imediatamente para funcionar, o carregamento preguiçoso, citado antes, pode acabar causando um pequeno atraso, mais conhecido como “lag”, tornando a experiência menos fluída que uma SPA tradicional.
# Projetos que necessitam de ecossistema e bibliotecas maduras
Projetos que exigem integrações complexas com CMSs obscuros, bibliotecas UI muito específicas, ou alto suporte (plugins, tutoriais, StackOverflow).
O Qwik é um framework recente, embora tenha suporte ao React (por qwikify), sua comunidade é menor do que React, Vue ou Angular, resultando em menos componentes prontos e suporte comunitário.

De forma resumida, o Qwikhi não é recomendado principalmente para aplicações que passam a maior parte do tempo rodando no cliente e que precisam carregar muito JS de qualquer forma. Incluindo dashboards, como citado no exemplo, sistemas internos, ferramentas de edição ou qualquer app que o usuário permanece logado por um longo período.

## Instalação
# Passo 1. 
Verificar versão do nodeJS sendo permitido da 18.17 ou superior
# Passo 2. 
Utilizar a sua IDE de preferência (os devs do Qwik recomendam o VSCode)
# Passo 3. 
Para criar o projeto, você deverá escrever o seguinte comando no terminal da sua IDE (será utilizado o VSCode como exemplo)
“npm create qwik@latest”
# Passo 4. 
O comando vai abrir um assistente interativo (como o da imagem que você mandou). Siga esta ordem para não errar:
Project Name: Digite o nome da pasta do seu projeto (ex: projeto-teste).
Select a starter: Escolha Empty App (Qwik City + Qwik). É a melhor opção para criar sites e aplicações web completas.
Install dependencies? Escolha Yes. Isso vai baixar todos os pacotes necessários.
Initialize a new git repository? Escolha Yes se quiser usar Git, ou No se for apenas um teste rápido.
# Passo 5. 
Entrar na pasta onde você criou o projeto “cd projeto-teste”
# Passo 6. 
Para acessar o código que você escreveu (como no liveserver) será necessário utilizar o seguinte comando no terminal (já estando dentro da pasta)
“npm run dev”

