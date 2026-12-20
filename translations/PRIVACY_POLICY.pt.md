# Política de Privacidade

Versão 11 — em vigor a partir de 15 de dezembro de 2026

> Este documento foi redigido pelo desenvolvedor com base em políticas de licença aberta. Ele não foi revisado por um advogado.

> Este documento é uma tradução do texto original em inglês, oferecida para ajudar você. Se esta tradução for diferente do texto em inglês, vale o texto em inglês.

## 1. Versão resumida

O ChoirNote não tem contas e não coleta nenhum perfil pessoal. Suas partituras ficam no seu aparelho. Uma foto, ou uma página de um PDF, sai do seu aparelho apenas para ser lida ou verificada pelo servidor de reconhecimento, que a apaga assim que dá a resposta. Para verificar se há duas músicas misturadas em uma foto, a foto é enviada ao servidor logo depois que você a adiciona. As fotos não são guardadas. O servidor de reconhecimento é mantido pelo desenvolvedor. O app mostra publicidade fornecida pelo Google, e para isso o Google coleta algumas informações do seu aparelho (seção 7). Se o app encontrar um erro, um breve relatório de erro, sem as suas partituras ou fotos, é enviado ao desenvolvedor por meio do Google (seção 5). O desenvolvedor não usa nenhuma ferramenta de análise própria e não vende os seus dados.

## 2. Quem é o responsável

O ChoirNote é feito e mantido por uma única pessoa, um desenvolvedor independente, não uma empresa. O desenvolvedor é o responsável pelos dados descritos aqui.

Contato: jay.lee.public@gmail.com

## 3. O que fica guardado no seu aparelho

- As músicas criadas a partir das suas fotos e as suas correções.
- As fotos originais, para que você possa compará-las enquanto corrige.
- As músicas da Biblioteca que você copiou para as suas próprias partituras e as alterações que você fez nelas.
- Um número que o app criou ao acaso e pelo qual o servidor conta as suas fotos (veja a seção 5).
- Suas configurações (idioma, cores, som, coleções, vibração ao tocar, bloqueio da rotação da tela).
- Suas escolhas para cada música, como o andamento.
- Os arquivos de som e de vídeo que você escolher salvar, na pasta Download do seu aparelho.
- O fato de você ter concordado com os termos, a data e a versão.

Esses dados ficam no armazenamento privado do app, exceto os arquivos que você salvar na pasta Download. O desenvolvedor não pode ver nenhum deles. O app não os copia para o desenvolvedor nem para um serviço de nuvem.

Os arquivos de backup só são criados quando você pede um e só vão para onde você os enviar. Um arquivo de backup contém as suas músicas e as suas fotos.

## 4. O que é enviado ao servidor de reconhecimento, e por quê

Quando você adiciona uma partitura, cada foto, ou cada página de um PDF transformada em imagem, é enviada por uma conexão criptografada ao servidor de reconhecimento. O objetivo é transformá-la em notas e letra para você, e verificar se uma foto contém uma segunda música (veja abaixo). As imagens grandes são reduzidas de tamanho antes. Uma imagem que já é pequena é enviada como está, então os detalhes que o seu telefone ou a sua câmera guardaram dentro do arquivo, como a data, o modelo do aparelho ou, se a sua câmera registrar, o local, vão junto com ela; o servidor não os lê nem os guarda.

Para verificar se há duas músicas misturadas em uma foto, cada foto é enviada ao servidor logo depois que você a adiciona (alguns segundos depois), antes de você pedir que ela seja lida, e mesmo que depois você não peça. O servidor apenas procura onde estão na página os títulos das músicas, como o número do hino e o título, responde e apaga a foto na mesma hora. As fotos não são guardadas.

No caso de um PDF, o texto impresso nas páginas, como o título, a letra e os nomes do compositor e do autor, também é enviado, porque ajuda o servidor a ler a letra corretamente.

Além disso e do código de acesso do próprio app, nada é enviado: nenhum nome, conta ou contato. O servidor:

- guarda a foto apenas enquanto ela está sendo lida ou verificada e depois a apaga,
- devolve ao app as notas e a letra reconhecidas,
- não guarda nenhuma cópia da foto nem do resultado,
- não usa as suas fotos para treinar sistemas de inteligência artificial.

As fotos são lidas apenas por um programa; ninguém olha para elas.

Uma foto de partitura normalmente não contém informações pessoais. Por favor, não envie fotos que mostrem pessoas, nem páginas com anotações particulares escritas à mão que você não gostaria que saíssem do seu aparelho.

A Biblioteca vem incluída dentro do app. Abrir, tocar, copiar ou editar músicas da Biblioteca não envia nada ao servidor.

