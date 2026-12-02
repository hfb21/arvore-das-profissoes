# 🌳 Árvore das Profissões

Uma árvore genealógica diferente: em vez de apenas nomes e datas, ela mostra **o que cada pessoa da família faz**, desde a fazenda de café até a sala de aula, a delegacia e o home office.

![Árvore das Profissões](./Arvore_das_Profissoes.jpeg)

---

## 📖 Sobre o projeto

Este projeto reúne, de forma visual e colorida, as profissões e ocupações de quatro gerações da minha família. A ideia é registrar como cada pessoa contribui no seu dia a dia, seja cuidando de gado, organizando eventos, ensinando crianças ou protegendo a população.

## 👨‍👩‍👧‍👦 Quem é quem

| Pessoa | Ocupação | O que faz |
|---|---|---|
| **Avô Tiago** | Fazendeiro | Planta café e cuida de gado |
| **Nice** | Empreendedora e fazendeira | Cuida da loja e cuida do café |
| **Fernanda** | Home office | Trabalha para uma empresa de Curitiba |
| **Junior** | Instrutor e entregador | Ensina as pessoas a dirigir |
| **Tio Cirlei** | Produtor de eventos | Organiza e planeja os eventos |
| **Tia Josi** | Professora | Dá aula para crianças pequenas |
| **Prima Gabi** | Policial | Cuida da população |
| **Prima Hellena** | Estudante | Estuda |
| **Hellen** | Estudante e recreadora | Estuda e anima as crianças |

## 🔗 Relações da família

```mermaid
flowchart TD
    Tiago["Avô Tiago<br/>Fazendeiro"]
    Nice["Nice<br/>Empreendedora e fazendeira"]
    Fernanda["Fernanda<br/>Home office"]
    Junior["Junior<br/>Instrutor e entregador"]
    Cirlei["Tio Cirlei<br/>Produtor de eventos"]
    Josi["Tia Josi<br/>Professora"]
    Gabi["Prima Gabi<br/>Policial"]
    Hellena["Prima Hellena<br/>Estudante"]
    Hellen["Hellen<br/>Estudante e recreadora"]

    Tiago --> Fernanda
    Nice --> Fernanda
    Fernanda --> Hellen
    Junior --> Hellen
    Josi --> Gabi
    Josi --> Hellena
    Cirlei --> Gabi
    Cirlei --> Hellena
    Junior --- Cirlei
```

## 🗂️ Estrutura do repositório

```
.
├── README.md
└── Arvore_das_Profissoes.jpeg   # imagem da árvore
```

## 🎨 Sobre o visual

Cada pessoa tem um cartão de cor própria, com o nome em destaque e a profissão logo abaixo. As linhas ligam pais, filhos e irmãos, e o fundo usa formas suaves em tons pastel.

## 🚀 Como usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/arvore-das-profissoes.git
   ```
2. Abra a imagem `Arvore_das_Profissoes.jpeg` para ver a árvore completa.
3. Quer adicionar mais alguém da família? Edite a tabela e o diagrama deste README e atualize a imagem.

## 🤝 Contribuições

Sugestões são bem-vindas! Se quiser corrigir uma informação ou incluir novos familiares, abra uma *issue* ou envie um *pull request*.

## 💜 Feito com carinho

Projeto criado por **Hellen**, para celebrar a família e a diversidade de trabalhos que a formam.
