# Faq-Accordion

Minha versão do desafio de criar um pequeno card de FAQ com efeito accordion — simples, acessível e responsivo.

## Demo
Abra o arquivo `index.html` no seu navegador para ver o componente em ação.

## Tecnologias
- HTML (principal)
- CSS (estilos e transições)

## Recursos
- Comportamento accordion: clique numa pergunta para abrir/fechar a resposta.
- Animações suaves com CSS.
- Layout responsivo para uso em telas pequenas e grandes.
- Considerações de acessibilidade (atributos ARIA e foco).

## Como usar / rodar
1. Clone o repositório:
   git clone https://github.com/m1st1nh0/Faq-Accordion.git
2. Abra `index.html` no navegador (duplo clique ou via servidor local).
3. Para editar as perguntas e respostas, abra `index.html` e altere as seções correspondentes no HTML.

## Estrutura do projeto
- index.html — marcação do card FAQ/accordion
- style.css — estilos e transições

## Personalização rápida
- Para mudar cores/tema: edite `:root` / variáveis CSS em `style.css`.
- Para ajustar a velocidade da animação: altere a propriedade `transition` no seletor correspondente.
- Para adicionar/remover itens: duplique/remoção o bloco de pergunta/resposta no HTML mantendo a estrutura usada.

## Acessibilidade
- Recomenda-se manter atributos ARIA que indiquem o estado do painel (ex.: `aria-expanded`, `aria-controls`) e garantir foco visível para navegação por teclado.
- Teste com tabulação e leitores de tela para confirmar a experiência.

## Sugestões de melhorias
- Tornar o componente um Web Component ou plugin reutilizável.
- Adicionar controle via teclado (Ex.: setas para navegar entre perguntas).
- Adicionar testes automatizados ou demonstração hospedada (GitHub Pages).

## Licença
Este projeto pode ser licenciado como você preferir. Sugestão: MIT. Caso queira, adiciono o arquivo `LICENSE`.

## Contato
Desenvolvedor: m1st1nh0  
Se quiser, posso:
- Gerar o arquivo README.md no repositório e abrir um PR/commit.
- Adicionar licença (MIT) e um exemplo de screenshot.
- Publicar um demo via GitHub Pages.

Obrigado — quer que eu crie/registre esse README diretamente no repositório?