Quando é aberto, o app também lê um breve aviso público no GitHub, um serviço de hospedagem de arquivos. O aviso lista as músicas da Biblioteca que foram retiradas e a versão mais antiga do app que ainda pode ser usada. Nada sobre você ou as suas músicas é enviado para lê-lo; como em qualquer download, o GitHub vê o endereço IP da solicitação.

## 5. Detalhes técnicos das solicitações

Como em qualquer serviço de internet, o servidor e a rede que fica à frente dele veem os detalhes técnicos de cada solicitação, como o horário e o endereço IP. O servidor não os anota. Ele só se lembra, por cerca de uma hora e na sua memória de trabalho, de quantas fotos vieram de um endereço, para que ninguém possa sobrecarregá-lo. As anotações que ele faz para encontrar falhas não contêm nenhum endereço nem nenhuma parte da sua foto. Com cada foto, o app também envia um número que ele criou ao acaso no seu dispositivo. O número não diz nada sobre você nem sobre o seu dispositivo. O servidor o usa apenas para contar separadamente as fotos de cada dispositivo, para que pessoas que compartilham a mesma conexão de internet não gastem a parte umas das outras, e também esquece esse número depois de cerca de uma hora.

A conexão chega ao servidor por meio da Cloudflare, uma empresa de redes que protege o servidor contra ataques e sobrecarga. A conexão criptografada que sai do seu aparelho termina na Cloudflare, que repassa cada solicitação, inclusive a foto, ao servidor. Por isso, os sistemas da Cloudflare lidam com a foto enquanto ela está a caminho e veem os detalhes técnicos da solicitação. A Cloudflare faz isso de acordo com a sua própria política de privacidade: https://www.cloudflare.com/privacypolicy/

Isso é usado apenas para manter o serviço funcionando e para impedir abusos. Não é usado para identificar você, não é combinado com outros dados e não é vendido. As empresas de internet que transportam a conexão podem manter os seus próprios registros de acordo com as suas próprias regras.

### Relatórios de erros

Se algo der errado no app, ele envia um breve relatório de erro ao desenvolvedor por meio do Firebase Crashlytics, um serviço do Google, para que a falha possa ser encontrada e corrigida. Um relatório informa o que deu errado e em que parte do próprio código do app, a versão do app e a tela que estava aberta. Ele também informa algumas coisas sobre o aparelho: o modelo, a versão do sistema, o idioma, a memória e o armazenamento livres e para que lado ele estava virado. O Crashlytics dá a cada instalação do app um número aleatório, para que os relatórios do mesmo telefone possam ser contados juntos; esse número não é o seu nome nem o seu ID de publicidade.

Um relatório nunca contém as suas partituras, fotos, títulos de músicas, letras, nomes de arquivos nem as respostas do servidor. O texto citado em uma mensagem de erro é retirado antes do envio.

Os relatórios são enviados somente depois que você concordar com estes termos. Você pode desativá-los a qualquer momento nas configurações do app, em Relatórios de erros; os relatórios ainda não enviados são então apagados. O Google guarda os relatórios por 90 dias e os trata de acordo com a sua própria política de privacidade: https://policies.google.com/privacy  Como o Firebase trata os dados: https://firebase.google.com/support/privacy

## 6. E-mails que você envia

Se você escrever ao desenvolvedor, por exemplo com uma pergunta ou uma denúncia de direitos autorais, o desenvolvedor recebe o seu endereço de e-mail e tudo o que você escrever. Isso é usado apenas para responder a você e tratar do seu pedido. As denúncias de direitos autorais são guardadas enquanto puderem ser necessárias para mostrar o que foi denunciado e o que foi feito. As outras mensagens são apagadas quando não são mais necessárias. Você pode pedir que as suas mensagens sejam apagadas.

O conteúdo de uma denúncia de direitos autorais pode ser repassado à fonte do material, como explica a Política de Direitos Autorais. Os seus dados de contato só são repassados se você concordar.

## 7. Publicidade

O app mostra anúncios fornecidos pelo Google AdMob, um serviço do Google. Um anúncio em tela cheia pode aparecer quando você abre o app e de vez em quando ao voltar para a sua lista de partituras, não enquanto o app lê uma partitura nem na tela em que você lê e toca uma partitura. Quando quiser mais páginas grátis, você pode escolher assistir a um anúncio até o fim; em troca, o app lê mais páginas para você de graça e alguns anúncios não aparecem por algumas horas. O app conta, apenas no seu aparelho, quantas páginas leu para você hoje, quantas vai ler de graça e quando um anúncio foi mostrado pela última vez; essas contagens não são enviadas a lugar nenhum. As suas partituras, fotos e títulos de músicas nunca são entregues ao Google.

