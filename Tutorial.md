# Github Pages

É muito comum, principalmente para quem está iniciando na área de desenvolvimento web, criar aplicações web compostas por páginas estáticas utilizando HTML, CSS e JavaScript. Além disso, surgem dúvidas de como disponibilizar essas aplicações na internet para que possam ser compartilhadas.

Por isso, este post visa apresentar um método de hospedar aplicações web de páginas estáticas (HTML, CSS e JS), utilizando o GitHub Pages, uma ferramenta disponível no próprio GitHub. Se você ainda não entende sobre Git ou GitHub, não se preocupe! Você encontrará nesse artigo um exemplo totalmente prático. Disponibilizei um projeto estático para seguirmos todas as etapas de controle de versão e upload, para assim vermos como hospedar o projeto no GitHub Pages. Mas antes... vamos conhecer um pouco dessa mais sobre essa ferramenta!

## O que é o GitHub Pages?
Ele consiste em um serviço de hospedagem de site estático, ou seja, um projeto que utiliza arquivos HTML, CSS e JavaScript diretamente de um repositório no GitHub. Essa hospedagem ocorre pela execução dos arquivos procedida pela publicação em um site.

A ferramenta permite hospedar o seu site no domínio github.io do GitHub ou no seu próprio domínio personalizado, caso você o informe (veremos essa opção ainda nesse post). Ao menos que você esteja utilizando um domínio próprio, os sites criados pelo GitHub Pages serão disponibilizados em http(s)://<username>.github.io/<repository>, em que <username> corresponde ao nome de usuário da sua conta por lá, e <repository> corresponde ao nome do repositório do projeto a ser publicado.

Se você deseja conhecer um pouco mais sobre o GitHub Pages, confira mais informações neste link. Além disso, você pode também conferir exemplos de sites neste outro link.

## Preparando o Ambiente

Antes de realizarmos a hospedagem da nossa aplicação, precisamos instalar o Git em nossa máquina, visto que somente assim conseguiremos subir ela. Uma vez feito isso, ela pode ser disponibilizada em algum link provido pelo mesmo.

Se você utiliza Windows ou macOS, é possível fazer o download do Git por meio deste link, no qual você verá uma opção de download para o seu sistema operacional. A instalação é simples e, para tal, basta seguir as instruções disponibilizadas no próprio instalador.

Por outro lado, se você utiliza alguma distribuição Linux, embora exista uma opção de download do instalador no site do Git, você pode usar apenas o comando sudo apt install git caso esteja utilizando o Ubuntu e derivados ou então sudo dnf install git se utilizar Fedora, Red Hat ou SUSE.

Com o Git instalado, é necessário criar uma conta no GitHub caso ainda não tenha. Acesse esse link para criá-la.

## Aplicação Estática

Como dito anteriormente, faremos a hospedagem de uma aplicação estática. Caso queira utilizar alguma aplicação sua, pode ficar à vontade! Mas, se preferir seguir com a mesma que estarei utilizando nesse post, vou disponibilizar esse link para que você possa fazer o download.

Ao fazer o download, você irá obter uma pasta zipada com um arquivo HTML e duas pastas: a pasta css contém os estilos aplicados ao site, enquanto a pasta images possui as imagens que serão utilizadas.

Uma vez que você já tenha o Git instalado, a conta no GitHub e os arquivos da aplicação, vamos para o passo a passo necessário para hospedá-la.

Criando um repositório no GitHub
Ao acessar sua conta, você terá uma opção de criar um novo repositório no canto superior direito (um ícone de '+' ao lado da sua imagem de perfil).

[:arrow_up: Ir para o topo](https://github.com/geofisicandoteste/estudo-wiki/wiki/Tutorial#github-pages)