Para mostrar e contar os anúncios, e para evitar fraudes, o programa do Google dentro do app pode coletar:

- o ID de publicidade do seu aparelho,
- o seu endereço IP, a partir do qual se pode deduzir uma localização aproximada (país ou cidade),
- informações sobre o seu aparelho, como modelo, versão do sistema, idioma e tamanho da tela,
- quais anúncios foram mostrados e se você tocou neles,
- informações técnicas sobre o funcionamento do programa de publicidade, incluindo travamentos.

O Google recebe essas informações diretamente; o desenvolvedor não as vê e recebe apenas totais, como quantos anúncios foram mostrados e quanto renderam. O Google as usa de acordo com a sua própria política de privacidade: https://policies.google.com/privacy  Como o Google usa as informações dos apps que mostram os seus anúncios: https://policies.google.com/technologies/partner-sites

As suas opções:

- Quando a lei exigir, o app pede a sua escolha antes de mostrar anúncios, e você pode mudá-la depois nas configurações do app.
- Nas configurações do seu aparelho (Google e depois Anúncios), você pode redefinir ou excluir o seu ID de publicidade. Sem ele, os anúncios não se baseiam nos seus interesses.
- Dependendo da sua escolha e da sua região, os anúncios podem se basear nos seus interesses ou apenas em aspectos gerais, como o app que você está usando e a sua localização aproximada.

Algumas leis chamam de "venda" ou "compartilhamento" o repasse de dados a um serviço de publicidade. O desenvolvedor não recebe dinheiro pelos seus dados em si, apenas pelos anúncios mostrados. Se a lei que se aplica a você lhe der o direito de recusar esse compartilhamento, use as opções acima ou escreva ao desenvolvedor.

## 8. Quem mais está envolvido

- **Hospedagem e rede.** O servidor de reconhecimento funciona no próprio computador do desenvolvedor, não em uma empresa de hospedagem. As empresas de internet que o conectam, entre elas a Cloudflare, transportam as solicitações e veem os detalhes técnicos descritos na seção 5.
- **E-mail.** O endereço de contato é um endereço do Gmail, então as mensagens que você envia são tratadas pelo Google como provedor de e-mail.
- **Loja de aplicativos.** A loja de onde você instalou o app mantém os seus próprios registros sobre instalações e atualizações, de acordo com a sua própria política de privacidade. O desenvolvedor pode ver totais da loja, como o número de instalações e os relatórios de falhas, mas não quem você é.
- **Autoridades.** Informações só são entregues às autoridades quando a lei exigir. O desenvolvedor tem muito pouca coisa que poderia ser entregue.

- **Publicidade.** O Google, conforme descrito na seção 7.
- **Relatórios de erros.** O Google, por meio do Firebase Crashlytics, conforme descrito na seção 5.
- **O aviso.** O GitHub, que hospeda o breve aviso público descrito na seção 4.

Fora isso, o desenvolvedor não vende, não aluga e não compartilha dados com ninguém.

## 9. Onde fica o servidor

O servidor de reconhecimento pode estar em um país diferente do seu. Você pode perguntar ao desenvolvedor onde ele está atualmente.

O ChoirNote é usado no mundo todo. Quando você adiciona uma partitura, a sua foto viaja até o servidor para ser verificada e lida, e é apagada lá logo em seguida, todas as vezes. O país onde o servidor está pode ter regras de proteção de dados diferentes das do seu. Como a foto não é guardada e nenhum perfil pessoal é criado, o desenvolvedor acredita que o risco é pequeno. Se você não quiser que uma foto saia do seu país, não adicione partituras por foto; a Biblioteca e as músicas que já estão no seu aparelho funcionam sem o servidor.

## 10. O que não é coletado

O app não pede o seu nome, endereço de e-mail, contatos ou localização. O desenvolvedor não usa nenhuma ferramenta de análise própria. O único programa de terceiros que coleta informações é o programa de publicidade descrito na seção 7 e os relatórios de erros descritos na seção 5.

## 11. Permissões e recursos do aparelho

- **Câmera e fotos:** o app usa a câmera ou o seletor de imagens do próprio aparelho. Ele recebe apenas as imagens de uma partitura que você escolher.
- **Rede:** para acessar o servidor de reconhecimento, ler o aviso e carregar anúncios.
- **ID de publicidade:** usado pelo programa de publicidade, como explica a seção 7.
- **Vibração:** para a breve vibração ao tocar. Você pode desativá-la nas configurações. Nenhum dado é coletado.
- **Continuar funcionando em segundo plano:** para que a leitura das suas fotos não seja interrompida quando você sai da tela. Nenhum dado é coletado.
- **Bloqueio da rotação da tela:** impede que a tela gire enquanto você ensaia. Nenhum dado é coletado.

## 12. Arquivos que você compartilha

Os arquivos de música, os arquivos de som, os vídeos e os arquivos de backup só saem do app quando você os exporta ou compartilha, pela função de compartilhar do seu aparelho, para o destino que você escolher. O que acontece com eles lá depende desse serviço e da pessoa que os recebe. Um arquivo de música que você compartilha contém apenas as notas e a letra; as suas fotos não são colocadas nele. Um arquivo de backup contém as suas músicas e as suas fotos.

## 13. Por quanto tempo as coisas são guardadas

- **No seu aparelho:** até você apagar a música, limpar os dados do app ou desinstalar o app. Os arquivos na pasta Download e os arquivos de backup ficam até você mesmo apagá-los.
- **Fotos no servidor:** apenas durante o momento em que estão sendo lidas ou verificadas.
- **Detalhes técnicos de uma solicitação:** cerca de uma hora, apenas na memória de trabalho; veja a seção 5.
- **E-mail:** veja a seção 6.
- **Relatórios de erros:** mantidos pelo Google por 90 dias; veja a seção 5.
- **Informações de publicidade:** mantidas pelo Google de acordo com as suas próprias regras; veja a seção 7.

## 14. Segurança

- As fotos viajam por uma conexão criptografada até a Cloudflare, que as repassa ao servidor (seção 5).
- O servidor não guarda fotos nem resultados, então não existe nenhum depósito de partituras dos usuários que possa vazar.
- Os dados no seu aparelho ficam no armazenamento privado do app, protegidos pelo seu aparelho. Use um bloqueio de tela para protegê-los.
- Os arquivos de backup e os arquivos exportados não são criptografados pelo app. Guarde-os em um lugar seguro.

Nenhum sistema é perfeitamente seguro. Se o desenvolvedor souber de um problema que afete os dados dos usuários, ele vai corrigi-lo e avisar os usuários de forma adequada, por exemplo no app ou na página do código-fonte.

## 15. As suas opções e os seus direitos

A maior parte dos seus dados está nas suas mãos:

- **Ver e alterar:** as suas músicas, fotos e configurações estão no app, onde você pode vê-las e editá-las.
- **Levar com você:** faça um arquivo de backup ou compartilhe um arquivo de música.
- **Apagar:** apague uma música no app, ou desinstale o app para remover tudo o que está guardado nele.

Sobre o pouco que o desenvolvedor possa ter (e-mails que você enviou e relatórios de erros), você pode pedir ao desenvolvedor o seguinte. Para as informações mantidas pelo Google para fins de publicidade, use as opções da seção 7 ou as ferramentas do próprio Google.

- saber o que ele tem sobre você,
- uma cópia dessas informações,
- que elas sejam corrigidas,
- que elas sejam apagadas,
- que o uso delas seja interrompido ou limitado.

Escreva para jay.lee.public@gmail.com. O desenvolvedor responde o mais rápido possível, normalmente em poucos dias e, em qualquer caso, em até um mês. O servidor não guarda nenhum registro das solicitações, então normalmente não há nada sobre o seu uso do app que o desenvolvedor possa consultar.

Exercer esses direitos não custa nada, e você não será tratado de forma diferente por exercê-los. Dependendo de onde você mora, você também pode ter o direito de apresentar uma reclamação à autoridade local de proteção de dados.

## 16. Crianças

O app é feito para adultos e não é direcionado a crianças. A publicidade é limitada a conteúdos adequados para o público em geral. O desenvolvedor não pede dados pessoais a ninguém. As crianças devem usar o app com a concordância de um dos pais ou de um responsável, como dizem os Termos de Uso. Se você acredita que uma criança enviou informações pessoais ao desenvolvedor por e-mail, escreva ao desenvolvedor e elas serão apagadas.

## 17. Alterações

Esta política pode ser atualizada. O número da versão e a data no início mostram qual versão se aplica. Se forem adicionados ferramentas de análise, contas, backup on-line, um servidor que guarde dados ou outro serviço de publicidade, esta política será atualizada antes que essas versões sejam lançadas, e o app pedirá a sua concordância novamente quando a alteração for importante.

## 18. Contato

Perguntas, pedidos e reclamações sobre privacidade: jay.lee.public@gmail.com

Adaptado em parte das políticas de código aberto da Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
